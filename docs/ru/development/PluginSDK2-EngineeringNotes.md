# Engineering Notes SDK 2.0

Документ фиксирует ошибки, исправления, воспроизведение и пока не проверенные риски ветки aot/plugin при разработке 2026-11-26—27. Сначала прочитайте [Architecture](PluginSDK2-Architecture.md) и [Getting Started](PluginSDK2-GettingStarted.md). Исторические неудачные подходы сохранены здесь, **это не текущая рекомендуемая конфигурация**. Статус проверки относится только к указанному commit/окружению: Pass — есть фактический отчёт, Fail — реально не сработало, NotRun — последующей проверки нет. Некоторые исходные log не сохранены полностью; ниже указаны только подтверждённые ошибки, HRESULT/output/test result не выдумываются. Успешная старая версия не заменяет проверку текущего HEAD.

## 1. Toolchain, MIDL и генерация projection

### E01: неполные или смешанные по версии WinMD references

Ранние scripts требовали вручную указывать WinAppSDK WinMD. Один каталог WinUI metadata не гарантировал определения всех ссылочных типов. WinMD — metadata Windows Runtime, а не managed DLL от CsWinRT. Типы Microsoft.UI.Xaml.winmd также ссылаются на Composition, Dispatching, Input, InteractiveExperiences и другие компоненты. MIDL, cppwinrt и cswinrt должны использовать один набор восстановленных dependency.

История исправлений: [9f9d842](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/9f9d842728904fd32b13de568a1ac5b638881028) принимает file или directory; [3b143fe](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/3b143fe921f0c8ac3f949346aba8ec505eeff88f) подключает генерацию к VS/MSBuild; [0d8a64d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/0d8a64d3d2679cb7661c273a698c151cfc0b4a9e) обрабатывает versioned directory и WebView2 WinMD.

Текущая реализация: `GenerateHutaoContracts` в Projection.csproj зависит от ResolvePackageAssets и вызывает `build/Generate-Contracts.ps1` перед CsWinRTGenerateProjection. Script читает фактические восстановленные версии из libraries/packageFolders в `obj/project.assets.json` этого проекта, а не перебирает весь NuGet cache. Для одноимённых WinMD одного component выбирается самая высокая versioned metadata не выше TargetPlatformVersion, иначе используется unversioned item; дубликаты имени отклоняются, references копируются в `artifacts/references`. MIDL объединяет Windows SDK UnionMetadata/Windows.winmd с этими references и создаёт один Contracts.winmd. Зависимости C++ solution build гарантируют, что projection project строится первым. Не запускайте параллельно независимые solution build, записывающие в один artifacts directory.

Проверка: фактический Debug x64 build log показал перебор dependency, обработку IDL через MIDL и генерацию C#/C++ projection; старая конфигурация собиралась. Точное раннее сообщение о недостающем типе не сохранено — не выдавайте предположение за фактическую ошибку. Пересборка текущей ветки NotRun.

### E02: MSBuild не находит C preprocessor для MIDL

Для обработки IDL MIDL запускает C/C++ preprocessor `cl.exe`. PATH в C# MSBuild Exec может не включать инструменты VS C++, поэтому обычные VS/dotnet publish build не могут считать, что уже запущены из Native Tools shell.

[0d8a64d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/0d8a64d3d2679cb7661c273a698c151cfc0b4a9e) добавил Find-MsvcCompiler: сначала VSInstallDir/VSINSTALLDIR, затем при необходимости VCToolsInstallDir, потом vswhere и PATH. Читается Microsoft.VCToolsVersion.default.txt; редакция VS и minor version MSVC не захардкожены. После поиска каталог `cl.exe` добавляется только в процесс script. Точка в конце VSInstallDir предотвращает влияние завершающего backslash перед закрывающей кавычкой на parsing аргументов.

Фактический log нашёл VS 18, MSVC 14.52.37025 Hostx64/x64/cl.exe и Windows SDK 10.0.28000.0. Project TargetPlatformVersion 10.0.26100.0 — отдельное понятие от SDK инструментов. MIDL затем успешно отработал; текущий script повторно не запускался.

### E03: повреждён PowerShell metadata parser

[b8c9ea0](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/b8c9ea0cdfd5ded9ac64538b03d2c207fa306aed) исправил обрезанный regex и дублированный/повреждённый resolver block раннего Build-Prototype.ps1. Такая ошибка относится к parsing/execution script, а не доказывает неправильный MIDL ABI. При проверке автоматической замены текста особенно внимательно смотрите на PowerShell `$Matches`, regex и кавычки. Сначала parse script, затем запускайте. Текущий script — `build/Generate-Contracts.ps1`, старое имя оставлено для истории.

