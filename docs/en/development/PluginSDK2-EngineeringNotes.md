---
title: "Troubleshoot plugins"
description: "Diagnose build, loading, threading, and resource issues. Start with the first specific error and rerun the corresponding test after applying a fix."
dir:
  order: 19
---

# Troubleshoot plugins

Diagnose build, loading, threading, and resource issues. Start with the first specific error and rerun the corresponding test after applying a fix.

## Overview

### MSB3073 / MIDL

Inspect the first Exec error; check Windows SDK, cl.exe, restored WinMD files, and project.assets.json.

### NU1507

Configure packageSourceMapping for the actual package sources.

### CsWinRT1028 / 1034

Use partial on ABI-exposed implementation types and DynamicWindowsRuntimeCast for dynamic WinRT casts.

### C3779

Include or import the projection defining the member, such as ButtonBase in Controls.Primitives.

### 0x8001010E / RPC_E_WRONG_THREAD

Capture `CaptureDispatcher()` (C++: `context.Dispatcher()`) on the UI thread before starting background work. Process ordinary data on the worker and execute UI callbacks with `InvokeAsync`. For C# WinUI asynchronous events, enter `RunOnUiAsync` on the UI thread to install the plugin runtime's synchronization context. The host and a Native AOT plugin have separate managed runtimes and synchronization contexts.

### DLL load / export

Use C# Native AOT publish or C++ x64 build; inspect the native PE, HutaoPluginCreate export, and dependency DLLs.

### XAML / PRI

Check the DLL/PRI base name, metadataProvider name, component URI, and XBF EmbeddedData.

### Binding

In C# AOT, `{Binding}` uses generated ICustomPropertyProvider metadata to access ViewModel properties. Declare a partial ViewModel, add `[WinRT.GeneratedBindableCustomProperty]`, and implement INotifyPropertyChanged for updates. x:Bind generates access code at compile time. Use PackageDirectory to form absolute paths for packaged assets and the component URI for compiled resources.

## Examples


```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```


## Source

- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)

## See also

- [API reference](./PluginSDK2-API.md)
- [Develop XAML pages](./PluginSDK2-Xaml.md)
- [Build and test plugins](./PluginSDK2-Testing.md)
