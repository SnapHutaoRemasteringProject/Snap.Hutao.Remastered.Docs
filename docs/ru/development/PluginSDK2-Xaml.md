# Руководство по разработке plugin XAML: loose XAML, Binding, XBF и PRI

## 1. Выбор способа сборки страницы

| Цель | Режим | Содержимое package |
|---|---|---|
| Создавать controls кодом или разбирать проблемы resource | `programmatic` | Native DLL |
| Использовать `x:Class`, `x:Bind`, XAML events в C# или C++ | `compiled` | Native DLL + одноимённый PRI с embedded XBF |
| Поддерживать страницу v2, уже использующую runtime parsing | `loose` | Native DLL + текстовый `.xaml` в package |

### C# compiled pages

Начните с C# project template SDK. Сначала откройте страницу по умолчанию и проверьте notification по нажатию, затем добавляйте свою страницу. Обычные приложения и plugins используют один compiler XAML WinUI. Поскольку plugin запускается в существующем instance WinUI application Hutao, project выдаёт DLL, а window/thread управляет host.

#### 1. Добавление Page в compile

Пусть `RootNamespace` project равен `Example.MyPlugin`. Объявите page type и button в `PluginPage.xaml`:

```xml
<Page x:Class="Example.MyPlugin.PluginPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel Spacing="8">
        <TextBlock Text="{x:Bind Title}" />
        <Button x:Name="ClickButton" Content="Отправить уведомление" />
    </StackPanel>
</Page>
```

`<Page Include="PluginPage.xaml" />` в project file передаёт страницу компилятору XAML. По `x:Class` compiler генерирует одноимённый partial class: InitializeComponent, код доступа x:Bind, поле ClickButton. Добавьте собственный partial class в тот же namespace:

```csharp
using Microsoft.UI.Xaml.Controls;

namespace Example.MyPlugin;

public sealed partial class PluginPage : Page
{
    public PluginPage() => InitializeComponent();

    public string Title => "My Plugin";

    internal Button ActionButton => ClickButton;
}
```

В этом примере `x:Bind Title` по умолчанию один раз читает свойство самой страницы. Если значение меняется в runtime, при необходимости задайте `Mode=OneWay` и реализуйте уведомления источника об изменении property. Обычный `{Binding ...}` ищет свойства по имени через `DataContext`. Для custom binding source в Native AOT нужны `[WinRT.GeneratedBindableCustomProperty]` и `partial`, чтобы CsWinRT генерировал XAML property lookup на этапе compile. Оба способа можно использовать на одной странице; `samples/CSharpAot/BindingPage.xaml` демонстрирует второй.

#### 2. Регистрация страницы и связь с lifecycle

Template регистрирует view factory в OnEnable и указывает её в navigation item. При каждом открытии factory создаёт новый независимый control tree. Основная часть `Plugin.cs`:

```csharp
private PluginView CreateView()
{
    PluginPage page = new();

    void Click(object sender, RoutedEventArgs args)
    {
        Context.Notify(NotificationKind.Success, "Hello from plugin");
    }

    page.ActionButton.Click += Click;
    return new(page, () => page.ActionButton.Click -= Click);
}
```

InitializeComponent загружает ресурсы страницы при конструировании. После закрытия страницы host вызывает cleanup callback PluginView. Для второй страницы добавьте ещё один item `Page` и зарегистрируйте другой view key. Страницы одного plugin разделяют PRI и metadata provider.

#### 3. Проверка metadata имени и двухэтапного compile

Template задаёт `XamlProjectName=Plugin`, поэтому полное имя generated provider WinUI — `Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider`. Он реализует IXamlMetadataProvider и сообщает host имена XAML types, properties и поведение activation. Укажите это полное имя в `ui.metadataProvider` в `manifest.template.json` и оставьте `ui.mode=compiled`. При смене namespace обновите x:Class страницы, C# file и manifest. Visual Studio template заменяет эти места автоматически.

У plugin два native export. Сначала host получает instance через HutaoPluginCreate; для compiled UI затем используется DllGetActivationFactory, чтобы получить описанный metadata provider. `XamlExports.cs` template перенаправляет вызов в generated type WinUI через `PluginXamlExport.GetActivationFactory<T>` SDK. Project сначала исключает этот file из default compile items, после MarkupCompilePass2 его добавляет `CompiledPluginXaml.targets`. Первый pass создаёт managed metadata для компилятора XAML, второй дополняет финальный generated code. Export компилируется после второго pass и ссылается на конечный provider.