### E04: Publish завершился MSB3073 / Get-FileHash

Фактическая ошибка: Exec в Projection.csproj вызвал `powershell.exe -NoProfile ... Generate-Contracts.ps1`, завершился с кодом 1 и был показан MSBuild как MSB3073. После отключения terminal logger log показал, что MIDL уже обработал metadata; затем Windows PowerShell сообщил, что Get-FileHash не является известным cmdlet.

Причиной была не компиляция Native AOT и не NU1507, а недоступная в данной среде необязательная диагностическая команда hash; ErrorActionPreference=Stop оборвал весь generation target. Исправление [cc13755](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/cc13755c3696a16e6425aefafc08de6d05a3432c) удалило печать hash в конце генерации contracts, но не отключило проверку целостности PluginPackage. Позже пользователь сообщил об успешном Release Publish Projection, SDK и TestPlugin.Aot; предупреждения CsWinRT1028/1034 и NU1507 остались. Исторический publish Pass; текущий publish NotRun.

Воспроизведение/диагностика из SDK root:

```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```

MSB3073 — обёртка ошибки внешней команды; ищите перед ним первое конкретное exception. Не меняйте вслепую TFM, версии SDK package и не отключайте target. В конце distribution Build-Sdk.ps1 по-прежнему выводит SHA256 файлов с PowerShell 7. Это путь, отличный от contract generation на Windows PowerShell 5.1, проверяйте их отдельно.

### E05: NU1507 и CsWinRT1028

NU1507 — warning нескольких sources в Central Package Management, предлагающий packageSourceMapping; он не был причиной этого Publish failure. Сопоставляйте реальные feeds и не переключайтесь на неподходящий WinAppSDK только ради устранения warning.

CsWinRT1028 сообщает, что implementation type, пересекающие WinRT ABI, должны быть partial, чтобы AOT optimizer создал wrapper metadata. Исторически warning касались PluginContext и RegistrationHandle wrapper, реализующих IDisposable; позднее source были помечены partial. Не каждый обычный CLR object должен стать WinRT object: проверяйте фактический ABI path и не делайте массовый NoWarn. Текущий список warning требует нового build.

## 2. C++/WinRT: headers, modules и generated code

### E06: C3779, C2039/C2059, C3536

Ошибки фактической Debug сборки: C3779 — auto return type Button::Click использовался до появления определения; C2039/C2059 — у TestPlugin implementation type не было подходящего member `as` / не разбирался template syntax; C3536 — action оказался неинициализированным вследствие предыдущего сбоя компиляции expression.

В C++/WinRT Button наследует ButtonBase; реализация consumer для Click находится в Controls.Primitives projection. Одного include Controls может быть недостаточно для видимости определения метода. В header mode добавьте `<winrt/Microsoft.UI.Xaml.Controls.Primitives.h>`, в module mode импортируйте соответствующий module. Макрос Win32 GetCurrentTime может конфликтовать с Timeline projection method; undef перед projection.

В `struct TestPlugin : implements<...>` `this` — указатель implementation object, не projection interface. Сначала `auto self = get_strong();` получает com_ptr с удерживаемой ссылкой, затем `self.as<IPluginViewFactory>()`, `self.as<IPluginCommand>()` или `lifetime.as<IPluginAction>()` выполняют QI. Не преобразовывайте implementation::T* в interface через reinterpret_cast. Держите get_strong() через coroutine suspension, чтобы object не уничтожился преждевременно.

Исправление: [402d640](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/402d640221db13282e75f4d004a0aa2d3d360a7d). Следующая фактическая Debug сборка прошла; Release сборка нового CoreView NotRun.

### E07: неоднозначность C2872 TestPlugin и C++23 modules

После перехода от обычной DLL к шаблону WinUI runtime component IDL/XAML projection создали namespace `winrt::TestPlugin`. Глобальный `struct TestPlugin` конфликтовал с импортированным через `using namespace winrt` одноимённым namespace, что приводило к C2872; сами modules не меняли имя класса.

Исправление [e46c420](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e46c420a67ca8c0440ab317fcad46b85a5cf63dd): implementation переименована в TestPluginImpl и используется в export template; Page указывает полное имя `winrt::TestPlugin::Native::implementation::PluginPage`.

