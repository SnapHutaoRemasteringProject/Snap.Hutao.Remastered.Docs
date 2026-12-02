---
title: "API 参考"
description: "本节介绍 `Snap.Hutao.Plugin.Contracts` 的公共接口、C# SDK 封装及业务服务。接口签名以 IDL 和 SDK 源码为准。"
dir:
  order: 13
---

# API 参考

本节介绍 `Snap.Hutao.Plugin.Contracts` 的公共接口、C# SDK 封装及业务服务。接口签名以 IDL 和 SDK 源码为准。

## 概述

| 成员 | 描述 |
| --- | --- |
| [IPluginAction](#ipluginaction) | 在 UI 调度器上执行同步操作。 |
| [IPluginCommand](#iplugincommand) | 执行已注册命令。 |
| [IPluginView](#ipluginview) | 提供 UIElement 与视图关闭回调。 |
| [IPluginViewFactory](#ipluginviewfactory) | 按视图 ID 创建新视图。 |
| [IPluginRegistration](#ipluginregistration) | 撤销注册或订阅。 |
| [IPluginSettingObserver](#ipluginsettingobserver) | 接收已保存设置的变更。 |
| [IPluginSettings](#ipluginsettings) | 注册、读取、异步写入、重置及订阅设置。 |
| [IPluginNotifications](#ipluginnotifications) | 显示宿主通知。 |
| [IPluginDispatcher](#iplugindispatcher) | 查询线程访问权限并调度操作。 |
| [IPluginDialogs](#iplugindialogs) | 显示消息对话框并返回选择结果。 |
| [IPluginContributions](#iplugincontributions) | 注册命令、导航项和视图工厂。 |
| [IPluginUi](#ipluginui) | 加载或解析松散 XAML。 |
| [IPluginContext](#iplugincontext) | 提供插件元数据、目录与宿主服务。 |
| [IHutaoPlugin](#ihutaoplugin) | 定义插件实例的生命周期。 |

## IPluginAction

在 UI 调度器上执行同步操作。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d451`

```idl
interface IPluginAction
{
        void Invoke();
}
```

## IPluginCommand

执行已注册命令。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d452`

```idl
interface IPluginCommand
{
        Windows.Foundation.IAsyncAction ExecuteAsync(String commandId);
}
```

## IPluginView

提供 UIElement 与视图关闭回调。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d453`

```idl
interface IPluginView
{
        Microsoft.UI.Xaml.UIElement Element { get; };
        void OnClosing();
}
```

## IPluginViewFactory

按视图 ID 创建新视图。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d454`

```idl
interface IPluginViewFactory
{
        IPluginView CreateView(String viewId);
}
```

## IPluginRegistration

撤销注册或订阅。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d455`

```idl
interface IPluginRegistration
{
        void Revoke();
}
```

## IPluginSettingObserver

接收已保存设置的变更。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d456`

```idl
interface IPluginSettingObserver
{
        void OnChanged(String name);
}
```

## IPluginSettings

注册、读取、异步写入、重置及订阅设置。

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

显示宿主通知。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d458`

```idl
interface IPluginNotifications
{
        void Show(NotificationKind kind, String message);
}
```

## IPluginDispatcher

查询线程访问权限并调度操作。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d459`

```idl
interface IPluginDispatcher
{
        Boolean HasThreadAccess { get; };
        Windows.Foundation.IAsyncAction InvokeAsync(IPluginAction action);
}
```

## IPluginDialogs

显示消息对话框并返回选择结果。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45a`

```idl
interface IPluginDialogs
{
        Windows.Foundation.IAsyncOperation<DialogResult> ShowMessageAsync(String title, String message, String primaryText, String secondaryText);
}
```

## IPluginContributions

注册命令、导航项和视图工厂。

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

加载或解析松散 XAML。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45c`

```idl
interface IPluginUi
{
        Microsoft.UI.Xaml.UIElement LoadXaml(String relativePath);
        Microsoft.UI.Xaml.UIElement ParseXaml(String markup);
}
```

## IPluginContext

提供插件元数据、目录与宿主服务。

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

定义插件实例的生命周期。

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
`IHutaoGamePathService.LocateAsync()` 要求 `game-path` 能力和活动 UI 会话。返回已定位路径；空字符串表示未找到。调用可能更新宿主已定位的路径配置。C# 使用强类型 `Context.GamePath`，C++ 按 IID 查询并转换。未知或当前不可用的服务返回 null。PrototypeHost 提供测试路径，正式应用使用真实游戏路径服务。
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

| 成员 | WinRT |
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


## 说明

设置支持 `Int32`、`Boolean`、`String`。注册发生在 OnLoad；写入与重置发生在活动会话。设置持久化于 `Plugins/<id>/<name>.json`，名称大小写不敏感，类型匹配时沿用已有值。每个插件最多 128 个设置、32 个观察者、16 个视图、16 个导航项、64 个命令。

生命周期由宿主的 UI STA（单线程单元）调用。`OnLoad` 成功后可执行 `OnInstall`，随后调用 `OnEnable`。禁用时宿主撤销贡献；DLL 映射保留到进程退出。卸载已禁用包时直接移除包文件。视图工厂按导航请求创建 UI，离开视图时宿主调用 `OnClosing`，然后移除控件树。

在 UI 线程获取 `CaptureDispatcher()`（C++ 为 `context.Dispatcher()`），将调度器保存到后台任务。后台处理普通数据，通过 `InvokeAsync` 在 UI 上运行回调。C# WinUI 异步事件使用 `RunOnUiAsync` 建立插件运行时的同步上下文；该方法要求从 UI 线程进入。宿主和 Native AOT 插件各自拥有托管运行时，同步上下文也各自独立。

插件以宿主进程权限执行原生代码。能力声明用于 SDK 服务的授权检查；文件哈希用于完整性验证。安装来自可信发布者的包。使用 `PackageDirectory` 读取随包分发的资源，使用 `DataDirectory` 保存插件私有持久化文件。

## 源代码

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs)
- [`contracts/Services/IHutaoGamePathService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs)

## 另请参阅

- [插件架构](./PluginSDK2-Architecture.md)
- [添加插件功能](./PluginSDK2-Cookbook.md)
- [插件包格式](./PluginSDK2-Packages.md)
- [定义宿主服务](./PluginSDK2-Authoring.md)