#### 4. Publish, проверка resources и открытие страницы

В Developer PowerShell используйте профиль template `NativeAot`:

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
dumpbin /exports .\publish\MyPlugin.dll
makepri dump /if .\publish\MyPlugin.pri /of .\plugin-pri.xml /dt detailed /o
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

`DisableEmbeddedXbf=false` помещает созданный XBF как binary data в PRI (Package Resource Index). В `plugin-pri.xml` найдите `EmbeddedData` для `Files/MyPlugin/PluginPage.xbf`. XBF — скомпилированные данные страницы. В package остаются `bin/x64/MyPlugin.dll` и `bin/x64/MyPlugin.pri`; host загружает DLL и направляет resource lookup компонента в его PRI.

Откройте `artifacts/MyPlugin.hutao` в PrototypeHost, проверьте загрузку страницы, заголовок и нажатие кнопки. Затем повторите установку, enable и открытие страницы в обычном и Native AOT production host. При ошибке сначала проверьте совпадение имени DLL/PRI в package, затем сопоставьте полное имя provider из manifest с generated `XamlTypeInfo.g.cs`, после этого проверьте, что XBF в PRI действительно EmbeddedData.

## 2. Поддержка v2 plugin с loose XAML

Loose и compiled XAML теперь используют стандартное расширение `.xaml`. Компилируется ли файл, определяет тип project item (Build Action), а не расширение. C# template отключает default Page item; у loose XAML должен быть Build Action None. C++ Core помечает CoreView.xaml как None; только PluginPage.xaml в CppCompiled является Page. Loose XAML не создаёт XBF, code connections или отдельный PRI; compiled XAML обрабатывает compiler XAML. SDK 2.0 несовместим со старым `.hxaml`. При миграции переименуйте его в `.xaml` и согласуйте project item, package path и аргумент LoadXaml.

```xml
<!-- C#: не компилировать текстовый resource как Page -->
<PropertyGroup>
  <EnableDefaultPageItems>false</EnableDefaultPageItems>
</PropertyGroup>
<ItemGroup>
  <Page Remove="resources\views\Main.xaml" />
  <None Update="resources\views\Main.xaml" />
</ItemGroup>
```

```xml
<!-- C++: item задаётся отдельно в каждом project -->
<None Include="CoreView.xaml" />
<!-- Только в CppCompiled project: -->
<Page Include="PluginPage.xaml" />
```

Перед pack скопируйте resource в staging. Для loose копируется исходный `.xaml`, для compiled — component PRI с embedded XBF (не отдельный `.xbf`). Не объявляйте один file одновременно как None и Page.

Пример предназначен существующему v2 project с `ui.mode=loose` и объявленной capability `xaml`. Создайте `resources/views/Main.xaml`:

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Spacing="8">
    <TextBlock x:Name="CountText" Text="0" />
    <Button x:Name="IncrementButton" Content="Increment" />
</StackPanel>
```

Оставьте Exports из template и замените class MyPlugin следующим кодом. Нужные using:

```csharp
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Snap.Hutao.Plugin.Contracts;
using Snap.Hutao.Plugin.SDK;
```

```csharp
public sealed class MyPlugin : HutaoPlugin
{
    private PluginSetting<int> counter = null!;

    public override void OnLoad(PluginContext context)
    {
        counter = context.Settings.Register("Counter", 0, "Click count");
    }

    public override void OnEnable()
    {
        Context.RegisterView("main", CreateView);
        Context.RegisterNavigationItem("main-nav", "My Counter", "\uE74C", "main");
    }

