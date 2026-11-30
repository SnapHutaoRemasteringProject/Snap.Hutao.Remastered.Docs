# SDK 2.0 API Reference

This reference follows HutaoPlugin.idl, C# PluginContext.cs / PluginSettings.cs / HutaoPlugin.cs, and the production host's PluginHostContext.cs. SDK product version 2.0 is distinct from ABI major 1 / minor 0. The ABI is the binary interface between a DLL and the host; refactoring a C# or C++ project must not change existing IIDs or vtable method order.

Read [Architecture and Development Model](PluginSDK2-Architecture.md) for ABI, NuGet, host, and plugin relationships. [Engineering Notes](PluginSDK2-EngineeringNotes.md) explains historical issues with threading, marshaling, XAML, and builds.

For a code comparison of old and new APIs, see [Migration](PluginSDK2-Migration.md). [XAML Development Guide](PluginSDK2-Xaml.md) has complete UI examples and explains XBF/PRI. Game extension libraries are contributions declared in [Packages](PluginSDK2-Packages.md); they do not add a general process-control ABI.

New business services are defined by C# Authoring; see [C# First Business APIs](PluginSDK2-Authoring.md). C# `Context.GamePath` returns `IHutaoGamePathService?`; C++ uses `GetService(guid_of<IHutaoGamePathService>())`. `LocateAsync()` requires the game-path capability and active UI STA, calls the real application service, and returns an empty string when the path cannot be located.

## 1. Lifecycle and threading

| Callback | When it runs | What to do |
|---|---|---|
| OnLoad(context) | Every new instance, after the export succeeds | Save context, register default settings, read settings, log, register temporary contributions; notifications are buffered until enable |
| OnInstall() | After the first successful OnLoad when this package hash has no completed-install marker | Initialize private data and perform idempotent migrations; do not register contributions |
| OnEnable() | After OnLoad and optional OnInstall succeed | Register views, navigation, and commands; the host validates viewId and exposes them after commit |
| OnDisable() | Disable, normal shutdown, or partial enable failure | Revoke tokens, unsubscribe events, cancel work, release objects; do not create views or dialogs |
| OnUninstall() | Uninstall the current active instance, after OnDisable | Perform business cleanup; host defaults to retaining user data; uninstalling a disabled plugin does not run its DLL again |

Lifecycle callbacks are not Windows DLLMain. The host invokes all callbacks on its main UI STA (Single-Threaded Apartment). A success marker is recorded after OnInstall succeeds; a process crash cannot guarantee exactly-once third-party file/network side effects, so install operations must be idempotent. Do not throw C++/CLR exceptions across the native boundary. C++/WinRT and CsWinRT convert failures to HRESULT; the host records the error and cleans up.

View lifecycle: RegisterView only registers a factory. On navigation, the host calls CreateView(viewId), reads Element, and puts it in its ContentControl. On leaving, the host calls OnClosing before removing the element from the visual tree. A plugin session can have at most one view hosted at a time. Do not access a XamlRoot that does not exist yet from OnLoad, or put one UIElement under multiple parents.

## 2. C# facade

`HutaoPlugin` is the abstract class plugin authors inherit. `Context` becomes available after OnLoad starts; it is not passed across the ABI. `PluginExport.Create<T>(uint, nint*)` initializes plugin-side ComWrappers, creates T, and exports IHutaoPlugin; T must have a public parameterless constructor. A DLL must export HutaoPluginCreate. On success, `result` is an IInspectable with one owned reference, which the host releases.

### PluginContext

