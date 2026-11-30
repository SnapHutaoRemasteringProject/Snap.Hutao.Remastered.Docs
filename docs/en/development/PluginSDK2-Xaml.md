# Plugin XAML Development Guide: Loose XAML, Binding, XBF, and PRI

## 1. Choose a page build mode

| Goal | Mode | Package contents |
|---|---|---|
| Create controls in code or investigate resource issues | `programmatic` | Native DLL |
| Use `x:Class`, `x:Bind`, or XAML events in C# or C++ | `compiled` | Native DLL + same-name PRI containing embedded XBF |
| Maintain a v2 page already using runtime parsing | `loose` | Native DLL + text `.xaml` in package |

### C# compiled pages

Start with the SDK C# project template. Open the default page and verify the click notification before adding your own page. Regular apps and plugins use the same WinUI XAML compiler. Because a plugin runs inside Hutao's existing WinUI application instance, the project outputs a DLL and the host manages the window and threads.

#### 1. Add a page to compilation

Suppose the project's `RootNamespace` is `Example.MyPlugin`. Declare the page type and button in `PluginPage.xaml`:

```xml
<Page x:Class="Example.MyPlugin.PluginPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel Spacing="8">
        <TextBlock Text="{x:Bind Title}" />
        <Button x:Name="ClickButton" Content="Send notification" />
    </StackPanel>
</Page>
```

`<Page Include="PluginPage.xaml" />` in the project file passes the page to the XAML compiler. The compiler uses `x:Class` to generate a same-name partial class with InitializeComponent, x:Bind access code, and a ClickButton field. Add your own partial class in the same namespace:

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

Here, `x:Bind Title` reads the page's property once by default. If the value changes at runtime, set `Mode=OneWay` as needed and provide property-change notifications. Traditional `{Binding ...}` finds properties by name through `DataContext`. Under Native AOT, a custom binding source needs `[WinRT.GeneratedBindableCustomProperty]` and `partial` so CsWinRT generates the property lookup required by XAML at compile time. Both approaches can be used on the same page; `samples/CSharpAot/BindingPage.xaml` demonstrates the latter.

#### 2. Register the page and connect its lifecycle

The template registers a view factory in OnEnable, then points a navigation item to it. The factory is called each time the page opens and creates an independent control tree. Core code from `Plugin.cs`:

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

InitializeComponent loads page resources during construction. The host calls PluginView's cleanup callback after closing the page. To add a second page, add another `Page` item and register another view key. Pages in the same plugin share the PRI and metadata provider.

#### 3. Check metadata names and two-pass compilation

The template sets `XamlProjectName=Plugin`, so WinUI's generated provider has full type name `Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider`. It implements IXamlMetadataProvider and supplies XAML type names, properties, and activation behavior to the host. Put this full name in `ui.metadataProvider` in `manifest.template.json` and keep `ui.mode=compiled`. When renaming the namespace, change the page's x:Class, C# file, and manifest too. The Visual Studio template substitutes these locations.

The plugin has two native exports. The host first obtains the plugin instance through HutaoPluginCreate; compiled UI then uses DllGetActivationFactory to obtain the metadata provider above. The template's `XamlExports.cs` forwards to the WinUI-generated type through the SDK's `PluginXamlExport.GetActivationFactory<T>`. The project removes this file from default compile items first; the SDK's `CompiledPluginXaml.targets` adds it after MarkupCompilePass2. Pass one generates managed metadata for the XAML compiler; pass two completes final generated code. The export is compiled after pass two and references the final provider.

#### 4. Publish, inspect resources, and open the page

Use the template's `NativeAot` configuration in Developer PowerShell:

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
dumpbin /exports .\publish\MyPlugin.dll
makepri dump /if .\publish\MyPlugin.pri /of .\plugin-pri.xml /dt detailed /o
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

`DisableEmbeddedXbf=false` places generated XBF in the PRI (Package Resource Index) as binary data. In `plugin-pri.xml`, find the `EmbeddedData` for `Files/MyPlugin/PluginPage.xbf`. XBF is the compiled page data. The package keeps `bin/x64/MyPlugin.dll` and `bin/x64/MyPlugin.pri`; the host loads the DLL and routes that component's resource lookups to its PRI.

Open `artifacts/MyPlugin.hutao` in PrototypeHost and check page load, title, and button click. Then repeat installation, enable, and page opening in both regular and Native AOT production hosts. If loading fails, first check that DLL and PRI in the package have matching names, then compare the full provider type in the manifest with generated `XamlTypeInfo.g.cs`, and finally verify that the PRI's XBF is actually embedded data.