Project включает CppWinRTBuildModule, BuildStlModules, C++23 и выключает традиционный PCH. XamlWorkaround.h задаёт границу между текстовыми Win32/COM headers и projection module; XamlGeneratedWorkaround.h обеспечивает совместимость для translation unit, куда XAML compiler всё ещё добавляет textual include. MSBuild target InjectModuleImportsIntoXamlGenerated после ComputeXamlGeneratedCompileInputs задаёт ForcedIncludeFiles для XamlTypeInfo.g, XamlTypeInfo.Impl.g, XamlMetaDataProvider, XamlLibMetadataProvider.g, чтобы одна translation unit не использовала одновременно textual и module projection. Не редактируйте generated `.g.cpp`.

HutaoPlugin.hpp выбирает import/include по WINRT_IMPORT_MODULE. В `instance.template as<IInspectable>()` тип instance зависит от T; `template` — C++ disambiguation keyword, сообщающий compiler, что `as` является member template, а не знаком «меньше».

Фактический user log: Debug x64 solution — 6 succeeded, 0 failed, 2 up-to-date; generated XAML translation units и linking DLL прошли. Pass для compile того времени, но не runtime/current Release. Ссылки: [OpenNet XamlWorkaround.h](https://github.com/hoshiizumiya/OpenNet/blob/master/OpenNet/XamlWorkaround.h), [CppWinRTModulesWinUI3Example](https://github.com/YexuanXiao/CppWinRTModulesWinUI3Example/commit/43a095f8e512252aeb7559577194b482624ea8ac). Обычный C++ template для сторонних разработчиков по-прежнему использует headers и не требует modules.

## 3. Native DLL, ABI и lifecycle

### E08: результат Build — не DLL Native AOT

Обычный Build C# TestPlugin.Aot создаёт managed input. Даже PublishAot=true в project не означает, что native publish выполнен. Нужны NativeLib=Shared, win-x64 и `dotnet publish`; проверьте native PE, отсутствие CorHeader и export HutaoPluginCreate. C++ Link сразу выдаёт native DLL.

Pack-Samples.ps1 разделяет managed publish directory и native C++ configuration directory, явно формирует staging и упаковывает только DLL плагина и нужные resources. PluginPack проверяет PE Machine, DLL flag и CorHeader, но не подтверждает export, dependency и runtime compatibility. Выполните в Developer PowerShell:

```powershell
dumpbin /headers .\artifacts\aot-plugin\TestPlugin.Aot.dll
dumpbin /exports .\artifacts\aot-plugin\TestPlugin.Aot.dll
dumpbin /dependents .\artifacts\aot-plugin\TestPlugin.Aot.dll
```

Для прежних publish/packaging есть успешные отчёты; генерация трёх текущих package и negative fixtures — NotRun.

### E09: C ABI, COM references и residency Native AOT

Entry point унифицирован как Cdecl `HutaoPluginCreate(uint32_t abiMajor, IInspectable** result)` с HRESULT. Инициализируйте result=null и отклоняйте несовпадающий ABI major. WinRT interfaces используют предписанные calling convention vtable; нельзя применять Cdecl export ко всем COM methods. NativePluginLoader получает export; PluginAbi.Import выполняет QI IID IHutaoPlugin и освобождает первоначальную owned reference. C# PluginExport инициализирует ComWrappers этого module и оборачивает PluginAdapter. C++ detach_abi передаёт caller одну owned reference. Не копируйте managed object address и не генерируйте разные IID на стороне host/plugin.

NativePluginLoader кэширует HMODULE и не вызывает FreeLibrary. PluginResidency ограничивает и помещает failed session в quarantine по ID/path/version/hash. Логический Disable отзывает registrations, закрывает view и ждёт отслеживаемые async operations, но не выгружает DLL физически. Это обязательное ограничение, не опциональная оптимизация: AOT DLL не поддерживают unload, WinUI может кэшировать metadata и objects. Тесты нагрузки reference count, failure path и residency нескольких плагинов — NotRun. См. [.NET Native AOT libraries](https://learn.microsoft.com/dotnet/core/deploying/native-aot/libraries).

## 4. Compiled XAML: успешная сборка Page ещё не подтверждает загрузку ресурсов

### E10: ms-appx resource path внешнего UserControl/Page

Пользователь сослался на [microsoft-ui-xaml#6299](https://github.com/microsoft/microsoft-ui-xaml/issues/6299): загрузка UserControl вне app package/directory вызывает XamlParseException в InitializeComponent, Cannot locate resource для `ms-appx:///Plugin/PluginUserControl.xaml`. Сначала мы сменили его на Page ([49c73db](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/49c73db0d1663fbe059a4cd6a37768643a7c8f67)), но реальный plugin продолжил сообщать Cannot locate resource `ms-appx:///TestPlugin.Native/PluginPage.xaml`.

Причина — граница разрешения ресурсов, а не только наследование Page/UserControl. Generated InitializeComponent от XAML compiler использует URI относительно package host; DLL plugin распакована во внешний workspace. LoadLibrary не делает этот каталог корнем ресурсов application. XBF — скомпилированный binary XAML, PRI — resource index; WinMD/metadata provider дают информацию о type, но не обеспечивают автоматический поиск правильного XBF по URI.

### E11: make_self автоматически вызывает InitializeComponent; delayed loading требует явной реализации

Цепочка: после constructor `make_self<implementation::PluginPage>()` проверяет доступный parameterless InitializeComponent и вызывает его. В этот момент plugin context ещё не передан Page. Один default constructor не предотвращает вызов. Первое исправление [153d43f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/153d43f5ac8a82636820009520bfed1c7934dbc7) скрыл base loader через private using; затем [aefd31d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/aefd31d147c3fbef9129ee9c0e1dbb34bf0d46e5) добавил явный пустой InitializeComponent hook и log вокруг breakpoint.

```cpp
void PluginPage::InitializeComponent()
{
    // Plugin context ещё недоступен; не загружайте generated resource относительно host.
}
```

После constructor InitializePluginView(context) использует проверенный PackageDirectory, заменяет разделители path, URI-экранирует сегменты, создаёт `ms-appx:///C:/.../views/PluginPage.xaml` (реальный deployed XBF), задаёт `_contentLoaded` и вызывает `Application::LoadComponent(*this, uri, ComponentResourceLocation::Application)`. Сохраняйте generated Connect/GetBindingConnector для работы x:Bind, именованных элементов и Click code-behind. После ошибки load не переиспользуйте частично инициализированный object.

Старый Debug harness сообщал успешную загрузку/отображение Page, прежний relative URI подтверждён как ошибка. Полный исходный log отсутствует, поэтому нельзя утверждать Pass всех x:Bind/theme/template, multi-instance, URI или MSIX case. При воспроизведении проверьте InitializeComponent deferred, make_self returned, LoadComponent URI, LoadComponent returned successfully, затем реально нажмите кнопку. Текущий standard template и Release/AOT — NotRun.

### E12: XAML metadata provider и инициализация control resources

NativePluginLoader.GetMetadataProvider получает runtimeclass factory из DllGetActivationFactory загруженной DLL, выполняет ActivateInstance и QI IXamlMetadataProvider, освобождая исходные временные references. Metadata provider разрешает XAML types/members; его нужно отличать от resource path.

Старый code-based PrototypeApp реализовал IXamlMetadataProvider самостоятельно и сначала перебирал только plugin providers, не имея стандартного WinUI controls provider и инициализации XamlControlsResources. [2d05b8f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/2d05b8ff2b0d2668ccfd4e39fba239660cd89ffb) добавил platform metadata и control resources; позже эту ручную startup sequence заменил standard template (E15).

Сейчас App.xaml.cs использует generated AddOtherProvider для регистрации внешнего provider, это только эксперимент. Provider должен оставаться resident; конфликт одинакового имени с другим path отклоняется. Доступность generated API, schema cache и resources нескольких компонентов нужно проверить на Windows. Не используйте private global resource hook и не внедряйте файлы в install directory host. Production app отклоняет compiled mode.

## 5. C# Native AOT: динамические projection, Binding, async

### E13: CsWinRT1034 / runtime type cast

XamlReader.Load возвращает Object/projection object; конкретный runtimeclass из FindName может не быть статически виден AOT analysis. В старом Publish появлялся CsWinRT1034, ошибки cast встречались и при runtime view creation. JIT динамически разрешает больше типов; его успех не предсказывает успех AOT.

[153d43f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/153d43f5ac8a82636820009520bfed1c7934dbc7) помечает host ParseXaml атрибутом DynamicWindowsRuntimeCast(typeof(UIElement)), а plugin CreateViewCore — реальными cast target: StackPanel/Button/TextBlock/TextBox и т. п. Используйте `as` и конкретное сообщение exception, чтобы понять, какой element не преобразовался. Атрибут сообщает CsWinRT generator требуемые runtime cast types, но не заменяет произвольные CLR cast и не исправляет отсутствующий XAML file.

Есть старый Debug отчёт об успешной загрузке C# UI; текущие четыре комбинации NotRun. Новый SampleViewModel использует GeneratedBindableCustomProperty, partial, INotifyPropertyChanged; SampleCommand реализует ICommand. BindingPage.hxaml проверяет настоящий Binding, TwoWay и UpdateSourceTrigger через CCW между независимыми runtime. Это test case, а не подтверждение общей поддержки AOT Binding. Event-based и Binding view проверяйте отдельно.

### E14: Expected UI STA — вход в UI thread не значит, что await вернётся туда

Фактический случай: C# AOT Exercise ABI получил Expected UI STA в async chain. DispatcherQueue host принадлежит native thread Windows, но SynchronizationContext.Current в .NET host и Native AOT plugin — managed state разных runtime. Настройка context host не означает, что он настроен в plugin при входе в тот же OS UI thread.

Настроить DispatcherQueueSynchronizationContext только на исходном ABI callback недостаточно для повторных await. Когда Post передаёт callback и native dispatcher входит в plugin, нужно заново установить Current стороны plugin. Иначе следующий await может захватить null и обратиться к context из ThreadPool continuation.

[6b7d0d7](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/6b7d0d7ab147f482c199814c550c8aa6e32c45e3) реализовал PluginUiSynchronizationContext в HutaoPlugin.cs UiCall. Каждый Post вызывает queue.TryEnqueue и внутри callback выполняет RunWithContext(this, ...), затем finally восстанавливает прежний context; Send отклоняет синхронную межпоточную dispatch. SDK adapter оборачивает lifecycle, view factory, command, action. Внешние WinUI events используют PluginContext.RunOnUiAsync. Он требует, чтобы вызывающий уже находился в UI; это не переключение worker→UI. Worker должен пользоваться PluginDispatcher, захваченным ранее через CaptureDispatcher.

Минимальная regression идея:

```csharp
PluginDispatcher dispatcher = Context.CaptureDispatcher();
await Task.Yield();
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("first yield");
await Task.Yield();
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("second yield");
await counter.SetValueAsync(counter.Value + 1);
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("setting continuation");
```

Также проверьте HasThreadAccess=false внутри Task.Run, true в dispatcher.InvokeAsync callback, true после await исходного command и завершение dialog. Не удаляйте CheckThread, не включайте принудительно ConfigureAwait(false), не вызывайте синхронно Wait/Result в UI и не оборачивайте весь command в Task.Run. Полная Windows async regression после исправления NotRun; ошибка не доказанно решена.

## 6. PrototypeHost: Debug запуск не доказывает запуск Publish

### E15: FailFast при запуске JIT/AOT publish host, PRI и обычная XAML startup sequence

Старый рукописный Program.cs вызывал Application.Start напрямую и вручную создавал Application/Window, не используя стандартную generated инициализацию App.xaml. Debug harness работал, но оба отдельно опубликованных host позднее сообщали startup FailFast. Встречались XAML stowed exception/fail-fast (0xC000027B / 0xC0000602). Эти коды — итоговые wrapper/exit signal и сами по себе не доказывают, что причиной был resources.pri.

[53e19ef](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/53e19efdc50d0dceedd90f16714aa7a58f31b151) включил EnableMsixTooling для PRI publish flow (по-прежнему unpackaged) и записывает исходную ошибку OnLaunched в `%LOCALAPPDATA%/Snap.Hutao.Plugin.SDK.Tests/startup-error.txt`. Затем пользователь добавил standard template [dde7938](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/dde7938dd4c410ce945cde48768240b0db5df499); [e90a4ad](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e90a4ad83d7ab67f31f672dc22c017d1c2417cc6) перенёс старую логику в App.xaml/MainWindow/MainPage, удалил повторный entry point и случайно перезаписанные template версии .NET 10/ARM64/floating package; позднее восстановлены ResolveReferences, GenerateProjectPriFile, копирование и проверка publish.

Текущий PrototypeHost использует WindowsPackageType=None и WindowsAppSDKSelfContained=true; startup code создаёт сама WinUI. Plugin DLL повторно не инициализирует Windows App Runtime. Проверьте resources.pri, тип EXE, WinUI dependencies, XAML resources и startup log в обоих реальных publish directory. WinDbg используйте для внутреннего HRESULT/message stowed exception, не ограничивайтесь stack RaiseFailFastException. Если ошибка случилась до App.OnLaunched, startup-error.txt может отсутствовать.

Воспроизведение: согласно [Testing](PluginSDK2-Testing.md) отдельно publish JitRelease и NativeAot, запустите пустой host, затем загрузите package. Старый Publish Fail; новый template JIT/AOT NotRun. Отсутствующий PRI — важная проверка, но не доказанная единственная причина.

## 7. Production host, управление package, release и нерешённые вопросы

[e90a4ad](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e90a4ad83d7ab67f31f672dc22c017d1c2417cc6) удалил отдельный Host project и перенёс loader/session/context/settings store/residency в production Service/Plugin; PrototypeHost использует core source через Compile Link. Позднее восстановлены install, navigation, редактирование settings, command, update и локальное SDK distribution. PrototypeHost не охватывает transaction production manager и lifecycle window/DI основного приложения.

Важные решения и regression risks:

| Решение | Причина и проверка |
|---|---|
| Только фиксированный ABI и projections двух языков | Нет зависимости от CLR types host; изменение ABI требует compatibility test |
| Hash package и allowlist распаковки | Защита от случайной загрузки, повреждения и path conflict; это не sandbox. В Test-Packaging.ps1 есть negative case, он не запускался |
| Предкомпилированный host PluginHostPage отображает UIElement | Избегаем Frame.Navigate неизвестного plugin type; проверить navigation/back/cleanup нескольких plugins |
| Residency module и логический disable | FreeLibrary небезопасен; проверить failure, повторные enable/disable, callbacks и утечки |
| Отдельные JSON для settings | Сохранение settings с теми же ID/type; cache меняется после фоновой atomic write; проверить I/O failure и shutdown race |
| Stage update, явный Apply после restart | Не заменять mapped DLL; хранить backup до успеха новой версии; crash/прерывание transaction требуют fault injection |
| Разделить C++ core и compiled examples | Resource experiment не должен блокировать базовый ABI; раньше один DLL выбирал путь по manifest PluginId |
| Migration v1 и SDK distribution | Старые managed DLL не грузятся; повторная установка сохраняет settings; NuGet — dev dependency и не опубликован |

### Таблица текущей проверки (на момент 00ebfee)

| Case | Историческое доказательство | Текущий HEAD |
|---|---|---|
| Debug x64 solution | 6 succeeded, 0 failed | NotRun |
| C# Native AOT Release Publish | Успешно после исправления Get-FileHash, с warnings | NotRun |
| Старый Debug harness UI C++/C# | Есть отчёт об успешном отображении | NotRun |
| C++ compiled внешний Page | Relative URI Fail; явный deferred подход имел успешный отчёт | NotRun / experiment |
| Повторный await в C# command | Expected UI STA Fail; исправление закоммичено | NotRun |
| Старый JIT/AOT published host | Startup FailFast | NotRun (standard template) |
| Четыре Release ABI комбинации | Нет полной фактической проверки | NotRun |
| C# AOT Binding / TwoWay / ICommand | Новый example | NotRun |
| Production app MSIX/unpackaged, update/rollback, shutdown, fault injection | Source integration | NotRun |
| Внешние templates, NuGet distribution, package negatives, reference-count и performance baseline | Source/scripts | NotRun |

Будущие записи должны включать commit, Windows build, версии VS/MSVC/SDK, configuration, host publish path, package hash, полный первый error, минимальное воспроизведение, fix commit, command проверки и результат. Сначала определите этап отказа: build, native mapping, ABI, XAML resources, type projection или threading. Не объясняйте всё AOT и не пропускайте production verification из-за успеха Debug.

## 8. Дополнение по дальнейшей миграции

[cf77cd8](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/cf77cd8eaf28baf540d53282eee9f21ca36536b8) восстановил старое Island game extension через одобренную manifest declaration, active snapshot и проверку hash перед использованием, без произвольного process-control API. [b03b634](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/b03b6349fa426ffcb30970f0c9beec3ecdf12cef) добавил переиспользуемый URI helper PluginXaml.hpp, template Build-Plugin.ps1, исправление await C# event и package negative case. Полная Windows regression NotRun. Для v1 EmbeddedResource/XamlReader.Load, фактического добавления navigation и миграции game-library declaration см. [Migration](PluginSDK2-Migration.md); для различий PRI/XBF и незавершённой global resource integration — [XAML](PluginSDK2-Xaml.md).

### E16: CS0103 при сборке стандартного PrototypeHost — отсутствует AddOtherProvider

AddOtherProvider не является публичным API Application, это условно создаваемый XAML compiler member partial App. В upstream [CSharpAppPass1.tt](https://github.com/microsoft/microsoft-ui-xaml/blob/main/src/XamlCompiler/BuildTasks/Microsoft/Xaml/XamlCompiler/CodeGenerators/CSharpAppPass1.tt#L90-L99) условие генерации — `!ProjectInfo.GenerateProviderCode && !ProjectInfo.EnableTypeInfoReflection`; forwarding implementation `_AddOtherProvider` в Pass2 использует ту же проверку. `DoNotGenerateOtherProviders` задаёт GenerateProviderCode=false. PrototypeHost явно задаёт `EnableTypeInfoReflection=false` и `XamlCodeGenerationControlFlags=DoNotGenerateOtherProviders`, затем до App.InitializeComponent вызывает AddOtherProvider для регистрации `Microsoft.UI.Xaml.XamlTypeInfo.XamlControlsXamlMetaDataProvider`. После выключения автоматической генерации OtherProviders нужно восстановить platform controls provider, иначе XamlControlsResources стандартного App.xaml может не разрешиться. Plugin providers далее добавляются динамически через RegisterMetadataProvider. Не меняйте generated files и не используйте reflection. См. Microsoft [#5318](https://github.com/microsoft/microsoft-ui-xaml/issues/5318). Реальная CS0103 подтверждена; Windows Debug/Release/JIT/AOT Publish после исправления NotRun. Очистите obj/bin PrototypeHost и пересоберите; проверьте declaration AddOtherProvider в App.g.i.cs, implementation `_AddOtherProvider` в XamlTypeInfo.g.cs, запуск пустого host и загрузку внешней Page. Это исправление не доказывает интеграцию PRI resource mapping.

### E17: C++ Core случайно входит в compiled Page

Log показал, что Core выполняет Creating Page / LoadComponent URI, то есть runtime зашёл в code, предназначенный только для compiled. Раньше два package использовали общий TestPlugin.Native.dll, а factory выбиралась по PluginId. Устаревшая DLL, неверный package или смешанная build configuration могли дать этот симптом, но фактическая причина не доказана breakpoint/hash. Позже пользователь подтвердил восстановление Core. Для устранения coupling примеров `d8979f7` разделил projects и DLL; `cb53dcb` разнёс их по samples/CppCore и samples/CppCompiled; `f7bbe39` разрешил стандартный `.xaml`, сохранив compatibility для старого `.hxaml` input. Кнопки примеров PrototypeHost больше не fallback на bare DLL и логируют package ID/mode/entry/hash/viewId. Pack-Samples требует явную build configuration, Build-Samples выполняет build и упаковку. Проверенный внешний Page/XBF URI mechanism не менялся, compiled mode production не включался. Шесть позитивных комбинаций после разделения и обычный IL DLL test — NotRun; старый Debug успех Core не заменяет проверку build новых projects.

### E18: удаление поддержки .hxaml и дополнительной prevalidation bare DLL

SDK 2.0 не обязан сохранять backward compatibility: LoadXaml принимает только `.xaml` и проверяет manifest path; package size categorization тоже учитывает только `.xaml`. Чтобы увидеть реальное поведение обычной C# IL DLL в JIT/AOT PrototypeHost, отменили добавленную f7bbe39 дополнительную PE pre-check для bare DLL/shared loader (ValidateNativeEntry). Production `.hutao` сохраняет native PE/CorHeader check и подтверждение trust. Bare DLL передаётся непосредственно LoadLibraryExW; export HutaoPluginCreate ищется после успешного mapping. Фактический Windows error code NotRun. Это не добавляет поддержку обычных C# plugins.

### E19: C# AOT LoadXaml отклоняет стандартный .xaml

Фактический log 2026-11-27 показал, что C# OnInstall/OnLoad завершились, но LoadXaml из CreateViewCore выбросил UnauthorizedAccessException при проверке extension или validated file list, до XamlReader. Текущие source и Pack-Samples используют views/PluginPage.xaml; различайте старую DLL/package и bare DLL без resource manifest по реальному request и manifest. Две проверки разделили, в log добавили path, plugin ID и объявленный XAML. Build-Samples очищает старые C# publish output/package, явно задаёт publish output, поддерживает rebuild только CSharpAot. Общий NativePluginLoader перевели на CsWin32 P/Invoke, чтобы production app и PrototypeHost создавали одинаковые нужные Win32 calls; ABI, residency, search flags и диагностический путь bare DLL не изменились. Windows verification после fix NotRun.

### E20: фактическая загрузка обычной C# IL DLL и VS-first workflow

Пользователь сообщил, что JIT и AOT host не загружают `managed-fixture/TestPlugin.Aot.dll`. AOT log явно показывает EntryPointNotFoundException: HutaoPluginCreate / Win32 127. LoadLibraryExW успешно выполнил mapping, но UnmanagedCallersOnly в обычном Build — только metadata; native export создаёт Native AOT Publish. Путь загрузки managed plugin не добавляли. Существующие `.hutao` PE validation и bare DLL diagnostic сохраняются.

Повседневный flow упрощён: Build-Samples.ps1 удалён; VS Build Solution автоматически генерирует contracts и C++ DLL; C# использует VS NativeAot Publish profile; три sample упаковываются при необходимости через Pack-Samples, два внешних template используют только Pack-Plugin (без build); добавлен C# template Publish profile. Внутренний Generate-Contracts остаётся автоматическим; scripts distribution/negative cases не нужны ежедневно. Plugin compiled XAML по-прежнему зависит от физического XBF; PRI-only тогда не был проверен, поэтому прошедший внешний URI подход не изменили. Новая VS workflow Windows verification NotRun.

### E21: переход от физического XBF к embedded resource в PRI

Старый absolute URI успешно загружал Page, но дублировал XBF в deployment и требовал custom URI. `43dd0ce` перешёл на стандартный generated InitializeComponent, DisableEmbeddedXbf=false, packaging component PRI и routing PrototypeHost через ResourceManagerRequested + ResourceNotFound. Upstream MRT ResourceMap.cpp показывает, что ошибка TryGetValueWithContext также вызывает ResourceNotFound; WinUI ModernResourceProvider.cpp ищет Files/ path, а MRTResource.cpp загружает EmbeddedData. Используется отдельный ResourceManager/Context с копированием qualifier; PRI host не меняют, sealed ResourceMap и private hook не используют. Package требует одноимённый PRI и отклоняет standalone XBF; добавлены negative case и log попадания. ResourceMap.TryGetSubtree не вызывает этот callback; поведение x:Uid и полный набор qualifier не проверены. Старый Debug Pass не равен PRI-only Pass; новый путь тогда NotRun. Production host продолжал отклонять compiled; C# compiled отсутствовал.

### E22: C++ PRI-only проверен успешно; интеграция production host

27.11.2026 пользователь сообщил о TestPlugin.Native.hutao (SHA256 `585dd2390d3d29a887caf2ffffde072d620b0c9764f9e8c16b96fd9dfae030dc`): Generated InitializeComponent returned, Last embedded resource — Files/TestPlugin.Native/PluginPage.xbf, два Click, worker UI callback, async round trip и Exercise ABI завершились. Эти PRI-only проверки — Pass; publish mode host не указан. Commit c95e27c переместил PluginPriResources в production Service/Plugin, повторно используемый PrototypeHost через Compile Link. Production App подписывается на ResourceManagerRequested на этапе PreConstruct GeneratedConstructor; App.PluginXaml.cs явно реализует IXamlMetadataProvider, использует автоматический dependency lookup generated provider и добавляет поиск plugin provider. DoNotGenerateOtherProviders не используется; список сторонних control provider не зашит. Upstream CSharpTypeInfoPass2.tt генерирует отдельный XamlMetaDataProvider в pass1/pass2, тогда как публичный forwarding method App появляется только в pass2; поэтому явное forwarding interface использует отдельный generated provider. XamlProjectName закреплён как безопасное имя исходного project Snap_Hutao_Remastered. Compiled gate удалён для enable/startup/update. Новые production compile/runtime проверки NotRun. Loose/IPluginUi остаётся, так как C# compiled не реализован. E16/E21 описывают прошлое; ориентируйтесь на эту запись и текущие API/XAML guides.

## Дальнейшее архитектурное решение C# First

Новые business contracts используют CsWinRT 2.3.1 C# Authoring → WinMD → единые consumer projections. Проверенный core ABI сохраняется; это позволяет избежать неподходящих для WinRT типов публичного API всего приложения и конфликтов зависимостей генераторов. См. [Архитектура и проверка Authoring](PluginSDK2-Authoring.md). SourceGeneration PR #2 отвечает за XAML/AOT analysis и source generation, а не заменяет WinMD authoring. Текущая Windows runtime проверка NotRun.

## E16: CsWinRT 2.3.1 Authoring + WinMDOnly не создаёт WinRT.Module

Реальный Windows build (production app Debug / win-x64 / PublishAot=true) выдал в Services.Authoring project `ExportsType.g.cs(16,20): error CS0234: The type or namespace name 'Module' does not exist in the namespace 'WinRT'`. Локальный SourceGeneration test package создался, restore прошёл; ошибка возникла при компиляции Authoring, до main project и нативной компиляции Native AOT.

[Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L183-L190) пропускает GenerateSources в WinMDOnly mode, но [Execute](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L539-L551) всё равно генерирует ExportsType.g.cs при CsWinRTComponent=true; он вызывает `global::WinRT.Module.GetActivationFactory`. Обычно Module создаётся `cswinrt.exe -component`. Исправление: удалить CsWinRTGenerateWinMDOnly и связанный CompilerVisibleProperty, оставить полный Authoring и потреблять только WinMD через build dependency ReferenceOutputAssembly=false. Не пишите Module вручную, не обновляйте dependency и не отключайте AOT diagnostics. Исходная ошибка наблюдалась; Windows build после fix NotRun.