| Member | Return / parameter | Constraints and purpose |
|---|---|---|
| PluginId, PluginName, PluginVersion | string | Manifest metadata |
| PackageDirectory | string | Validated extracted workspace; treat as read-only; not persistent storage |
| DataDirectory | string | Plugin-private persistent data directory |
| ApiMinor | uint | Current host ABI minor = 0 |
| Settings | PluginSettings | Requires the settings capability |
| HasThreadAccess | bool | Available in UI callbacks; on workers use a previously captured dispatcher |
| Log(kind,message) | void | Logs on UI STA; does not require notification permission |
| Notify(kind,message) | void | Requires notifications; buffered during activation and displayed by host when active |
| LoadXaml(relativePath) | UIElement | Requires xaml + loose; file must be a .xaml declared in the manifest |
| ParseXaml(markup) | UIElement | Requires xaml + loose; parsed by host XamlReader.Load; maximum 1 MiB |
| ShowMessageAsync(title,message,primaryText="OK",secondaryText="Cancel") | `Task<DialogResult>` | Requires dialogs and active state; host supplies XamlRoot; returns the user's choice |
| RegisterView(id,factory) | IDisposable | Requires navigation; registers `Func<PluginView>`; viewId unique within plugin |
| RegisterNavigationItem(id,title,iconGlyph,viewId) | IDisposable | Requires navigation; references a registered viewId; iconGlyph is one Unicode scalar or empty |
| RegisterCommand(id,title,execute) | IDisposable | Requires commands; execute is `Func<Task>`; do not start unawaited long-running work |
| CaptureDispatcher() | PluginDispatcher | Call only on UI thread; returns a dispatcher that can be passed to a worker |
| InvokeAsync(Action) | Task | From UI, enters a dispatcher callback; workers must use a previously captured PluginDispatcher |
| `RunOnUiAsync(Func<Task>)` | Task | For plugin UI events; installs the plugin's synchronization context so later await resumes on UI; not a worker-to-UI switching API |
| Dispose() | void | SDK also cleans up registrations internally; plugin authors must not dispose the host context early |

NotificationKind: Information=0, Success=1, Warning=2, Error=3. DialogResult: None=0, Primary=1, Secondary=2. Canceling or closing a dialog does not mean Primary. Each plugin may have only one SDK dialog open at a time.

### Settings

Only int (Int32), bool (Boolean), and string (String) are supported. Register defaults in OnLoad:

```csharp
private PluginSetting<int> counter = null!;
private PluginSetting<string> message = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Number of clicks");
    message = context.Settings.Register("Message", "Default Message", "Saved message");
}
```

For `PluginSetting<T>`, Name is the setting name; Value synchronously reads the cache; SetValueAsync(T) waits for disk write, cache update, and notification; ResetAsync() restores the registered default; Subscribe(Action) observes persisted changes and returns IDisposable. Writes are allowed only while active. Do not write arbitrarily during OnInstall/OnLoad; use DataDirectory for private installation migration data. Names are case-insensitive within a plugin, and duplicate registration fails. Limits: 128 registered settings and 32 observers.

```csharp
IDisposable subscription = counter.Subscribe(() => countText.Text = counter.Value.ToString());
await counter.SetValueAsync(counter.Value + 1);
await counter.ResetAsync();
// When the page closes:
subscription.Dispose();
```

Persisted files are `Plugins/<id>/<name>.json`. Each contains a raw JSON primitive, not a JSON object serialized as a string. Old settings with the same name and type are loaded. A type mismatch uses the default and logs a message. Reset writes an empty file as a backward-compatible clear marker. Writes run in the host background; Value does not change until success. Do not edit settings files directly from a plugin, bypassing the cache, observers, and serialization.

### Background work and the UI thread

Two independent Native AOT DLLs—the plugin and host—have separate .NET runtimes. Windows DispatcherQueue is a native object and can be shared, but SynchronizationContext.Current belongs to each managed runtime. The SDK establishes the plugin-side context when entering C# from an ABI callback and restores it for each Post callback. Do not use ConfigureAwait(false) on paths that need to keep accessing host services.

```csharp
private async Task ExecuteAsync()
{
    PluginDispatcher dispatcher = Context.CaptureDispatcher();
    string dataDir = Context.DataDirectory; // Read ordinary strings on UI
    await Task.Run(async () =>
    {
        // Worker: ordinary data and I/O only; do not access Context, controls, or Settings.
        string text = await File.ReadAllTextAsync(Path.Combine(dataDir, "message.txt"));
        await dispatcher.InvokeAsync(() => Context.Log(NotificationKind.Information, text));
    });
    // This should still be UI STA (the SDK synchronization context resumes here).
    await Context.ShowMessageAsync("Plugin", "Completed");
}
```

Dispatcher.InvokeAsync(Action) guarantees that the callback runs on UI; it does not make arbitrary code after that call on a worker run on UI. Workers must use captured `dispatcher.HasThreadAccess`; do not access `Context.Dispatcher` from a worker to obtain a service. SDK services default to UI STA; a wrong thread returns RPC_E_WRONG_THREAD 0x8001010E. Do not bypass checks by removing thread validation, blocking UI, using synchronous Wait/Result, or obtaining internal pointers.