## 2. Maintain a v2 plugin using loose XAML

Both loose and compiled XAML now use the standard `.xaml` extension. Whether a file is compiled depends on its project item type (Build Action), not the extension. The C# template disables default Page items; make sure loose XAML has Build Action None. The C++ Core project marks CoreView.xaml as None; only PluginPage.xaml in CppCompiled is a Page. Loose XAML produces no XBF, code-behind connections, or private PRI; compiled XAML is processed by the XAML compiler. SDK 2.0 is not compatible with old `.hxaml` files. During migration, rename to `.xaml` and update the project item, package path, and LoadXaml argument.

```xml
<!-- C#: do not compile text resources as Pages -->
<PropertyGroup>
  <EnableDefaultPageItems>false</EnableDefaultPageItems>
</PropertyGroup>
<ItemGroup>
  <Page Remove="resources\views\Main.xaml" />
  <None Update="resources\views\Main.xaml" />
</ItemGroup>
```

```xml
<!-- C++: declare separately in each project -->
<None Include="CoreView.xaml" />
<!-- Only in the CppCompiled project: -->
<Page Include="PluginPage.xaml" />
```

Copy either resource into staging before packaging: loose mode copies the `.xaml` source; compiled mode copies the component PRI containing XBF (not a standalone `.xbf`). Do not include one file as both None and Page.

The following example is for an existing v2 project using `ui.mode=loose` and declaring the `xaml` capability. Create `resources/views/Main.xaml`:

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Spacing="8">
    <TextBlock x:Name="CountText" Text="0" />
    <Button x:Name="IncrementButton" Content="Increment" />
</StackPanel>
```

Keep the template's Exports and replace the MyPlugin class with this implementation. Required using directives:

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

Change the manifest to:

```json
"ui": { "mode": "loose" },
"capabilities": ["navigation", "settings", "xaml"]
```

We recommend placing Main.xaml at `resources/views/Main.xaml` in the template project. Pack-Plugin.ps1 copies the entire resources directory to staging and preserves that path; no script edit is needed. Equivalent manual staging commands (do not add files after packing):

```powershell
New-Item -ItemType Directory -Force (Join-Path $stage 'resources\views') | Out-Null
Copy-Item -LiteralPath (Join-Path $root 'resources\views\Main.xaml') -Destination (Join-Path $stage 'resources\views\Main.xaml')
```

Final package files: `manifest.json`, `bin/x64/MyPlugin.dll`, and `resources/views/Main.xaml`. The filename must match the LoadXaml argument. Each view opening creates a new control tree; close revokes event handlers and setting subscriptions.

Host implementation of LoadXaml: check xaml capability, active state, and loose mode → resolve manifest-relative path inside PackageDirectory → read text → XamlReader.Load → return UIElement. It does not call the plugin assembly's GetManifestResourceStream and does not execute XAML-compiler-generated code. Do not use x:Class, x:Bind, or `Click="Increment"`; explicitly connect events in C# or C++. DynamicWindowsRuntimeCast preserves WinRT runtime-class cast support for AOT; it does not generate bindable properties.

## 3. Use real Binding

When you need to separate controls from business state, use a plugin-owned ViewModel. Complete references:

- [SampleViewModel.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs)
- [BindingPage.xaml](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)
- CreateBindingView() in [TestPlugin.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/TestPlugin.cs)

XAML:

```xml
<TextBlock Text="{Binding Counter, Mode=OneWay}" />
<TextBox Text="{Binding Message, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
<Button Content="Save message" Command="{Binding SaveCommand}" />
```

Use `[WinRT.GeneratedBindableCustomProperty]` + partial on the model to generate WinRT-accessible properties, INotifyPropertyChanged for updates, and ICommand for button actions. Set `root.DataContext=model`; OnClosing clears DataContext and calls Dispose. Unlike ordinary v1 JIT Binding, Native AOT must not depend on runtime reflection to discover arbitrary CLR properties. Setting observers raise PropertyChanged after persistence; the TwoWay draft is saved by SaveCommand. This example still requires verification on a real AOT host × AOT plugin.

## 4. Why can relative paths in XAML fail?

Distinguish these three path types:

| Path | Resolver |
|---|---|
| Context.LoadXaml("resources/views/Main.xaml") | SDK host, using the plugin workspace's manifest paths |
| ms-appx:///Assets/Logo.png | WinUI package/application resource resolver; defaults to host resources |
| ms-resource:///Resources/Title or x:Uid | MRT Core resource manager; depends on resource mapping/PRI |

Mapping a plugin DLL into the host with LoadLibrary does not change WinUI's application resource root to the directory beside that DLL. `XamlReader.Load(string)` also does not create a plugin-private root for relative Source URIs based on the on-disk location of a `.xaml` file. Do not use the host installation directory as the plugin workspace.

For ordinary images, explicitly read a file distributed in the plugin package. For example, create a bitmap on the C# UI thread:

```csharp
using Windows.Storage;
using Microsoft.UI.Xaml.Media.Imaging;

