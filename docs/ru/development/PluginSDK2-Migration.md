# Миграция с Plugin SDK 1.0 на 2.0

Если у вас есть старый `.hutao` plugin, **не меняйте только version manifest и не помещайте старую managed DLL в новый package.** Создайте project на новом template, затем перенесите business code и resources. Новый SDK сохраняет возможности lifecycle, settings, notifications, navigation, view, command и декларации game DLL. Меняется граница вызовов между host и plugin.

Базовая старая версия: [TestPlugin 2.0.2](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/2.0.2/src/Snap.Hutao.Plugin.SDK/TestPlugin). Код v1 ниже взят из примера или явно отмеченного сокращённого варианта; не предполагается, что старый code использовал compiled XAML.

## 1. Что требуется переписать?

| Поведение v1 | Переход на v2 | Текущий статус |
|---|---|---|
| Обычная C# DLL + AssemblyLoadContext | C# Native AOT shared DLL или C++/WinRT DLL | Native entry реализован; старая managed DLL несовместима |
| PluginMain attribute / HutaoPlugin | Export HutaoPluginCreate + SDK HutaoPlugin | Реализовано |
| Reference на application csproj / IServiceProvider | SDK NuGet + фиксированные WinRT services | Публичные services реализованы; произвольные внутренние не раскрываются |
| OnLoad/Install/Enable/Disable/Uninstall | Callback с теми же именами | Реализовано; порядок вызова строже |
| Reflection для поиска MainView и добавления NavigationViewItem | RegisterView + RegisterNavigationItem | Production navigation подключена; Windows regression ожидается |
| PluginScopedPage + .hxaml + XamlReader.Load | PluginView + LoadXaml / ParseXaml | Аналогичное поведение реализовано |
| Binding, ViewModel, ICommand | Собственный ViewModel plugin + AOT-generated property metadata | Полный test example есть; AOT regression ожидается |
| Settings int/bool/string | Context.Settings.Register + `PluginSetting<T>` | Storage совместим при совпадении ID, имени и типа |
| IMessenger / InfoBarMessage | Context.Notify | Реализовано |
| ITaskContext | CaptureDispatcher + InvokeAsync / RunOnUiAsync | Реализовано; повторный await ожидает regression |
| Каталог inject/ | Явные gameLibraries в manifest и capability game-libraries | Старый Island launch path восстановлен; совместимость с реальной игрой не проверена |
| Harmony, private fields, произвольные host API | Использовать публичные API; при нехватке business capability отдельно спроектировать contract | Общей замены нет; несовместимо |
| User scripts (динамическая компиляция C#) | Переписать нужную функциональность как native plugin | Старый script runtime не возвращается |
| ALC unload или замена DLL | Логическое disable; для замены перезапустить процесс | Hot-unload не поддерживается |
| GenerateHutaoPlugin | VS Build/Native AOT Publish + Pack-Plugin.ps1: staging→pack→verify | Script предоставлен; локальная проверка ожидается |
| Compiled .xaml / x:Bind | Compiled XAML для C++/C# + PRI с embedded XBF | C++ проверен в PrototypeHost; C# и production host ожидают проверки Windows |

«Реализовано» означает наличие code path, а не Pass всех комбинаций Windows/AOT.

## 2. Миграция project file

Старый v1 example содержит следующие элементы проекта:

```xml
<GenerateHutaoPlugin>true</GenerateHutaoPlugin>
<PackageReference Include="Snap.Hutao.Plugin.SDK" Version="1.0.0" />
<EmbeddedResource Include="TestPluginPage.hxaml">
  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
</EmbeddedResource>
<ProjectReference Include="..\..\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj" />
```

Удалите GenerateHutaoPlugin, старую SDK reference и ProjectReference приложения. Скопируйте новый `templates/CSharpPlugin`, измените имя проекта, plugin ID и manifest. Основные параметры нового проекта (полная настройка в template):

```xml
<PropertyGroup>
  <TargetFramework>net11.0-windows10.0.26100.0</TargetFramework>
  <OutputType>Library</OutputType>
  <RuntimeIdentifier>win-x64</RuntimeIdentifier>
  <PublishAot>true</PublishAot>
  <NativeLib>Shared</NativeLib>
  <SelfContained>true</SelfContained>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="Snap.Hutao.Plugin.SDK" Version="2.0.0-preview.1" />
  <PackageReference Include="Microsoft.Windows.CsWinRT" Version="2.3.1" />
  <PackageReference Include="Microsoft.WindowsAppSDK" Version="2.6.6-experimental" />
</ItemGroup>
```

**C# plugin обязан использовать Native AOT Publish.** Даже если host не использует AOT и project задаёт PublishAot=true, IL DLL от обычного `dotnet build` установить нельзя. Обычный Publish с PublishAot=false также не поддерживается. Host использует native DLL loader Windows и export HutaoPluginCreate; AssemblyLoadContext для загрузки CLR assembly больше не применяется. SDK не компилирует managed DLL в native code во время выполнения.

C++ plugin не требует Native AOT — compiler/linker уже создают native code. Используйте CppPlugin template и тот же Contracts.winmd.

## 3. Миграция lifecycle и settings

TestPlugin.OnLoad в v1:

```csharp
pluginService = context.ServiceProvider.GetRequiredService<IPluginService>();
Counter = new PluginSetting<int>(pluginService, nameof(Counter), 0);
Counter.Register(Manifest.Id, "Counter setting for Test Plugin");
messenger.Send(InfoBarMessage.Success("Hello Test Plugin"));
```

v2 (поля экземпляра plugin, не статический host type):

```csharp
private PluginSetting<int> counter = null!;
private PluginSetting<string> message = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Counter setting");
    message = context.Settings.Register("Message", "Default Message", "Message setting");
    context.Notify(NotificationKind.Success, "Hello Test Plugin");
}
```

При обновлении значений дождитесь сохранения:

```csharp
await counter.SetValueAsync(counter.Value + 1);
await message.SetValueAsync("New message");
await counter.ResetAsync();
```

Регистрируйте defaults в OnLoad, читайте/меняйте settings в active состоянии. Для миграции собственных file в OnInstall используйте Context.DataDirectory и сделайте операцию идемпотентной. Сохраняйте manifest ID, имена и типы settings, чтобы старые JSON могли быть прочитаны; не сбрасывайте все значения безусловно при установке.

## 4. Navigation: не нужно искать главное окно и использовать Harmony

В v1 example SetupPage вызывался в OnEnable, reflection находил MainView, обходил VisualTree, затем выполнялся код:

```csharp
navigationView!.MenuItems.Add(testPluginItem);
```

При нажатии напрямую заменялся Frame.Content; при пересоздании window Harmony patch добавлял item снова.

В v2 зарегистрируйте view и navigation item в OnEnable (полный компилируемый entry point и project file см. в [Getting Started](PluginSDK2-GettingStarted.md)):

```csharp
public override void OnEnable()
{
    Context.RegisterView("counter", CreateCounterView);
    Context.RegisterNavigationItem("counter-nav", "Counter", "\uE74C", "counter");
}

private PluginView CreateCounterView()
{
    Button button = new() { Content = "Show counter" };
    void Click(object sender, RoutedEventArgs args)
    {
        Context.Notify(NotificationKind.Information, $"Counter: {counter.Value}");
    }
    button.Click += Click;
    return new(button, () => button.Click -= Click);
}
```

Manifest capabilities должны включать navigation и notifications; используйте `ui.mode: programmatic` (если вызываете LoadXaml, перейдите на loose и добавьте xaml). Первый ID counter — ID view factory; counter-nav — ID menu item; последний аргумент counter ссылается на view. Несколько navigation items могут ссылаться на разные view. ID уникальны в пределах plugin. Glyph — символ font icon, а не путь к изображению.

После успешного enable в production Snap Hutao PluginService.Navigation читает contribution active sessions, а ServiceRecipientNavigationViewBehavior.RefreshPluginNavigation создаёт настоящий NavigationViewItem в MenuItems приложения. При нажатии PluginHostPage размещает UIElement, возвращённый CreateView. Плагину не нужно и невозможно получить MainView instance. При disable contribution отзываются и menu item удаляется; при пересоздании окна service создаёт его заново. Сейчас регистрация разрешена только в OnLoad/OnEnable; произвольно менять menu host нельзя. Новую навигацию нужно проверять в реальном host.

Эквивалентный C++ (в class, реализующем IHutaoPlugin и IPluginViewFactory):

```cpp
void OnEnable()
{
    auto contributions = context.Contributions();
    viewRegistration = contributions.RegisterView(L"counter", get_strong().as<IPluginViewFactory>());
    navigationRegistration = contributions.RegisterNavigationItem(
        L"counter-nav", L"Counter", L"\uE74C", L"counter");
}
```

См. [полный C++ template](../src/Snap.Hutao.Plugin.SDK/templates/CppPlugin/MyPlugin.cpp) с CreateView, IPluginView, OnClosing и Revoke. C# facade хранит registration token автоматически; C++ сохраняет и отзывает их самостоятельно.

## 5. UI, XAML и ViewModel

Ключевая часть v1 `TestPluginPage.hxaml.cs`:

```csharp
public TestPluginPage(HutaoPlugin plugin) : base(plugin)
{
    LoadXamlManually("TestPluginPage.hxaml");
}
```

Старый PluginScopedPage.LoadXamlManually сначала читал EmbeddedResource через Assembly.GetManifestResourceStream, а при отсутствии пробовал file рядом с Assembly.Location; затем вызывал XamlReader.Load(string) и присваивал результат Page.Content. Это не InitializeComponent, созданный XAML compiler, и собственный XBF/PRI plugin не использовались.

В v2 используйте стандартное расширение `.xaml`, тип item None вместо Page, поместите file в staging/views/ и вызовите:

```csharp
[WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
private PluginView CreateCounterView()
{
    FrameworkElement root = (FrameworkElement)Context.LoadXaml("views/Counter.xaml");
    CounterViewModel model = new(counter);
    root.DataContext = model;
    return new(root, () =>
    {
        root.DataContext = null;
        model.Dispose();
    });
}
```

CounterViewModel — ваш type; он не наследует ViewModel base class приложения. Минимальная bindable реализация для `TextBlock Text="{Binding Counter}"`:

```csharp
[WinRT.GeneratedBindableCustomProperty]
public sealed partial class CounterViewModel : System.ComponentModel.INotifyPropertyChanged, IDisposable
{
    private readonly PluginSetting<int> counter;
    private readonly IDisposable subscription;
    public CounterViewModel(PluginSetting<int> counter)
    {
        this.counter = counter;
        subscription = counter.Subscribe(() => PropertyChanged?.Invoke(this, new(nameof(Counter))));
    }
    public int Counter => counter.Value;
    public event System.ComponentModel.PropertyChangedEventHandler? PropertyChanged;
    public void Dispose() => subscription.Dispose();
}
```

Скопируйте `samples/CSharpAot/SampleViewModel.cs` и BindingPage.xaml, чтобы изучить OneWay, TwoWay, ICommand, INotifyPropertyChanged, GeneratedBindableCustomProperty. Полный code и раскладка ресурсов — в [XAML Guide](PluginSDK2-Xaml.md). Не считайте внутренние controls host, markup extension или reflection-based binding старого XAML публичным API.

## 6. Command, notification и threading

Замените v1 IMessenger/InfoBarMessage на Context.Notify. Получать IMessenger host не нужно. Зарегистрируйте command, доступный в plugin manager и PrototypeHost:

```csharp
public override void OnEnable()
{
    Context.RegisterCommand("increment", "Increment counter", async () =>
    {
        await counter.SetValueAsync(counter.Value + 1);
        Context.Notify(NotificationKind.Success, "Counter updated");
    });
}
```

Добавьте commands, settings, notifications в manifest capabilities. Async commands выполняются через SDK adapter. Для обычного UI Click явно вызывайте `Context.RunOnUiAsync(Func<Task>)`, а не ITaskContext host. До запуска background work захватите dispatcher в UI; в worker обрабатывайте только обычные данные, а dispatcher.InvokeAsync используйте для возврата в UI. См. API и Engineering Notes E14.

## 7. Существующие game DLL extension

В v1 [GameIslandInterop](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/2.0.2/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Game/Island/GameIslandInterop.cs) перечислял DLL из inject/ directory enabled plugins. Этот host extension point восстановлен в v2, но host больше не исполняет произвольные файлы только по наличию в каталоге: package должен явно объявить gameLibraries и capability game-libraries. В trust dialog пользователь видит конкретный запрос. Проверка package, active session и integrity выполняются host; plugin не вызывает API управления процессами Windows самостоятельно.

Для переноса существующего game extension используйте declaration из [Package Format](PluginSDK2-Packages.md), сохраняйте сторонние компоненты, которые разрешено распространять, и создайте новый v2 package. Валидный v2 native plugin entry всё равно обязателен; старый managed-only plugin нельзя переиспользовать напрямую. Это покрывает только существующий Island launch path для новой игры; обычный запуск, уже работающая игра и Resume не входят. PrototypeHost не запускает игру и не выполняет такие contribution. Отдельно проверьте лицензирование third-party components, правила игры, совместимость anti-cheat, безопасность аккаунта и расположение config file. ReShade не проверен.

## 8. Создание package, установка и проверка

По [Getting Started](PluginSDK2-GettingStarted.md) создайте или получите SDK distribution. После VS Build/Publish выполните Pack-Plugin.ps1 из template и проверьте `.hutao`. В production app удалите старый plugin (сохранив данные `Plugins/<id>`), установите новый package с тем же ID и подтвердите источник/hash. По порядку проверьте: enable, navigation item виден, view открыт, command работает, settings читаются/записываются, disable, повторный enable, restart, uninstall. Если есть game extension, тестируйте совместимость только в разрешённой контролируемой среде; успешная package validation не доказывает нормальную работу игры.

Не меняйте файлы установки приложения, не возвращайте Harmony/ALC, не используйте unpublished internal objects и не обходите механизмы безопасности игры. Если нужного business interface нет, отправьте минимальное воспроизведение и желаемый публичный service вместо зависимости от внутренней реализации.
