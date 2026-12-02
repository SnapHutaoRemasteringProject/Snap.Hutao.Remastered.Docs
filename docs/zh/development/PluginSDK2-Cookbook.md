---
title: "添加插件功能"
description: "扩展模板插件，添加计数器设置、导航项、命令和通知。每项功能都通过清单中的能力声明与 SDK 对应接口关联。"
dir:
  order: 12
---

# 添加插件功能

扩展模板插件，添加计数器设置、导航项、命令和通知。每项功能都通过清单中的能力声明与 SDK 对应接口关联。

## 概述

| 功能 | WinRT | C# |
| --- | --- | --- |
| `settings` | `IPluginSettings` | `Context.Settings` |
| `notifications` | `IPluginNotifications` | `Context.Notify` |
| `navigation` | `IPluginContributions.RegisterView / RegisterNavigationItem` | `Context.RegisterView / RegisterNavigationItem` |
| `commands` | `IPluginContributions.RegisterCommand` | `Context.RegisterCommand` |
| `dialogs` | `IPluginDialogs` | `Context.ShowMessageAsync` |
| `xaml` | `IPluginUi` | `Context.LoadXaml / ParseXaml` |
| `game-path` | `IHutaoGamePathService` | `Context.GamePath` |
| `game-libraries` | `manifest.gameLibraries` | `manifest.gameLibraries` |

## 步骤

在模板清单中保留其他字段，将 capabilities 设置为以下数组。`navigation` 对应页面与菜单，`commands` 对应管理页命令，`settings` 对应持久化设置。
```json
["navigation", "settings", "commands", "notifications", "dialogs"]
```

在 C# 模板 `Plugin.cs` 中保留 `Exports`、using 和命名空间，将 `MyPlugin` 类替换为以下实现。注册设置的名称在插件内唯一；`SetValueAsync` 完成时更新持久化值与缓存，并通知订阅者。
```csharp
public sealed class MyPlugin : HutaoPlugin
{
    private PluginSetting<int> counter = null!;

    public override void OnLoad(PluginContext context)
    {
        counter = context.Settings.Register("Counter", 0, "Number of clicks");
    }

    public override void OnEnable()
    {
        Context.RegisterView("counter", CreateView);
        Context.RegisterNavigationItem("counter-nav", "Counter", "\uE74C", "counter");
        Context.RegisterCommand("increment", "Increment", async () =>
        {
            await counter.SetValueAsync(counter.Value + 1);
            Context.Notify(NotificationKind.Success, "Counter updated");
        });
        Context.RegisterCommand("reset", "Reset", async () =>
        {
            if (await Context.ShowMessageAsync("Counter", "Reset to zero?") == DialogResult.Primary)
            {
                await counter.ResetAsync();
            }
        });
    }

    private PluginView CreateView()
    {
        PluginPage page = new();
        void Refresh() => page.ActionButton.Content = counter.Value.ToString();
        Refresh();
        IDisposable subscription = counter.Subscribe(Refresh);
        return new(page, subscription.Dispose);
    }
}
```

执行 Increment，页面上的计数器随设置变更刷新；关闭页面时 `PluginView` 释放订阅。Reset 命令等待对话框结果，用户选择 Primary 时恢复默认值。C++ 在 `OnLoad` 调用 `RegisterInt32`，在 `OnEnable` 注册 `IPluginCommand` 和 `IPluginViewFactory`，保存 `IPluginRegistration` 并在 `OnDisable` 撤销。

## 示例


```cpp
void OnLoad(IPluginContext const& value)
{
    context = value;
    context.Settings().RegisterInt32(L"Counter", 0, L"Number of clicks");
}

void OnEnable()
{
    auto contributions = context.Contributions();
    viewRegistration = contributions.RegisterView(L"counter", get_strong().as<IPluginViewFactory>());
    navigationRegistration = contributions.RegisterNavigationItem(L"counter-nav", L"Counter", L"\uE74C", L"counter");
}
```

设置支持 `Int32`、`Boolean`、`String`。注册发生在 OnLoad；写入与重置发生在活动会话。设置持久化于 `Plugins/<id>/<name>.json`，名称大小写不敏感，类型匹配时沿用已有值。每个插件最多 128 个设置、32 个观察者、16 个视图、16 个导航项、64 个命令。

`IHutaoGamePathService.LocateAsync()` 要求 `game-path` 能力和活动 UI 会话。返回已定位路径；空字符串表示未找到。调用可能更新宿主已定位的路径配置。C# 使用强类型 `Context.GamePath`，C++ 按 IID 查询并转换。未知或当前不可用的服务返回 null。PrototypeHost 提供测试路径，正式应用使用真实游戏路径服务。

## 源代码

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCore`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCore)

## 另请参阅

- [API 参考](./PluginSDK2-API.md)
- [插件包格式](./PluginSDK2-Packages.md)
- [开发 XAML 页面](./PluginSDK2-Xaml.md)