string path = Path.Combine(Context.PackageDirectory, "assets", "logo.png");
StorageFile file = await StorageFile.GetFileFromPathAsync(path);
using var stream = await file.OpenAsync(FileAccessMode.Read);
BitmapImage bitmap = new();
await bitmap.SetSourceAsync(stream);
// Assign to your Image.Source
image.Source = bitmap;
```

The file must be in staging/assets/logo.png and must not be changed after packing. This example reads a resource packaged with the plugin; it does not add SDK ABI. Restrict dynamic string paths to the plugin resource root to avoid path traversal; write user data to DataDirectory. Do not infer automatic resource resolution support for XAML ResourceDictionary.Source, x:Uid, or nested custom controls.

## 5. What does the current C++ compiled-XAML experiment do?

See the real source [TestPlugin.Native](../src/Snap.Hutao.Plugin.SDK/samples/CppCompiled). This is a WinUI Runtime Component, not a standalone Application. It contains PluginPage.idl, PluginPage.xaml, and PluginPage.xaml.h/.cpp. IDL defines the runtime class; x:Class in XAML connects it to generated code:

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

The XAML compiler generates `.g.h` / `.g.cpp`, connection code such as Connect/GetBindingConnector, and PluginPage.xbf. The default InitializeComponent uses a logical URI similar to `ms-appx:///TestPlugin.Native/PluginPage.xaml`. When host resource lookup failed, it reported 0x80004005 Cannot locate resource and then XamlParseException. Merely changing UserControl to Page does not fix it.

An older Debug experiment loaded standalone XBF by absolute URI and proved the basic external Page/Metadata Provider path. The new deployment removes that approach. The component project sets these properties while keeping the normal WinUI compilation flow:

```xml
<EnablePriGenTooling>true</EnablePriGenTooling>
<AppxGeneratePriEnabled>true</AppxGeneratePriEnabled>
<DisableEmbeddedXbf>false</DisableEmbeddedXbf>
```

Plugin developers do not need to construct an absolute URI to the plugin workspace. The C++ sample retains delayed initialization only so it can set plugin context before calling the compiler-generated native method:

```cpp
void PluginPage::InitializeComponent()
{
    // Delay the initial make_self call until plugin context is available.
}

void PluginPage::InitializePluginView(IPluginContext const& context)
{
    if (_contentLoaded) throw winrt::hresult_illegal_method_call();
    m_context = context;
    PluginPageT<PluginPage>::InitializeComponent();
}
```

The generated method continues using the original `ms-appx:///TestPlugin.Native/PluginPage.xaml` URI and original Connect, GetBindingConnector, and x:Bind code. Do not write LoadComponent URIs by hand; the old PluginXaml.hpp was removed.

### How does the host recognize a PRI?

Native DLL, Metadata Provider, and PRI solve different problems. Before InitializeComponent, PrototypeHost subscribes to Application.ResourceManagerRequested in the App constructor and supplies WinUI with a regular MRT Core ResourceManager:

```csharp
ResourceManagerRequested += (_, args) =>
{
    pluginResources ??= new PluginPriResources();
    args.CustomResourceManager = pluginResources.Manager;
};
```

PluginPriResources subscribes to ResourceNotFound on the real ResourceManager. Normal host resources still use the existing PRI. Only if the host lookup fails and the name belongs to a registered plugin component does it check that component's PRI. Registration happens after loading an approved package and before OnLoad (together with Metadata Provider registration). Core logic:

```csharp
ResourceContext context = component.Manager.CreateResourceContext();
// The actual implementation copies qualifier values from the host context.
ResourceCandidate? candidate = component.Manager.MainResourceMap.TryGetValue(key, context);
if (candidate?.Kind == ResourceCandidateKind.EmbeddedData)
    args.SetResolvedCandidate(candidate);
```

