---
title: "Plugin architecture"
description: "SDK 2.0 uses Windows Runtime (WinRT) as the application binary interface (ABI) between the host and plugins. C# Native AOT and C++/WinRT plugins share the contract and package format."
dir:
  order: 11
---

# Plugin architecture

SDK 2.0 uses Windows Runtime (WinRT) as the application binary interface (ABI) between the host and plugins. C# Native AOT and C++/WinRT plugins share the contract and package format.

## Overview

MIDL compiles `HutaoPlugin.idl` into `Contracts.winmd`; CsWinRT Authoring produces `Services.winmd` for business interfaces. WinMD is Windows Runtime metadata describing interfaces, parameters, and types. CsWinRT generates the C# projection and C++/WinRT generates headers or modules. Native AOT compiles C# code ahead of time into a native DLL. The host loads the DLL with `LoadLibraryExW` and calls `HutaoPluginCreate` to obtain `IHutaoPlugin`.
```text
HutaoPlugin.idl → MIDL → Contracts.winmd
C# Authoring → Services.winmd
         ↓
CsWinRT / C++/WinRT → native DLL → PluginPack → .hutao
         ↓
Host → HutaoPluginCreate → IHutaoPlugin → IPluginContext
```

## Lifecycle

| Member | Description |
| --- | --- |
| `OnLoad(context)` | Receives the context; registers defaults and initial contributions. |
| `OnInstall()` | Runs on the first installation of a package hash; initialize private data idempotently. |
| `OnEnable()` | Registers views, navigation, and commands; contributions become visible on success. |
| `OnDisable()` | Revokes contributions, detaches events, cancels work, and releases session objects. |
| `OnUninstall()` | Runs after OnDisable when uninstalling an active instance; user data is retained by default. |

The host invokes lifecycle methods on its UI single-threaded apartment (STA). After OnLoad succeeds, OnInstall may run, followed by OnEnable. Disabling revokes contributions; the DLL remains mapped until process exit. Uninstalling a disabled package removes the package file. The host invokes a view factory on navigation and calls OnClosing before detaching the control tree.

## Remarks

Capture `CaptureDispatcher()` (C++: `context.Dispatcher()`) on the UI thread before starting background work. Process ordinary data on the worker and execute UI callbacks with `InvokeAsync`. For C# WinUI asynchronous events, enter `RunOnUiAsync` on the UI thread to install the plugin runtime's synchronization context. The host and a Native AOT plugin have separate managed runtimes and synchronization contexts.

Plugins execute native code with host process privileges. Capability declarations authorize SDK service calls; file digests verify integrity. Install packages from publishers you trust. Read packaged resources from `PackageDirectory` and store persistent private files in `DataDirectory`.

## Source

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs)

## See also

- [API reference](./PluginSDK2-API.md)
- [Plugin package format](./PluginSDK2-Packages.md)
- [Define host services](./PluginSDK2-Authoring.md)
