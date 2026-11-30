# SDK 2.0 Architecture and Development Model

## 1. What a plugin is

A Snap Hutao plugin is an x64 native DLL loaded into the host process. It is not a separate WinUI Application or a C# class library loaded through reflection. C++ and C# Native AOT (Ahead-of-Time compilation to machine code) can both produce this DLL. The host recognizes only a public WinRT ABI (Application Binary Interface: calling conventions and interface layout), not the plugin's C++ implementation types or C# CLR types. The plugin and host share native Windows WinUI objects, the UI thread, and process permissions, but independent Native AOT modules do not share managed runtime state.

```mermaid
flowchart TD
    IDL["HutaoPlugin.idl: core lifecycle contract"] --> MIDL["MIDL compiler"]
    MIDL --> WM["Contracts.winmd"]
    AUTH["C# business interfaces: contracts/Services"] --> AW["CsWinRT Authoring → Services.winmd"]
    WM --> CPP["C++/WinRT projection"]
    AW --> CPP
    AW --> CS
    WM --> CS["CsWinRT C# projection"]
    CS --> SDK["C# SDK facade"]
    CPP --> CP["C++ plugin Link"]
    SDK --> AP["C# plugin Native AOT Publish"]
    CP --> DLL["Native x64 DLL"]
    AP --> DLL
    DLL --> PACK["PluginPack: DLL + resources + manifest"]
    PACK --> ZIP[".hutao"]
    ZIP --> HOST["Snap Hutao / PrototypeHost"]
    HOST --> ABI["HutaoPluginCreate → IHutaoPlugin"]
    CS --> HOST
```

Arrows above show build artifacts or usage relationships. They do not mean that the host runs MIDL, NuGet, or other build tools at runtime.

New business APIs follow a **C# First** approach: CsWinRT Authoring generates Services.winmd from C# interfaces, and projections are generated together with the core Contracts.winmd. Plugins access real host services through GetService. The first service locates the game path. See [Authoring architecture, development, and joint verification](PluginSDK2-Authoring.md). The core IDL is not being migrated for now.

## 2. SDK distribution and Visual Studio project templates

C# plugin code needs the compiler to recognize types such as `HutaoPlugin`, `PluginContext`, and `IPluginContext`. We distribute the C# projection and development helpers as NuGet packages, which plugin authors reference with PackageReference; they do not need to compile or reference the Snap Hutao application. Native AOT compiles the plugin's managed code into its own native DLL. Installing and running a `.hutao` package does not require a NuGet client, SDK nupkg, host source, or an extra managed SDK DLL. NuGet is a distribution and dependency-resolution mechanism, not a plugin runtime or hot-reload system.

| Component | Contents | Users |
|---|---|---|
| Snap.Hutao.Plugin.Projection.nupkg | CsWinRT-generated interface projections and PluginAbi marshaling helpers | C# SDK; host source gets equivalent code from the same projection project |
| Snap.Hutao.Plugin.SDK.nupkg | C# SDK and projection dependency, `tools/VisualStudio/` templates, native contracts and headers in `tools/native/` | Referenced by C# projects; both C# and C++ authors can get Visual Studio templates from it |
| native/include + native/metadata | HutaoPlugin.hpp, C ABI header, WinMD, IDL | C++ plugin authors; C++ does not depend on the two C# packages above |
| PluginPack.exe | ZIP creation, file hashes, manifest, and PE validation | Developers using either language |
| PrototypeHost.exe | Runs, displays, and debugs real plugin DLLs | Developers using either language; optional |
| .hutao | Native DLL, plugin resources, and manifest | End users |

The SDK facade does not change the WinRT ABI. For example, C# `Context.Settings.Register("Counter", 0, "Counter")` calls the public `IPluginSettings.RegisterInt32`, which is actually implemented by the host; the NuGet package does not store host settings itself. `PluginExport.Create<T>` wraps an author's ordinary C# class as a WinRT object implementing IHutaoPlugin. C++ authors can implement IHutaoPlugin directly without the C# facade.