Full source: [PluginPriResources.cs](../src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin/PluginPriResources.cs). An MRT Context belongs to the Manager that created it, so do not pass a host context unchanged to another PRI; copy qualifiers such as language, scale, and theme. Component routing uses the DLL filename (without `.dll`) as a unique resource prefix. For example, TestPlugin.Native.dll maps to `Files/TestPlugin.Native/...`; the component's PRI can use that prefix or a path relative to its component root. The compiler-generated URI prefix must match the DLL filename and must not conflict with the host or another component. Host lookup has priority; existing resources are not overridden. FilePath candidates are not handled, temporary XBF is not written, and host PRI is not modified. Resource mappings remain until process exit with the resident DLL.

The Metadata Provider is still required: manifest uses `ui.mode=compiled` and `metadataProvider=TestPlugin.Native.XamlMetaDataProvider`; both hosts obtain the provider with DllGetActivationFactory. PrototypeHost continues to use the verified App.AddOtherProvider. The production app cannot disable automatic registration for existing control libraries, so App.PluginXaml.cs explicitly implements IXamlMetadataProvider, first querying the full compiler-generated host provider and then the plugin provider. PreConstruct subscribes to ResourceManagerRequested before the source-generated constructor calls InitializeComponent. Both share PluginPriResources without changing the host PRI. C# compiled projects use the same export and host PRI routing. The production host's regular and AOT builds and the new C# path still need Windows verification.

## 6. PRI and XBF: deployment and verification

XBF is the actual runtime binary page data. PRI can contain data (EmbeddedData) or a file path (FilePath). `DisableEmbeddedXbf=false` allows embedding XBF data in the PRI; **it does not mean the build directory stops producing `.xbf` files**. A standalone `.xbf` may exist as a toolchain intermediate, but it is not a deployment file in an SDK 2.0 compiled package.

Example package:

```text
TestPlugin.Native.hutao
  manifest.json
  bin/x64/
    TestPlugin.Native.dll
    TestPlugin.Native.pri
```

PRI must be next to the entry DLL with the same filename and `.pri` extension, and be included in the files hash manifest. Pack-Samples.ps1 reads the PRI from component Build output and normalizes the name to TestPlugin.Native.pri; it fails if missing and does not search obj for XBF. Package validation rejects a compiled package without its corresponding PRI or with a standalone `.xbf`. A PRI's presence does not prove that data is embedded; verify the MRT EmbeddedData candidate and actual Page initialization.

Diagnostic check only (not required for daily development), from Developer PowerShell:

```powershell
$pri = Get-ChildItem .\artifacts\native\Debug\compiled -Filter *.pri -File
foreach ($file in $pri) {
    makepri dump /if $file.FullName /of ($file.FullName + '.xml') /o
    if ($LASTEXITCODE -ne 0) { throw "makepri dump failed: $($file.FullName)" }
}
```

In the XML dump, find PluginPage.xbf's resource name and candidate type; confirm it is embedded data, not Path. When running PrototypeHost, check that `[PluginPRI] Last embedded resource` shows the plugin resource name (not none), and that Generated InitializeComponent returned, x:Bind text, and Click all succeed. Test a new package without standalone XBF; an old absolute-URI Pass does not count.

Upstream references: [ResourceManagerRequested](https://learn.microsoft.com/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.application.resourcemanagerrequested), [MRT ResourceMap.cpp](https://github.com/microsoft/WindowsAppSDK/blob/main/dev/MRTCore/mrt/Microsoft.Windows.ApplicationModel.Resources/src/ResourceMap.cpp), [WinUI ModernResourceProvider.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/ModernResourceProvider.cpp), and [MRTResource.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/MRTResource.cpp). A failed TryGetValue also triggers ResourceNotFound, allowing WinUI to consume EmbeddedData. See [WinUI #10308](https://github.com/microsoft/microsoft-ui-xaml/issues/10308) for a report about duplicate XBF deployment.

On 2026-11-27, the user verified PRI-only page initialization, embedded-resource lookup, Click, and async command in PrototypeHost. The TryGetSubtree path used by x:Uid does not trigger the callback above, so this implementation does not promise automatic localized-property packages. Ordinary file candidates, cross-component resources, nested dictionaries, multiple threads/plugins, and JIT/AOT hosts still require separate verification. The production app now has the same PRI route integrated; JIT/AOT compile, startup, and runtime remain to be verified.

## 7. Test sequence

First pass programmatic → loose + event → loose + Binding, then run compiled as a separate experiment. Check actual package files, page creation, Click, x:Bind, close, and reopen; then test theme, nested controls, both published hosts, and multiple plugins. Apart from the user-tested items stated above, verify remaining resource and Binding combinations using [Testing](PluginSDK2-Testing.md).