    [WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
    [WinRT.DynamicWindowsRuntimeCast(typeof(TextBlock))]
    [WinRT.DynamicWindowsRuntimeCast(typeof(Button))]
    private PluginView CreateView()
    {
        FrameworkElement root = (FrameworkElement)Context.LoadXaml("resources/views/Main.xaml");
        TextBlock count = (TextBlock)root.FindName("CountText");
        Button button = (Button)root.FindName("IncrementButton");
        bool closed = false;
        bool busy = false;

        void Refresh() => count.Text = counter.Value.ToString();
        Refresh();
        IDisposable subscription = counter.Subscribe(Refresh);

        async void Increment(object sender, RoutedEventArgs args)
        {
            try
            {
                await Context.RunOnUiAsync(async () =>
                {
                    if (closed || busy) return;
                    busy = true;
                    try { await counter.SetValueAsync(counter.Value + 1); }
                    finally { busy = false; }
                });
            }
            catch (Exception error) { System.Diagnostics.Debug.WriteLine(error); }
        }

        button.Click += Increment;
        return new(root, () =>
        {
            closed = true;
            button.Click -= Increment;
            subscription.Dispose();
        });
    }
}
```

Измените manifest:

```json
"ui": { "mode": "loose" },
"capabilities": ["navigation", "settings", "xaml"]
```

Рекомендуется положить Main.xaml прямо в `resources/views/Main.xaml` template project. Pack-Plugin.ps1 копирует весь `resources` в staging и сохраняет path; script менять не нужно. Равносильные ручные команды staging (не добавляйте file после pack):

```powershell
New-Item -ItemType Directory -Force (Join-Path $stage 'resources\views') | Out-Null
Copy-Item -LiteralPath (Join-Path $root 'resources\views\Main.xaml') -Destination (Join-Path $stage 'resources\views\Main.xaml')
```

Итоговые файлы package: `manifest.json`, `bin/x64/MyPlugin.dll`, `resources/views/Main.xaml`. Имя должно совпадать с аргументом LoadXaml. При каждом открытии создаётся новый control tree; при закрытии снимаются event и setting subscription.

Реализация LoadXaml в host: проверяет capability xaml, active state и loose mode → разрешает manifest-relative path внутри PackageDirectory → читает текст → XamlReader.Load → возвращает UIElement. Она не вызывает GetManifestResourceStream plugin assembly и не выполняет code, созданный XAML compiler. Не используйте x:Class, x:Bind или `Click="Increment"`; подключайте events явно в C#/C++. DynamicWindowsRuntimeCast сохраняет WinRT runtime-class cast для AOT, но не генерирует bindable property.

## 3. Настоящий Binding

Чтобы отделить controls от business state, используйте собственный ViewModel plugin. Полные reference:

- [SampleViewModel.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs)
- [BindingPage.xaml](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)
- CreateBindingView() в [TestPlugin.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/TestPlugin.cs)

XAML:

```xml
<TextBlock Text="{Binding Counter, Mode=OneWay}" />
<TextBox Text="{Binding Message, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
<Button Content="Save message" Command="{Binding SaveCommand}" />
```

На model используйте `[WinRT.GeneratedBindableCustomProperty]` + partial для генерации WinRT-доступных properties, INotifyPropertyChanged для уведомлений и ICommand для действий кнопок. Задайте `root.DataContext=model`; в OnClosing очистите DataContext и вызовите Dispose. В отличие от обычного JIT Binding v1, Native AOT не должен полагаться на runtime reflection для поиска произвольных CLR properties. Setting observer вызывает PropertyChanged после сохранения, а TwoWay draft записывается в settings через SaveCommand. Для этого примера ещё требуется проверка на реальной комбинации AOT host × AOT plugin.

## 4. Почему относительные path в XAML могут не работать?

Различайте три типа path:

| Path | Кто разрешает |
|---|---|
| Context.LoadXaml("resources/views/Main.xaml") | SDK host по manifest path workspace данного plugin |
| ms-appx:///Assets/Logo.png | WinUI package/application resource resolver; по умолчанию ресурсы host |
| ms-resource:///Resources/Title или x:Uid | MRT Core resource manager; зависит от resource mapping/PRI |

Загрузка plugin DLL в процесс host через LoadLibrary не переключает application resource root WinUI на каталог рядом с DLL. `XamlReader.Load(string)` также не создаёт plugin-private root для относительных Source URI на основании расположения `.xaml` на диске. Не используйте install directory host как workspace plugin.

Для обычных изображений явно читайте файл, поставляемый в package plugin. Пример создания bitmap в C# на UI thread:

```csharp
using Windows.Storage;
using Microsoft.UI.Xaml.Media.Imaging;

string path = Path.Combine(Context.PackageDirectory, "assets", "logo.png");
StorageFile file = await StorageFile.GetFileFromPathAsync(path);
using var stream = await file.OpenAsync(FileAccessMode.Read);
BitmapImage bitmap = new();
await bitmap.SetSourceAsync(stream);
// Присвоить Image.Source
image.Source = bitmap;
```

File должен находиться в staging/assets/logo.png и не изменяться после упаковки. Это прямое чтение собственного package resource плагином, а не новый SDK ABI. Ограничивайте динамический string path корнем ресурсов plugin от path traversal; пользовательские данные записывайте в DataDirectory. Не делайте вывод, что XAML ResourceDictionary.Source, x:Uid и вложенные custom controls автоматически поддерживаются.

## 5. Что именно делает текущий эксперимент C++ compiled XAML?

См. реальный source [TestPlugin.Native](../src/Snap.Hutao.Plugin.SDK/samples/CppCompiled). Это WinUI Runtime Component, а не отдельное Application. В нём есть PluginPage.idl, PluginPage.xaml и PluginPage.xaml.h/.cpp. IDL задаёт runtime class, x:Class в XAML подключает generated code:

```xml
<Page x:Class="TestPlugin.Native.PluginPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel>
        <TextBlock Text="{x:Bind TitleText, Mode=OneTime}" />
        <Button x:Name="ClickButton" Content="Click" Click="OnClick" />
        <TextBlock x:Name="StatusText" />
    </StackPanel>
</Page>
```

XAML compiler генерирует `.g.h`/`.g.cpp`, connection code вроде Connect/GetBindingConnector и PluginPage.xbf. Стандартный InitializeComponent использует logical URI наподобие `ms-appx:///TestPlugin.Native/PluginPage.xaml`. При сбое resource lookup host ранее выдавал 0x80004005 Cannot locate resource, затем XamlParseException. Простая замена UserControl на Page этого не исправляет.

Старый Debug эксперимент загружал отдельный XBF по absolute URI и подтвердил базовую цепочку внешнего Page/Metadata Provider. Новый способ убирает такое размещение. Компонент project задаёт следующие свойства, сохраняя обычную компиляцию WinUI:

```xml
<EnablePriGenTooling>true</EnablePriGenTooling>
<AppxGeneratePriEnabled>true</AppxGeneratePriEnabled>
<DisableEmbeddedXbf>false</DisableEmbeddedXbf>
```

Разработчикам plugin не требуется составлять абсолютный URI workspace. В C++ example отложенная инициализация оставлена лишь для передачи plugin context до вызова native метода, сгенерированного compiler:

```cpp
void PluginPage::InitializeComponent()
{
    // Отложить первый make_self, пока не доступен plugin context.
}

void PluginPage::InitializePluginView(IPluginContext const& context)
{
    if (_contentLoaded) throw winrt::hresult_illegal_method_call();
    m_context = context;
    PluginPageT<PluginPage>::InitializeComponent();
}
```

Generated method продолжает использовать исходный URI `ms-appx:///TestPlugin.Native/PluginPage.xaml` и code Connect, GetBindingConnector, x:Bind. Не составляйте LoadComponent URI вручную; старый PluginXaml.hpp удалён.

### Как host распознаёт PRI?

Native DLL, Metadata Provider и PRI решают разные задачи. До InitializeComponent PrototypeHost подписывается на Application.ResourceManagerRequested в App constructor и передаёт WinUI обычный MRT Core ResourceManager:

```csharp
ResourceManagerRequested += (_, args) =>
{
    pluginResources ??= new PluginPriResources();
    args.CustomResourceManager = pluginResources.Manager;
};
```

PluginPriResources подписывается на ResourceNotFound настоящего ResourceManager. Обычные ресурсы host по-прежнему идут через существующий PRI. Только если lookup host не удался и имя относится к зарегистрированному plugin component, проверяется PRI этого компонента. Регистрация выполняется после загрузки одобренного package и до OnLoad вместе с Metadata Provider. Основная логика:

```csharp
ResourceContext context = component.Manager.CreateResourceContext();
// Реализация копирует qualifier values из host context.
ResourceCandidate? candidate = component.Manager.MainResourceMap.TryGetValue(key, context);
if (candidate?.Kind == ResourceCandidateKind.EmbeddedData)
    args.SetResolvedCandidate(candidate);
```

Полный source: [PluginPriResources.cs](../src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin/PluginPriResources.cs). MRT Context принадлежит создавшему его Manager, поэтому нельзя напрямую передавать context host другой PRI; копируйте language/scale/theme qualifiers. Для routing component используется имя DLL без `.dll` как уникальный resource prefix. Например, TestPlugin.Native.dll соответствует `Files/TestPlugin.Native/...`; PRI компонента может использовать этот prefix или path относительно component root. Generated URI prefix должен совпадать с DLL name и не дублировать host/другой component. Lookup host имеет приоритет и не перезаписывает существующий ресурс. FilePath candidate не обрабатывается, временный XBF не создаётся, PRI host не меняется. Resource mapping остаётся до завершения процесса вместе с resident DLL.

Metadata Provider обязателен: manifest задаёт `ui.mode=compiled`, `metadataProvider=TestPlugin.Native.XamlMetaDataProvider`; оба host получают provider через DllGetActivationFactory. PrototypeHost продолжает использовать проверенный App.AddOtherProvider. Production application не может выключить автоматическую регистрацию существующих control library, поэтому App.PluginXaml.cs явно реализует IXamlMetadataProvider: сначала ищет полный generated host provider, затем plugin provider. PreConstruct подписывается на ResourceManagerRequested до того, как source-generated constructor вызовет InitializeComponent. Оба используют один PluginPriResources и не меняют PRI host. C# compiled projects используют тот же export и routing. Production JIT/AOT build и новый C# path ещё требуют проверки Windows.

## 6. PRI и XBF: размещение и проверка

XBF — реальные бинарные page data для runtime. PRI может содержать данные (EmbeddedData) или file path (FilePath). `DisableEmbeddedXbf=false` разрешает встраивание XBF в PRI, но **не означает, что каталог build перестанет создавать `.xbf`**. Отдельный `.xbf` может быть промежуточным toolchain file, но не deployment file compiled package SDK 2.0.

Структура package:

```text
TestPlugin.Native.hutao
  manifest.json
  bin/x64/
    TestPlugin.Native.dll
    TestPlugin.Native.pri
```

PRI должен находиться рядом с entry DLL, иметь то же имя и расширение `.pri`, а также входить в files hash manifest. Pack-Samples.ps1 берёт PRI из component Build output и нормализует имя в TestPlugin.Native.pri; если файла нет, завершается ошибкой и не ищет XBF в obj. Package validation отклоняет compiled package без соответствующего PRI или с отдельным `.xbf`. Наличие PRI не доказывает embedding; проверьте MRT EmbeddedData candidate и фактическую инициализацию Page.

Только диагностическая проверка (не обязательна для ежедневной разработки), из Developer PowerShell:

```powershell
$pri = Get-ChildItem .\artifacts\native\Debug\compiled -Filter *.pri -File
foreach ($file in $pri) {
    makepri dump /if $file.FullName /of ($file.FullName + '.xml') /o
    if ($LASTEXITCODE -ne 0) { throw "makepri dump failed: $($file.FullName)" }
}
```

В XML dump найдите имя resource PluginPage.xbf и тип candidate; подтвердите, что это embedded data, а не Path. При запуске PrototypeHost убедитесь, что `[PluginPRI] Last embedded resource` показывает имя plugin resource (не none), а Generated InitializeComponent returned, x:Bind text и Click успешны. Проверяйте новый package без отдельного XBF; Pass со старым absolute URI не подходит.

Upstream references: [ResourceManagerRequested](https://learn.microsoft.com/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.application.resourcemanagerrequested), [MRT ResourceMap.cpp](https://github.com/microsoft/WindowsAppSDK/blob/main/dev/MRTCore/mrt/Microsoft.Windows.ApplicationModel.Resources/src/ResourceMap.cpp), [WinUI ModernResourceProvider.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/ModernResourceProvider.cpp), [MRTResource.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/MRTResource.cpp). При неудаче TryGetValue также вызывается ResourceNotFound, после чего WinUI может использовать EmbeddedData. См. [WinUI #10308](https://github.com/microsoft/microsoft-ui-xaml/issues/10308) о дублирующемся deploy XBF.

2026-11-27 пользователь подтвердил PRI-only инициализацию страницы, попадание в embedded resource, Click и async command в PrototypeHost. TryGetSubtree, используемый x:Uid, не вызывает этот callback, поэтому автоматическая локализация property package не обещана. Обычные file candidate, resources между components, nested dictionaries, несколько threads/plugins и JIT/AOT host требуют отдельной проверки. В production app подключён тот же PRI routing; JIT/AOT compile/startup/runtime ещё предстоит проверить.

## 7. Порядок тестирования

Сначала пройдите programmatic → loose + event → loose + Binding, затем отдельно запускайте compiled эксперимент. Проверьте фактические package files, создание страницы, Click, x:Bind, закрытие и повторное открытие; затем тему, nested controls, оба опубликованных host и несколько plugins. Кроме пунктов, уже подтверждённых пользователем, остальные сочетания resources/Binding проверьте по [Testing](PluginSDK2-Testing.md).
