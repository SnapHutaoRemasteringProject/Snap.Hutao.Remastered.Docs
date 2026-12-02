---
title: "API reference"
description: "This reference describes the public interfaces in `Snap.Hutao.Plugin.Contracts`, their C# SDK wrappers, and host services. Interface declarations are defined in the IDL and SDK source."
dir:
  order: 13
---

# API reference

This reference describes the public interfaces in `Snap.Hutao.Plugin.Contracts`, their C# SDK wrappers, and host services. Interface declarations are defined in the IDL and SDK source.

## Overview

| Member | Description |
| --- | --- |
| [IPluginAction](#ipluginaction) | Executes a synchronous action on the UI dispatcher. |
| [IPluginCommand](#iplugincommand) | Executes a registered command. |
| [IPluginView](#ipluginview) | Provides a UIElement and view closing callback. |
| [IPluginViewFactory](#ipluginviewfactory) | Creates a view by ID. |
| [IPluginRegistration](#ipluginregistration) | Revokes a registration or subscription. |
| [IPluginSettingObserver](#ipluginsettingobserver) | Receives persisted setting changes. |
| [IPluginSettings](#ipluginsettings) | Registers, reads, writes, resets, and observes settings. |
| [IPluginNotifications](#ipluginnotifications) | Displays a host notification. |
| [IPluginDispatcher](#iplugindispatcher) | Queries thread access and dispatches actions. |
| [IPluginDialogs](#iplugindialogs) | Shows a message dialog and returns the choice. |
| [IPluginContributions](#iplugincontributions) | Registers commands, navigation items, and view factories. |
| [IPluginUi](#ipluginui) | Loads or parses loose XAML. |
| [IPluginContext](#iplugincontext) | Provides plugin metadata, directories, and host services. |
| [IHutaoPlugin](#ihutaoplugin) | Defines the plugin instance lifecycle. |

## IPluginAction

Executes a synchronous action on the UI dispatcher.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d451`

```idl
interface IPluginAction
{
        void Invoke();
}
```

## IPluginCommand

Executes a registered command.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d452`

```idl
interface IPluginCommand
{
        Windows.Foundation.IAsyncAction ExecuteAsync(String commandId);
}
```

## IPluginView

Provides a UIElement and view closing callback.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d453`

```idl
interface IPluginView
{
        Microsoft.UI.Xaml.UIElement Element { get; };
        void OnClosing();
}
```

## IPluginViewFactory

Creates a view by ID.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d454`

```idl
interface IPluginViewFactory
{
        IPluginView CreateView(String viewId);
}
```

## IPluginRegistration

Revokes a registration or subscription.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d455`

```idl
interface IPluginRegistration
{
        void Revoke();
}
```

## IPluginSettingObserver

Receives persisted setting changes.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d456`

```idl
interface IPluginSettingObserver
{
        void OnChanged(String name);
}
```

## IPluginSettings

Registers, reads, writes, resets, and observes settings.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d457`

```idl
interface IPluginSettings
{
        void RegisterInt32(String name, Int32 defaultValue, String description);
        void RegisterBoolean(String name, Boolean defaultValue, String description);
        void RegisterString(String name, String defaultValue, String description);
        Int32 GetInt32(String name);
        Boolean GetBoolean(String name);
        String GetString(String name);
        Windows.Foundation.IAsyncAction SetInt32Async(String name, Int32 newValue);
        Windows.Foundation.IAsyncAction SetBooleanAsync(String name, Boolean newValue);
        Windows.Foundation.IAsyncAction SetStringAsync(String name, String newValue);
        Windows.Foundation.IAsyncAction ResetAsync(String name);
        IPluginRegistration Subscribe(IPluginSettingObserver observer);
}
```

## IPluginNotifications

Displays a host notification.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d458`

```idl
interface IPluginNotifications
{
        void Show(NotificationKind kind, String message);
}
```

## IPluginDispatcher

Queries thread access and dispatches actions.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d459`

```idl
interface IPluginDispatcher
{
        Boolean HasThreadAccess { get; };
        Windows.Foundation.IAsyncAction InvokeAsync(IPluginAction action);
}
```

## IPluginDialogs

Shows a message dialog and returns the choice.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45a`

```idl
interface IPluginDialogs
{
        Windows.Foundation.IAsyncOperation<DialogResult> ShowMessageAsync(String title, String message, String primaryText, String secondaryText);
}
```

## IPluginContributions

Registers commands, navigation items, and view factories.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45b`

```idl
interface IPluginContributions
{
        IPluginRegistration RegisterCommand(String commandId, String title, IPluginCommand command);
        IPluginRegistration RegisterNavigationItem(String itemId, String title, String iconGlyph, String viewId);
        IPluginRegistration RegisterView(String viewId, IPluginViewFactory factory);
}
```

## IPluginUi

Loads or parses loose XAML.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45c`

```idl
interface IPluginUi
{
        Microsoft.UI.Xaml.UIElement LoadXaml(String relativePath);
        Microsoft.UI.Xaml.UIElement ParseXaml(String markup);
}
```

## IPluginContext

Provides plugin metadata, directories, and host services.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45d`

```idl
interface IPluginContext
{
        String PluginId { get; };
        String PluginName { get; };
        String PluginVersion { get; };
        String PackageDirectory { get; };
        String DataDirectory { get; };
        UInt32 AbiMajor { get; };
        UInt32 ApiMinor { get; };
        IPluginSettings Settings { get; };
        IPluginNotifications Notifications { get; };
        IPluginDispatcher Dispatcher { get; };
        IPluginDialogs Dialogs { get; };
        IPluginContributions Contributions { get; };
        IPluginUi Ui { get; };
        void Log(NotificationKind severity, String message);
        Object GetService(Guid serviceId);
}
```

## IHutaoPlugin

Defines the plugin instance lifecycle.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45e`

```idl
interface IHutaoPlugin
{
        void OnLoad(IPluginContext context);
        void OnInstall();
        void OnEnable();
        void OnDisable();
        void OnUninstall();
}
```

## NotificationKind / DialogResult

```idl
enum NotificationKind { Information = 0, Success = 1, Warning = 2, Error = 3 };
enum DialogResult { None = 0, Primary = 1, Secondary = 2 };
```

## IHutaoGamePathService
IHutaoGamePathService.LocateAsync requires game-path and an active UI session. It returns the located path; an empty string indicates that no path was located. A call can update the host path configuration. C# uses the typed Context.GamePath; C++ queries by IID and casts. Unknown or unavailable services return null. PrototypeHost supplies a fixture path; the application uses the real service.
```csharp
using System.Runtime.InteropServices;
using Windows.Foundation;

namespace Snap.Hutao.Plugin.Services
{
    // Public ABI. The host supplies a service instance; this is not an activatable class.
    [Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
    public interface IHutaoGamePathService
    {
        // Empty string means the host service cannot locate the game.
        // The operation may synchronize the host's detected game path.
        IAsyncOperation<string> LocateAsync();
    }
}
```

## PluginContext (C#)

| Member | WinRT |
| --- | --- |
| `PluginId / PluginName / PluginVersion / PackageDirectory / DataDirectory / ApiMinor` | `IPluginContext` |
| `Settings / PluginSetting<T>` | `IPluginSettings` |
| `Log(kind, message)` | `IPluginContext.Log` |
| `Notify(kind, message)` | `IPluginNotifications.Show` |
| `ShowMessageAsync(title, message, primaryText, secondaryText)` | `IPluginDialogs.ShowMessageAsync` |
| `RegisterView / RegisterNavigationItem / RegisterCommand` | `IPluginContributions` |
| `LoadXaml / ParseXaml` | `IPluginUi` |
| `CaptureDispatcher / InvokeAsync / RunOnUiAsync / HasThreadAccess` | `IPluginDispatcher` |
| `GamePath` | `IPluginContext.GetService` |


## Remarks

Settings support Int32, Boolean, and String. Register during OnLoad; write and reset during an active session. Values are stored in `Plugins/<id>/<name>.json`; names are case-insensitive and matching types reuse existing values. Per-plugin limits are 128 settings, 32 observers, 16 views, 16 navigation items, and 64 commands.

The host invokes lifecycle methods on its UI single-threaded apartment (STA). After OnLoad succeeds, OnInstall may run, followed by OnEnable. Disabling revokes contributions; the DLL remains mapped until process exit. Uninstalling a disabled package removes the package file. The host invokes a view factory on navigation and calls OnClosing before detaching the control tree.

Capture `CaptureDispatcher()` (C++: `context.Dispatcher()`) on the UI thread before starting background work. Process ordinary data on the worker and execute UI callbacks with `InvokeAsync`. For C# WinUI asynchronous events, enter `RunOnUiAsync` on the UI thread to install the plugin runtime's synchronization context. The host and a Native AOT plugin have separate managed runtimes and synchronization contexts.

Plugins execute native code with host process privileges. Capability declarations authorize SDK service calls; file digests verify integrity. Install packages from publishers you trust. Read packaged resources from `PackageDirectory` and store persistent private files in `DataDirectory`.

## Source

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs)
- [`contracts/Services/IHutaoGamePathService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs)

## See also

- [Plugin architecture](./PluginSDK2-Architecture.md)
- [Add plugin features](./PluginSDK2-Cookbook.md)
- [Plugin package format](./PluginSDK2-Packages.md)
- [Define host services](./PluginSDK2-Authoring.md)
