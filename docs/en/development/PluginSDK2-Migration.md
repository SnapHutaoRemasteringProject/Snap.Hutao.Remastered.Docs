# Migrate from Plugin SDK 1.0 to 2.0

If you have an old `.hutao` plugin, **do not just change its manifest version, and do not put the old managed DLL into the new package.** Create a project from the new template, then migrate business logic and resources. The new SDK retains plugin lifecycle, settings, notifications, navigation, views, commands, and game-DLL declarations. What changes is the call boundary between host and plugin.

Old-version baseline: [2.0.2 TestPlugin](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/2.0.2/src/Snap.Hutao.Plugin.SDK/TestPlugin). The v1 code below comes from that example or an explicitly marked reduced example; it does not assume the old code used compiled XAML.

## 1. What needs rewriting?

| v1 behavior | v2 migration | Current status |
|---|---|---|
| Ordinary C# DLL + AssemblyLoadContext | C# Native AOT shared DLL or C++/WinRT DLL | Native entry implemented; old managed DLL is incompatible |
| PluginMain attribute / HutaoPlugin | HutaoPluginCreate export + SDK HutaoPlugin | Implemented |
| Reference application csproj / IServiceProvider | SDK NuGet + fixed WinRT services | Public services implemented; arbitrary internal services are not exposed |
| OnLoad/Install/Enable/Disable/Uninstall | Same lifecycle callbacks | Implemented; callback ordering is stricter |
| Reflection to find MainView and insert NavigationViewItem | RegisterView + RegisterNavigationItem | Production navigation integrated; Windows regression test pending |
| PluginScopedPage + .hxaml + XamlReader.Load | PluginView + LoadXaml / ParseXaml | Equivalent behavior implemented |
| Binding, ViewModel, ICommand | Plugin-owned ViewModel + AOT-generated property metadata | Complete test example; AOT regression pending |
| int/bool/string settings | Context.Settings.Register + `PluginSetting<T>` | Storage compatible for same ID, name, and type |
| IMessenger / InfoBarMessage | Context.Notify | Implemented |
| ITaskContext | CaptureDispatcher + InvokeAsync / RunOnUiAsync | Implemented; repeated await regression pending |
| inject/ directory | Explicit manifest gameLibraries and game-libraries capability | Existing Island launch path restored; actual game compatibility unverified |
| Harmony, private fields, arbitrary host APIs | Use public APIs; design a contract separately if a business capability is missing | No general replacement; incompatible |
| User scripts (dynamic C# compilation) | Rewrite required functionality as a native plugin | Old script runtime is not restored |
| ALC unload or DLL replacement | Logical disable; restart process before replacing | Hot-unload is not supported |
| GenerateHutaoPlugin | VS Build/Native AOT Publish + Pack-Plugin.ps1: staging→pack→verify | Script supplied; local verification pending |
| Compiled .xaml / x:Bind | C++ or C# compiled XAML + PRI with embedded XBF | C++ tested in PrototypeHost. C# and production-host paths await Windows verification. |

“Implemented” means there is a code path, not that every Windows/AOT combination has passed.

## 2. Migrate project files

The v1 example contains these project items:

```xml
<GenerateHutaoPlugin>true</GenerateHutaoPlugin>
<PackageReference Include="Snap.Hutao.Plugin.SDK" Version="1.0.0" />
<EmbeddedResource Include="TestPluginPage.hxaml">
  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
</EmbeddedResource>
<ProjectReference Include="..\..\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj" />
```

Remove GenerateHutaoPlugin, the old SDK reference, and the application ProjectReference. Copy the new `templates/CSharpPlugin`, then change the project name, plugin ID, and manifest. Key settings in the new project (see template for full configuration):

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

**C# plugins must use Native AOT Publish.** Even if the host is not AOT and even if the C# project sets PublishAot=true, an ordinary `dotnet build` IL DLL cannot be installed. An ordinary Publish with PublishAot=false is unsupported too. The host uses the Windows native DLL loader and the HutaoPluginCreate export; it no longer uses AssemblyLoadContext to load CLR assemblies. The SDK does not compile managed DLLs into native code at runtime.

C++ plugins do not need Native AOT; the compiler and linker already produce native code. Use the CppPlugin template and the same Contracts.winmd.

## 3. Migrate lifecycle and settings

v1 TestPlugin.OnLoad:

```csharp
pluginService = context.ServiceProvider.GetRequiredService<IPluginService>();
Counter = new PluginSetting<int>(pluginService, nameof(Counter), 0);
Counter.Register(Manifest.Id, "Counter setting for Test Plugin");
messenger.Send(InfoBarMessage.Success("Hello Test Plugin"));
```

v2 (instance fields on the plugin, not static host types):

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

Wait for persistence when updating values:

```csharp
await counter.SetValueAsync(counter.Value + 1);
await message.SetValueAsync("New message");
await counter.ResetAsync();
```

Register defaults in OnLoad; read and write settings while active. For private file migrations in OnInstall, use Context.DataDirectory and make the operation idempotent. Keep the manifest ID, setting names, and types so old JSON settings can be loaded; do not unconditionally reset all values during installation.

## 4. Navigation: no main-window discovery or Harmony

The v1 example called SetupPage in OnEnable, used reflection to find MainView, traversed the VisualTree, then ran:

```csharp
navigationView!.MenuItems.Add(testPluginItem);
```

Clicking directly replaced Frame.Content; Harmony patched window reconstruction to add the item again.

In v2, register a view and navigation item in OnEnable (for a complete compilable entry point and project file, see [Getting Started](PluginSDK2-GettingStarted.md)):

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

The manifest must include navigation and notifications capabilities; use `ui.mode: programmatic` (or use loose and add xaml if calling LoadXaml). The first ID, counter, is the view-factory ID; counter-nav is the menu-item ID; the final parameter counter refers to the view. Multiple navigation items may reference different views; IDs are unique within their plugin. A glyph is a font-icon character, not an image path.

After a successful enable in the production application, PluginService.Navigation reads contributions from active sessions, and ServiceRecipientNavigationViewBehavior.RefreshPluginNavigation creates real NavigationViewItems in the application's MenuItems. Clicking one hosts the UIElement returned by CreateView through PluginHostPage. The plugin does not need—and cannot obtain—the MainView instance. On disable, contributions are revoked and the item is removed; when the window is rebuilt, items are regenerated from the service. Registration is currently allowed only in OnLoad / OnEnable; plugins cannot modify the host menu directly at arbitrary times. New navigation behavior still needs testing in the actual host.

C++ equivalent (inside a class implementing IHutaoPlugin and IPluginViewFactory):

```cpp
void OnEnable()
{
    auto contributions = context.Contributions();
    viewRegistration = contributions.RegisterView(L"counter", get_strong().as<IPluginViewFactory>());
    navigationRegistration = contributions.RegisterNavigationItem(
        L"counter-nav", L"Counter", L"\uE74C", L"counter");
}
```

See the complete [C++ template](../src/Snap.Hutao.Plugin.SDK/templates/CppPlugin/MyPlugin.cpp), including CreateView, IPluginView, OnClosing, and Revoke. The C# facade saves registration tokens automatically; C++ must save and revoke them itself.

## 5. UI, XAML, and ViewModel

Core of v1 `TestPluginPage.hxaml.cs`:

```csharp
public TestPluginPage(HutaoPlugin plugin) : base(plugin)
{
    LoadXamlManually("TestPluginPage.hxaml");
}
```

The old PluginScopedPage.LoadXamlManually first read EmbeddedResource using Assembly.GetManifestResourceStream, falling back to a file next to Assembly.Location; it then called XamlReader.Load(string) and assigned the result to Page.Content. This was not InitializeComponent generated by the XAML compiler and did not use the plugin's own XBF/PRI.

In v2, use the standard `.xaml` extension, include the file as None rather than Page, put it under staging/views/, and call:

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

CounterViewModel is your own type; it does not inherit an application ViewModel base class. Minimal bindable implementation (for `TextBlock Text="{Binding Counter}"`):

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

Copy `samples/CSharpAot/SampleViewModel.cs` and BindingPage.xaml to learn OneWay, TwoWay, ICommand, INotifyPropertyChanged, and GeneratedBindableCustomProperty. Full code and resource layout are in the [XAML Guide](PluginSDK2-Xaml.md). Do not treat old XAML host-internal controls, markup extensions, or reflection-based binding as public APIs.

## 6. Commands, notifications, and threading

Replace v1 IMessenger/InfoBarMessage with Context.Notify; do not obtain the host IMessenger. Register a command that can be run from plugin management and PrototypeHost:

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

Add commands, settings, and notifications to manifest capabilities. Async commands run through the SDK adapter. For an ordinary UI Click callback, explicitly call `Context.RunOnUiAsync(Func<Task>)` instead of using the host's ITaskContext. Capture the dispatcher on UI before starting background work; on the worker, process ordinary data only and use dispatcher.InvokeAsync to return to UI. See API and Engineering Notes E14.

## 7. Existing game-DLL extensions

In v1, [GameIslandInterop](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/2.0.2/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Game/Island/GameIslandInterop.cs) enumerated DLLs in the inject/ directory of enabled plugins. This host extension point has been restored in v2, but the host no longer executes any arbitrary file simply because it appears there: the package must explicitly declare gameLibraries and the game-libraries capability. Users can see the specific request in the trust dialog. Package validation, active-session state, and integrity checking are handled by the host; plugins do not call Windows process-control APIs themselves.

For an existing game extension, use the declaration format in [Package Format](PluginSDK2-Packages.md), retain third-party components that may legally be distributed, and rebuild the v2 package. A valid v2 native plugin entry is still required; an old pure managed plugin cannot be reused directly. This only covers the existing Island new-game launch path; ordinary launch, an already running game, and Resume are outside its scope. PrototypeHost does not launch games or execute these contributions. Independently verify third-party component licensing, game rules, anti-cheat compatibility, account safety, and configuration-file locations. ReShade has not been verified.

## 8. Create a new package, install it, and verify

Follow [Getting Started](PluginSDK2-GettingStarted.md) to build or obtain an SDK distribution. After VS Build/Publish, run the template's Pack-Plugin.ps1 and inspect the `.hutao` output. In the production application, uninstall the old plugin (retain data under `Plugins/<id>`), then install the new package with the same ID and confirm its source and hash. Test, in order: enable, navigation item appears, view opens, command runs, settings read/write, disable, re-enable, restart, uninstall. If using a game extension, verify it only in an allowed and controlled test environment; successful package validation does not prove the game will run correctly.

Do not modify application installation files, restore Harmony/ALC, use unpublished internal objects, or bypass game security mechanisms. If a required business interface is missing, submit a minimal reproduction and the desired public service rather than relying on internal implementation details.
