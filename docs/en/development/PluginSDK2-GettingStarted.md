---
title: "Create your first plugin"
description: "Create a plugin from a Visual Studio project template, publish an x64 native DLL, package it as a `.hutao` file, and open its page in Snap Hutao Remastered."
dir:
  order: 10
---

# Create your first plugin

Create a plugin from a Visual Studio project template, publish an x64 native DLL, package it as a `.hutao` file, and open its page in Snap Hutao Remastered.

## Prerequisites

Install Visual Studio 2026, the Desktop development with C++ workload, the .NET 11 SDK, the Windows SDK, and PowerShell 7. The C++ named-module template uses VS 18.7, the v145 toolset, and C++/WinRT 3.0. Use the dependency versions in the SDK distribution templates.

## Steps

From the source repository root, build a local SDK distribution. `2.0.0-preview.1` is an example local package version. Substitute your distribution version. Copy the output at `src/Snap.Hutao.Plugin.SDK/artifacts/sdk/2.0.0-preview.1` to `C:\HutaoSdk`.
```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

1. Open `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` as a ZIP archive and extract the template ZIP files from `tools/VisualStudio/`.
2. Copy `Snap.Hutao.Plugin.CSharp.zip`, `Snap.Hutao.Plugin.Cpp.zip`, or `Snap.Hutao.Plugin.CppModules.zip` to the Visual Studio user project templates location.
3. Restart Visual Studio, search for **Snap Hutao Plugin** in Create a new project, and choose C# Native AOT, C++/WinRT Headers, or C++/WinRT Modules.
4. Set a stable `id`, name, author, and version in `manifest.template.json`.

### C#

Add the local NuGet source for `Snap.Hutao.Plugin.SDK` and `Snap.Hutao.Plugin.Projection`. The template's NativeAot publish profile produces a native shared library. Run these commands from the template project directory.
```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

### C++

Set `HutaoNativeSdkRoot` to `C:\HutaoSdk\native` (containing `include` and `metadata`). Build Release | x64 in Visual Studio, then run the package script. Header and module templates use the same WinMD contracts.
```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

Find the `.hutao` in `artifacts/`, install it from the plugin management page, and confirm trust. Enable the plugin, select My Plugin in the main menu, and click its button to display a notification. After changing the DLL, rebuild or publish, package it, and restart the host before loading the new package.

## Examples


```csharp
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;
using Microsoft.UI.Xaml;
using Snap.Hutao.Plugin.Contracts;
using Snap.Hutao.Plugin.SDK;

namespace Example.MyPlugin;

public static unsafe class Exports
{
    [UnmanagedCallersOnly(EntryPoint = "HutaoPluginCreate", CallConvs = [typeof(CallConvCdecl)])]
    public static int Create(uint abiMajor, nint* result) => PluginExport.Create<MyPlugin>(abiMajor, result);
}

public sealed class MyPlugin : HutaoPlugin
{
    public override void OnLoad(PluginContext context) => context.Log(NotificationKind.Information, "Loaded");

    public override void OnEnable()
    {
        Context.RegisterView("main", CreateView);
        Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
    }

    private PluginView CreateView()
    {
        PluginPage page = new();
        void Click(object sender, RoutedEventArgs args) => Context.Notify(NotificationKind.Success, "Hello from plugin");
        page.ActionButton.Click += Click;
        return new(page, () => page.ActionButton.Click -= Click);
    }
}
```


## Source

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## See also

- [Plugin architecture](./PluginSDK2-Architecture.md)
- [Add plugin features](./PluginSDK2-Cookbook.md)
- [Plugin package format](./PluginSDK2-Packages.md)
- [Build and test plugins](./PluginSDK2-Testing.md)