There are three development approaches: in-repository examples use ProjectReference; external repositories should use a local or public NuGet feed; developers can also manually reference both projection/SDK managed DLLs and manage all matching dependencies and AOT analyzers, but this is not recommended. Keeping two packable projects is useful, but publishing them to NuGet.org is not a prerequisite for a working ABI or plugin installation. The existing Build-Sdk.ps1 creates only a local distribution; it has not been publicly released or verified outside the repository. The old v1 package with the same name, NuGet 1.0.0, is a build-only package that mainly auto-packaged through MSBuild targets and must not be mixed with v2.

### Create a plugin project in Visual Studio

After generating a distribution with `Build-Sdk.ps1`, open `Snap.Hutao.Plugin.SDK.<version>.nupkg` under `nuget/`. Its `tools/VisualStudio/` directory contains three project-template ZIPs:

| Template ZIP | Project created |
|---|---|
| `Snap.Hutao.Plugin.CSharp.zip` | C# Native AOT, references the matching SDK NuGet version, uses compiled XAML and a same-name component PRI |
| `Snap.Hutao.Plugin.Cpp.zip` | Traditional C++/WinRT, uses generated headers through `#include` |
| `Snap.Hutao.Plugin.CppModules.zip` | C++/WinRT 3.0 named modules, uses generated modules through `import` |

Copy the ZIP you need unchanged to Visual Studio's user project-template directory, restart Visual Studio, and search for **Snap Hutao Plugin** under Create a new project. This does not require a VSIX (Visual Studio extension). Both C++ templates use the same WinMD interface contract; the generated project selects the projection mode through `CppWinRTBuildModule`. For full build, import, and packaging steps, see [Create your first plugin with the SDK](PluginSDK2-GettingStarted.md).

## 3. Runtime call chain

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host
    participant D as Native plugin DLL
    participant A as Host IPluginContext
    U->>H: Install/enable .hutao, confirm SHA256
    H->>H: Verify / ExtractApproved
    H->>D: LoadLibraryExW + GetExport
    H->>D: HutaoPluginCreate(1, result)
    D-->>H: IInspectable (one owned reference)
    H->>D: QueryInterface(IHutaoPlugin)
    H->>D: OnLoad(context)
    D->>A: Register setting / Log
    H->>D: OnInstall (first time)
    H->>D: OnEnable
    D->>A: RegisterView / RegisterNavigationItem / RegisterCommand
    H->>H: Validate contributions and commit Active
    U->>H: Click plugin navigation item
    H->>D: IPluginViewFactory.CreateView
    D-->>H: IPluginView.Element
    H->>H: PluginHostPage.ContentControl hosts view
    U->>H: Disable or uninstall
    H->>D: OnClosing / OnDisable (OnUninstall when uninstalling)
    H->>H: Revoke contributions; DLL stays resident in process