WinUI Click, Command, and similar events may not go through the SDK ABI adapter. Wrap async event handlers in Context.RunOnUiAsync and catch exceptions there. When a page closes, unsubscribe handlers, revoke observers, and cancel your own work. The SDK cannot forcibly cancel arbitrary third-party Tasks; make work respond to shutdown and check whether the page has closed when it completes.

## 3. Three supported UI modes and one experiment

| ui.mode | Supported UI | Notes |
|---|---|---|
| none | Do not register navigation or views | Commands and settings are allowed |
| programmatic | Create built-in controls such as Button / StackPanel | No xaml capability |
| loose | Programmatic controls, LoadXaml/ParseXaml | Requires xaml capability; loose XAML cannot use x:Class or compiled events |
| compiled | WinUI runtime component + component PRI with embedded XBF | C++ tested in PrototypeHost; integrated in production host but pending verification; C# compiled not implemented |

### Loose XAML (.xaml)

The standard extension does not mean the file is compiled: C# projects disable EnableDefaultPageItems and include these as None; C++ projects use None rather than Page. SDK 2.0 `LoadXaml` accepts only `.xaml`, not the old `.hxaml` format.

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Button x:Name="RunButton" Content="Run"/>
</StackPanel>
```

Put the file at `staging/views/Main.xaml` and call `Context.LoadXaml("views/Main.xaml")`. XamlReader.Load returns a native control, projected across the WinRT ABI as UIElement. C# Native AOT may trim projections for dynamic target types; annotate the method performing the cast with target types:

```csharp
[WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
[WinRT.DynamicWindowsRuntimeCast(typeof(Button))]
private PluginView CreateView()
{
    FrameworkElement root = (FrameworkElement)Context.LoadXaml("views/Main.xaml");
    Button button = (Button)root.FindName("RunButton");
    void Click(object sender, RoutedEventArgs e) => Context.Notify(NotificationKind.Success, "Run");
    button.Click += Click;
    return new(root, () => button.Click -= Click);
}
```

DynamicWindowsRuntimeCast is a CsWinRT attribute that preserves runtime-class cast metadata for trimming; it is not a replacement for ordinary C# casts. Do not suppress CsWinRT1034. x:Name/FindName use the same namescope. Loose XAML cannot depend on XAML-compiler-generated `Click="Handler"` or x:Bind.

### C# AOT Binding / MVVM

Binding reads C# properties through ICustomPropertyProvider; unlike x:Bind, it is not compiled code. A custom C# AOT ViewModel must be partial and marked `[WinRT.GeneratedBindableCustomProperty]`. Implement INotifyPropertyChanged for property notifications. ICommand implementations should also be partial so CsWinRT can generate the ABI wrappers. Do not rely on reflection to discover properties. `samples/CSharpAot/SampleViewModel.cs` and `BindingPage.xaml` contain the complete example (Counter OneWay, Message TwoWay with UpdateSourceTrigger=PropertyChanged, Increment/Save commands, and cleanup). TwoWay editing changes only the draft; Save persists explicitly.

```csharp
[WinRT.GeneratedBindableCustomProperty]
public sealed partial class Model : System.ComponentModel.INotifyPropertyChanged
{
    public event System.ComponentModel.PropertyChangedEventHandler? PropertyChanged;
    private string message = "";
    public string Message
    {
        get => message;
        set
        {
            if (message == value) return;
            message = value;
            PropertyChanged?.Invoke(this, new(nameof(Message)));
        }
    }
}
```

When `root.DataContext = model`, native WinUI accesses Model through the plugin-side CCW (COM Callable Wrapper); the host does not need to know the Model CLR type. This implementation needs real validation across independent AOT runtimes; support for every Binding, converter, and template cannot yet be promised. Event-based UI is a separate baseline, not evidence that Binding works.

### Compiled-XAML experiment

A C++ runtime-component Page uses ordinary IDL, x:Class, x:Bind, compiler-generated Connect/GetBindingConnector, and InitializeComponent. XBF is embedded in the component PRI; XBF is not distributed separately. Both hosts share PluginPriResources: ResourceManagerRequested connects the ordinary MRT manager, while ResourceNotFound routes missing component resources to its PRI and returns EmbeddedData. PrototypeHost uses generated AddOtherProvider; the production host retains automatic provider generation and explicitly implements IXamlMetadataProvider to add plugin-provider lookup. There are successful user reports for C++ PRI pages, Click, and Exercise ABI. Production builds, both release configurations, and complete resource behavior remain to be verified. The C# compiled template uses the same PRI routing and WinRT activation interface; see [XAML Guide](PluginSDK2-Xaml.md).

## 4. C++/WinRT ABI reference

The 14 interfaces and IIDs in MIDL are defined by HutaoPlugin.idl. Public parameters use WinRT String/Guid/Boolean/Int32/UInt32/IInspectable, UIElement, or WinRT async types. Never pass std::string, C++ pointers, .NET Task, GCHandle, or managed object addresses across the ABI.

| Interface | Methods/properties | Purpose |
|---|---|---|
| IHutaoPlugin | OnLoad/OnInstall/OnEnable/OnDisable/OnUninstall | Entry instance lifecycle |
| IPluginContext | PluginId/Name/Version, PackageDirectory/DataDirectory, AbiMajor/ApiMinor, Settings/Notifications/Dispatcher/Dialogs/Contributions/Ui, Log, GetService(Guid) | Host-provided restricted context |
| IPluginSettings | RegisterInt32/Boolean/String, GetInt32/Boolean/String, SetInt32/Boolean/StringAsync, ResetAsync, Subscribe | Settings; Set/Reset return IAsyncAction |
| IPluginNotifications | Show(kind,message) | Notifications |
| IPluginDialogs | ShowMessageAsync(title,message,primary,secondary) | `IAsyncOperation<DialogResult>` |
| IPluginDispatcher | HasThreadAccess, InvokeAsync(IPluginAction) | The only worker-to-UI ABI entry |
| IPluginAction | Invoke() | Synchronous scheduled callback |
| IPluginContributions | RegisterCommand, RegisterNavigationItem, RegisterView | Return IPluginRegistration |
| IPluginRegistration | Revoke() | Idempotent revocation on UI STA |
| IPluginViewFactory | CreateView(viewId) | Returns IPluginView |
| IPluginView | Element, OnClosing | Real UIElement and close cleanup |
| IPluginCommand | ExecuteAsync(commandId) | Returns IAsyncAction |
| IPluginSettingObserver | OnChanged(name) | Observer for persisted settings |
| IPluginUi | LoadXaml(relativePath), ParseXaml(markup) | Loose XAML |

GetService recognizes only the permitted service IIDs above; an unknown Guid returns null. Obtaining a service does not bypass capability and phase checks. Do not query the application's IServiceProvider, Window, ViewModel, IMessenger, database, or game-injection interfaces. WinRT QI (QueryInterface) is not a security boundary; the host revalidates permission at call time.

```cpp
auto settings = context.Settings();
settings.RegisterInt32(L"Counter", 0, L"Clicks");
// active:
co_await settings.SetInt32Async(L"Counter", settings.GetInt32(L"Counter") + 1);
auto dispatcher = context.Dispatcher();
winrt::apartment_context ui;
co_await winrt::resume_background();
// action implements IPluginAction and is an agile WinRT object
co_await dispatcher.InvokeAsync(action);
co_await ui;
auto result = co_await context.Dialogs().ShowMessageAsync(L"Plugin", L"Done", L"OK", L"Cancel");
```

See `samples/CppCore/TestPlugin.cpp` for the complete coroutine, IPluginAction, registration-token, and get_strong example. Keep the object's lifetime across coroutine suspension. Worker code must not use Context. Callbacks and Dispatcher must implement IAgileObject (an object usable across COM apartments) or use a verified marshaling scheme. Never block the UI while waiting for co_await.

## 5. Errors and constraints

- The 14 core fixed IIDs come from IDL. New business interfaces come from C# Authoring, use explicit stable IIDs, and must not reorder existing interfaces.
- HRESULT errors: invalid entry arguments, ABI mismatch, permission, thread, and resource errors are converted to language exceptions by generated projections. Use hresult_error / check_hresult in C++, exceptions and Task in C#. Preserve the original message at plugin boundaries and in event handlers.
- Contributions: each plugin may register 16 views, 16 navigation items, and 64 commands. Local IDs are at most 64 ASCII characters, start with a letter/digit, may contain ._-, and are case-insensitive. Titles are 1–128 characters; a navigation glyph is one Unicode scalar or empty.
- Module residency: within one process, a given ID may refer only to one version, path, and hash. Disabling revokes contributions; it does not unload the DLL. A failed module is quarantined until the next process start. Native code is not claimed to be sandboxed.
- Sources of truth: HutaoPlugin.idl, HutaoPlugin.hpp, and the SDK C# facade. This document does not add unimplemented host services.
