# Snap Hutao Plugin SDK 2.0: Getting Started

This guide targets SDK 2.0 source and the local preview distribution: x64 Windows, .NET 11, Windows App SDK 2.6.6-experimental, CsWinRT 2.3.1, C++/WinRT 3.0.260818.1, and Windows SDK 10.0.28000.0. Use the actual versions in the repository's Directory.Packages.props. Do not upgrade WinAppSDK independently or switch architectures to work around ABI issues. `2.0.0-preview.1` is a local build example, not a public package release.

To call real Hutao business services, rather than only building your own UI, read [C# First Authoring and business-service calls](PluginSDK2-Authoring.md). The new IHutaoGamePathService is available in both the C# SDK and C++ WinMD.

## 0. Shortest path: show a navigation item from your first plugin

You need only the SDK distribution, not the whole application. The steps below assume it is extracted to `C:\HutaoSdk`; if it is not available, generate one from the repository as described in section 2.

### Create a plugin from Visual Studio's Create a new project

1. Open `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` as a ZIP and extract the required template ZIP under `tools/VisualStudio/`. `Snap.Hutao.Plugin.CSharp.zip` is C# Native AOT; `Snap.Hutao.Plugin.Cpp.zip` is traditional C++/WinRT header mode; `Snap.Hutao.Plugin.CppModules.zip` is C++/WinRT 3.0 named-module mode. Copy the ZIP unchanged to Visual Studio's user project templates directory. The default is `Documents/Visual Studio <version>/Templates/ProjectTemplates`.
2. Restart Visual Studio and search for **Snap Hutao Plugin** in Create a new project. The project name is used for the DLL filename and the default manifest ID. IDs accept only ASCII letters, digits, dots, underscores, and hyphens. Before release, replace the sample ID and author in `manifest.template.json`.
3. The C# template references the SDK version matching its template. Add package sources for both SDK and Projection packages. Publish with the included `NativeAot` profile. For C++ templates, set `HutaoNativeSdkRoot` to `tools/native` extracted from the same NuGet package, or to `native` in the full distribution. The directory must contain `include` and `metadata`. Both C++ templates require the C++ desktop development workload and the Windows SDK specified by the project. The named-module template uses VS 2026 18.7, v145 toolset, and C++/WinRT 3.0 to generate and import `winrt.*` modules. Header mode uses the matching WinRT projections through `#include`.
4. In the project directory, run `Pack-Plugin.ps1` and pass `-SdkDirectory` pointing to the full SDK distribution containing `PluginPack/PluginPack.exe`.

Visual Studio scans the user-template directory; no VSIX (Visual Studio extension) is required. NuGet project dependencies are restored after creating a project, so the template ZIP must be copied manually.

### Copy a source template

**C#:** Copy `templates/CSharpPlugin` to `C:\MyPlugin`. In Visual Studio, open Tools → NuGet Package Manager → Package Manager Settings → Package Sources and add `C:\HutaoSdk\nuget` (keep sources needed by Windows App SDK). Open MyPlugin.csproj, right-click the project → Publish → NativeAot → Publish. This outputs `publish/MyPlugin.dll` and `publish/MyPlugin.pri`. Then run in the project directory:

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

**C++:** Copy `templates/CppPlugin` to `C:\MyNativePlugin`. In MyNativePlugin.vcxproj, set HutaoNativeSdkRoot to `C:\HutaoSdk\native`, choose Release | x64, and build the project. Then run:

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

These packaging scripts consume existing build outputs; they do not call dotnet publish or MSBuild. The expected packages are `artifacts/MyPlugin.hutao` and `artifacts/MyNativePlugin.hutao`. In PrototypeHost, enter a package path → Inspect and load → trust → click the view button. The production application creates a real navigation item after installation. The script preserves an optional `resources/` directory. A C# Page is compiled at build time and its same-name PRI is deployed with the DLL. Restart the host after changing a native DLL. C# must use Native AOT Publish; ordinary Build is only a compile check. For old plugins, see [Migration](PluginSDK2-Migration.md); for UI, see [XAML Guide](PluginSDK2-Xaml.md).

Example source is under `samples/`, shared contracts under `contracts/`, and SDK projects under `libraries/`.

## 1. Understand the build and runtime boundary

The host is the already-running WinUI 3 `Snap Hutao Remastered.exe`. A plugin is a native Windows DLL. The host maps it with LoadLibraryExW and calls the Cdecl `HutaoPluginCreate` export to obtain the IHutaoPlugin WinRT interface. C# plugins require Native AOT (ahead-of-time compilation to machine code); an ordinary `dotnet build` managed DLL is not an installable plugin entry point. C++ uses the MSVC linker to produce a native DLL. Neither language needs the host assembly as a compile reference.

The SDK is not the host: it supplies contracts and helper implementations; PrototypeHost is a lightweight standalone test application; PluginPack packages and validates; the production host handles trust, persistent package storage, enable/disable, update, UI, and settings.

```text
C# plugin source → SDK NuGet + CsWinRT projection → XAML compile + Native AOT publish → native DLL + component PRI
C++ plugin source → Contracts.winmd + C++/WinRT → Link → native DLL
native DLL + manifest + resources → PluginPack → .hutao
.hutao → host validates/extracts/loads → IHutaoPlugin → real WinRT UI and host services
```

NuGet distributes compile-time SDK/projection dependencies to C# developers. It is not the runtime loader; end users do not install NuGet packages. In-repository ProjectReference can replace NuGet. External projects should use a local feed or a future public feed. C++ uses the same WinMD, not the C# SDK NuGet. For dependency direction, ABI call flow, and project responsibilities, see [Architecture](PluginSDK2-Architecture.md). For build/runtime troubleshooting, see [Engineering Notes](PluginSDK2-EngineeringNotes.md).

## 2. Toolchain and obtaining the SDK

On Windows, install Visual Studio 2026, Desktop development with C++, C++ WinUI development components, Windows SDK 10.0.28000.0, .NET 11 SDK, and PowerShell 7. C# Native AOT publishing also needs C++ linker tools. Open Developer PowerShell for VS to ensure MSVC tools are available.

### Build an SDK distribution from the application repository

Run this from Developer PowerShell at the repository root. If output for the same version already exists, choose another preview version to avoid mixing builds.

```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

The script runs `dotnet pack` for Projection and SDK separately, passing the same `-Version` to both. Projection builds the C# projections needed to consume WinRT contracts. The SDK package references that Projection version, provides MSBuild rules for compiled C# plugins in `build/Snap.Hutao.Plugin.SDK.targets`, includes three VS templates in `tools/VisualStudio/`, and carries the WinMD and headers needed by C++ in `tools/native/`. It then publishes `PluginPack.exe` and copies documentation and source templates.

From `src/Snap.Hutao.Plugin.SDK`, the output looks like:

```text
artifacts/sdk/2.0.0-preview.1/
  nuget/
    Snap.Hutao.Plugin.SDK.2.0.0-preview.1.nupkg
    Snap.Hutao.Plugin.Projection.2.0.0-preview.1.nupkg
  native/include/HutaoPlugin.hpp
  native/include/HutaoPluginAbi.h
  native/metadata/Snap.Hutao.Plugin.Contracts.winmd
  native/metadata/Snap.Hutao.Plugin.Services.winmd
  native/metadata/HutaoPlugin.idl
  Snap.Hutao.Plugin.Native.2.0.0-preview.1.zip
  PluginPack/PluginPack.exe
  PrototypeHost/                     # created with -IncludePrototypeHost
  templates/                         # project templates for external repositories
  docs/                              # documentation shipped with the package
```

`Build-Sdk.ps1` writes only to a local distribution directory. Plugin authors restore the two development dependencies from `nuget/`, compile, and use PluginPack to create the `.hutao` package installed by users. C++ consumes WinMD (Windows metadata); C++/WinRT generates headers or modules from it.

### Add the distribution directory as a package source

If a distribution already exists, use it; there is no need to clone the repository. In Visual Studio, open Tools → NuGet Package Manager → Package Manager Settings → Package Sources and add `C:\HutaoSdk\nuget`, for example with the name HutaoPluginSDK. The command-line equivalent is:

```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
```

Keep nuget.org and sources needed to obtain the preview Windows App SDK package. Projects using Central Package Management should declare versions in their own Directory.Packages.props and configure packageSourceMapping for actual feeds; do not use floating versions in reproducible builds.

## 3. Create a C# plugin from scratch

Start from the VS template or copy `templates/CSharpPlugin`. In `PluginPage.xaml`, change the button text but keep `x:Class` and `x:Name`. The WinUI compiler connects the Page to the partial class in `PluginPage.xaml.cs` through the former and exposes the button to C# through the latter. Then find these lines in `Plugin.cs`:

```csharp
Context.RegisterView("main", CreateView);
Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
```

The first registers the page factory as `main`; the second tells the host which page factory to call when the user clicks the navigation item. `new PluginPage()` in the factory calls InitializeComponent and loads the compiled page. Use PluginView's cleanup callback to unsubscribe events when the page closes. See [C# compiled-page tutorial](PluginSDK2-Xaml.md#c-compiled-pages) for full code and build flow.

Run in Developer PowerShell, or select the project's `NativeAot` publish profile in VS:

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

If you created the project from a VS template, replace `MyPlugin.csproj` with its actual filename. Confirm that `publish/` contains both the same-name `.dll` and `.pri`. Native AOT publishes the DLL as machine code; PRI (Package Resource Index) stores the XBF produced by XAML compilation. Check for `HutaoPluginCreate` and `DllGetActivationFactory` with `dumpbin /exports .\publish\MyPlugin.dll`. In PrototypeHost, load `artifacts/MyPlugin.hutao`, select the page, and click its button; you should see the plugin notification.

## 4. Create a C++/WinRT plugin from scratch

Use `templates/CppPlugin` from the distribution or create an x64 C++ DLL project in VS; a WinUI Application is not needed for programmatic UI. Refer to `samples/CppCore/TestPlugin.Native.Core.vcxproj` for toolchain settings. The copied source template defaults to headers; select the module variant directly from the VS project template to use named modules. If the template is moved, set MSBuild property HutaoNativeSdkRoot to the SDK distribution's `native` directory.

Key configuration includes the CppWinRT NuGet package, Windows App SDK NuGet package, Windows SDK, windowsapp.lib, a Reference/HintPath to the contract WinMD, and the SDK include path. C++/WinRT generates `winrt/Snap.Hutao.Plugin.Contracts.h` from WinMD. Traditional header mode does not need XamlGeneratedWorkaround.h; that is only for the experimental repository project combining compile-time XAML and C++20 modules.

The two VS C++ templates share source file `MyNativePlugin.vcxproj`. They are packaged with independent projects: `CppWinRTBuildModule` is `false` in header mode and `true` in module mode.

| Option | MSBuild behavior | `MyPlugin.cpp` entry |
|---|---|---|
| Headers | C++/WinRT generates headers | `#include <winrt/Microsoft.UI.Xaml.Controls.h>` |
| Named modules | C++/WinRT generates and compiles module interfaces; enables STL modules and `WINRT_IMPORT_MODULE` macro | `import winrt.Microsoft.UI.Xaml.Controls;` |

Both projections use the same WinMD and plugin ABI (binary interface). The module template requires VS 2026 18.7 and v145. After copying from source, if you switch modes, clean the project's `obj` intermediates before rebuilding to avoid reusing generated files from the previous mode.

Minimal export:

```cpp
#include <windows.h>
#include <winrt/Windows.Foundation.h>
#include <winrt/Microsoft.UI.Xaml.h>
#include <winrt/Microsoft.UI.Xaml.Controls.h>
#include <winrt/Snap.Hutao.Plugin.Contracts.h>
#include "HutaoPlugin.hpp"

using namespace winrt;
using namespace Snap::Hutao::Plugin::Contracts;

struct MyPlugin : implements<MyPlugin, IHutaoPlugin>
{
    void OnLoad(IPluginContext const& context)
    {
        context.Log(NotificationKind::Information, L"Loaded");
    }

    void OnInstall() {}
    void OnEnable() {}
    void OnDisable() {}
    void OnUninstall() {}
};

extern "C" __declspec(dllexport) HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, ::IInspectable** result)
{
    return hutao::plugin::create<MyPlugin>(abiMajor, result);
}
```

For a complete programmatic Button and IPluginViewFactory example, see `templates/CppPlugin/MyPlugin.cpp`. For a lifecycle-only plugin, set manifest `ui.mode` to none and remove unused navigation and xaml capabilities.

In VS, set HutaoNativeSdkRoot in MyNativePlugin.vcxproj to `C:\HutaoSdk\native`, choose Release | x64, and right-click Build. Output is `bin/Release/MyNativePlugin.dll`. If necessary, run `dumpbin /exports` from Developer PowerShell to check the entry point.

C++ module developers can refer to `samples/CppCore/ModuleCommand.cpp` and WinRTModules.h. Do not edit generated `.g.h` / `.g.cpp` files; the generator overwrites them. Release DLLs must satisfy the target machine's VC runtime dependencies. Debug CRT DLLs are only for local debugging, not release packages.

## 5. Create the manifest and .hutao package

Use schemaVersion 2 from [Package Format Reference](PluginSDK2-Packages.md). The C# template already includes a manifest declaring `ui.mode: compiled` and a page metadata provider. Choose an ID unique to you; it must not conflict with another plugin. The ID is not the DLL filename; the entry path is determined by `runtime.entry`.

For daily work, use `Pack-Plugin.ps1` from section 0. The equivalent manual steps below are only for custom package layouts; do not repeat them if the script is sufficient:

```powershell
New-Item -ItemType Directory -Force .\stage\bin\x64 | Out-Null
Copy-Item .\publish\MyPlugin.dll, .\publish\MyPlugin.pri .\stage\bin\x64
& C:\HutaoSdk\PluginPack\PluginPack.exe pack .\manifest.template.json .\stage .\MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify .\MyPlugin.hutao
```

For C++, replace the entry file with `bin\Release\MyNativePlugin.dll` and keep staging's relative paths aligned with the manifest. Copy only the plugin's own dependencies and resources. Do not copy the host, the entire Windows App SDK DLL set, or ordinary managed Build output from Native AOT.

The packager writes the root manifest's files SHA256 list, validates ZIP paths, and checks the native PE DLL. Do not modify the package after packing; any byte change requires repackaging and renewed trust. The template's Pack-Plugin.ps1 wraps these operations, so you do not need to write a packaging script. V2 does not auto-package after an ordinary C# Build because those outputs are not Native AOT Publish outputs.

## 6. Debugging, fast iteration, and installation

PrototypeHost is a regular WinUI 3 app. Launch it from the SDK distribution or select it as the startup project in the repository. It does not depend on Snap Hutao's database, login, game services, or window structure; it links the production host's session, loader, ABI context, and settings-store source. It accepts test packages and explicitly trusted development DLLs; the production app accepts only `.hutao` / `.hutaodisabled` packages. Test a packed `.hutao` when possible to avoid missing resources and dependencies.

```powershell
& C:\HutaoSdk\PrototypeHost\PrototypeHost.exe (Resolve-Path .\MyPlugin.hutao).Path
```

The command line supplies only a path; it does not skip confirmation. Click Inspect and load, confirm ID/version/hash, select a view from the dropdown, and test it. For your plugin, choose any registered command from the Plugin command dropdown and click Run command; Exercise ABI on the repository TestPlugin is only one regression command. The production plugin manager can also run registered commands. Attach the VS debugger to the process; choose Native for C++, and Native for C# Native AOT with the matching publish PDB. The ordinary C# managed debugger cannot debug an AOT DLL as a regular IL module. Keep PDBs separately; they usually do not go in user packages.

To update a DLL: close the entire PrototypeHost process → rebuild/publish → clean and rebuild staging → pack again → start a new process. Disable and re-enable only tests the lifecycle of the same mapped module; it is not a reload. You can edit loose XAML content, repackage, and restart to verify it. VS XAML Hot Reload applies only to supported debug projects and compiled resources; arbitrary third-party Native AOT DLL hot replacement is not promised.

In the production app: open plugin management → install `.hutao` → inspect the trust dialog → enable → click the new navigation item. The settings page reads plugin-registered settings; command buttons execute registered commands. Installing `.hutaodisabled` only stores the package and does not run its code. Compiled-XAML packages can be installed and enabled (component DLL + same-name PRI). C# compiled templates and samples are connected to this path, but publishing, installing, and opening the page still need testing on Windows.

## 7. Next steps

- UI, settings, threading, and callbacks: [API Reference](PluginSDK2-API.md).
- Versions, packages, security, and updates: [Package Format Reference](PluginSDK2-Packages.md).
- Maintainer test procedures: [Verification and Migration](PluginSDK2-Testing.md).