```

- IInspectable is the base interface for WinRT objects. QueryInterface uses an IID (interface GUID) to obtain an interface; it is not runtime reflection. HRESULT is the result code across the ABI; language projections turn failures into exceptions. C# CCW (COM Callable Wrapper) and RCW (Runtime Callable Wrapper) expose managed implementations to COM and project native objects to managed code, respectively. References use ABI AddRef/Release rules; never pass a CLR object address or C++ implementation pointer directly across the boundary.
- The host creates IPluginContext, Settings, Contributions, and other services. Plugins call real host services through interfaces. The host uses its own navigation, notification, and settings systems; it does not expose its internal IServiceProvider to third parties.
- UI STA means Single-Threaded Apartment. Control operations and lifecycle callbacks run on the host UI thread. Background work returns to the UI through a captured IPluginDispatcher. SynchronizationContext.Current is not shared between two .NET runtimes, even on the same OS thread.
- Disabling a plugin does not unload its DLL. A Native AOT DLL cannot be safely FreeLibrary'd. The same residency policy applies to C++ to prevent live COM vtables, callbacks, XAML types, and object references from pointing into unmapped code. Restart the host to replace a rebuilt DLL.

## 4. Source responsibilities and dependency direction

Paths are relative to `src/`:

| Path | Responsibility |
|---|---|
| Snap.Hutao.Plugin.SDK/contracts | Core HutaoPlugin.idl and HutaoPluginAbi.h |
| Snap.Hutao.Plugin.SDK/contracts/Services | C# First business contracts; generates Services.winmd |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection | GenerateHutaoContracts → CsWinRTGenerateProjection; PluginAbi |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK | C# facade and adapters; does not reference the host |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK.Native | C++ entry-point helper headers |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging | Standalone package validation library; does not load DLLs |
| Snap.Hutao.Plugin.SDK/tools/PluginPack | Command-line tool using Packaging |
| Snap.Hutao.Plugin.SDK/tests/PrototypeHost | Standard WinUI App.xaml, MainWindow, MainPage; links core host source |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin | Production host: NativePluginLoader, PluginResidency, PluginSession, PluginHostContext, PluginPriResources, SettingStore, PluginService, PluginPackageStore |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/UI/Xaml/View/Page | PluginPage, PluginSettingPage, PluginHostPage; management, settings editing, and view hosting |

PrototypeHost reuses the source for the loader, residency, session, context, and settings store, but does not run the production PluginService's install/update transactions or the main application's navigation logic. It is a standalone debugging and ABI regression tool, not a production-host substitute. Templates are under `templates/CSharpPlugin` and `templates/CppPlugin`; `samples/CSharpAot`, `samples/CppCore`, and `samples/CppCompiled` are standalone regression examples, not required third-party plugin dependencies.

## 5. How should I develop?

For day-to-day work, use VS Build / Publish (the C# NativeAot profile), then run `Pack-Samples.ps1` (repository samples) or `Pack-Plugin.ps1` (external templates) to create a `.hutao` package. MIDL generation runs automatically as part of the project. `Build-Sdk.ps1` is only for SDK distributors; `Test-Packaging.ps1` is a maintainer regression script, not required for plugin authors.

The SDK source root is organized by responsibility: `contracts` (IDL/ABI), `libraries` (reusable libraries), `samples` (standalone runnable examples), `templates` (starting points for external projects), `tools` (command-line tools), `tests` (test host), and `build` (build scripts). CppCore and CppCompiled are separate DLLs; loading XBF is no longer selected by ID.

Existing game extension libraries are passed through the approved package's `gameLibraries` declaration to the host's existing Island launch service, not through process-control operations exposed by the plugin ABI. See [Migration](PluginSDK2-Migration.md) for a full comparison with old code and [XAML](PluginSDK2-Xaml.md) for XAML resource boundaries and complete examples.

| Goal | Action |
|---|---|
| Write a C# plugin | Use the C# Native AOT project template, configure an SDK NuGet source, and publish an x64 native DLL |
| Write a C++ plugin | Use the header or module template, point it to the SDK WinMD and native headers, and build an x64 DLL |
| Create UI | Create controls in code, or embed compiled XAML XBF in a same-name component PRI. C# authors can start from the template page |
| Test a plugin | Prepare staging → PluginPack pack → PrototypeHost Inspect and load → select a view/command |
| Change plugin code | Close the test host, rebuild, repackage, and restart; Disable and re-enable tests lifecycle only |
| Release to users | Distribute `.hutao`; users inspect its source and hash in the production plugin manager and approve it before enabling |
| Extend host APIs | Design and review ABI/IID, capability, threading, ownership, versioning, and tests first; do not reference internal business types directly |

C++ compiled Page uses a component DLL plus an embedded PRI. PrototypeHost initialization, click, and asynchronous ABI have successful user-test reports. The production app has integrated the same PluginPriResources; enabling/startup/update no longer reject compiled packages. The new production app build and runtime have not yet been verified. The app retains automatic XAML compiler discovery for control-library providers; App explicitly implements IXamlMetadataProvider and queries the plugin provider after the generated provider. C# templates and samples use compiled XAML, loaded through a same-name component PRI and metadata provider. Existing V2 loose packages continue using the existing ABI. For commands see [Getting Started](PluginSDK2-GettingStarted.md); for interfaces see [API](PluginSDK2-API.md); for package rules see [Packages](PluginSDK2-Packages.md); for historical technical issues see [Engineering Notes](PluginSDK2-EngineeringNotes.md); and for verification evidence see [Testing](PluginSDK2-Testing.md).
