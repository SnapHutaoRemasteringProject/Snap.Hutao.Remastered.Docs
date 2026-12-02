---
title: "从 SDK 1.x 迁移"
description: "SDK 2.0 将 SDK 1.x 的托管程序集加载模型迁移到原生 DLL 和 WinRT 契约。使用新模板迁移业务代码、资源及插件数据。"
dir:
  order: 16
---

# 从 SDK 1.x 迁移

SDK 2.0 将 SDK 1.x 的托管程序集加载模型迁移到原生 DLL 和 WinRT 契约。使用新模板迁移业务代码、资源及插件数据。

## 步骤

创建 SDK 2.0 模板项目，保留原插件 ID 和设置键名及类型。将原项目的业务逻辑与资源复制到新项目，并使用以下映射替换宿主相关调用。C# 项目通过 Native AOT Publish 生成 `NativeLib=Shared` 的原生 DLL；C++ 项目通过链接器生成 DLL。

| SDK 1.x | SDK 2.0 |
| --- | --- |
| `PluginMain / AssemblyLoadContext` | `HutaoPluginCreate + IHutaoPlugin` |
| `ProjectReference / IServiceProvider` | `SDK projection / IPluginContext.GetService` |
| `GenerateHutaoPlugin` | `Build / NativeAot Publish + Pack-Plugin.ps1` |
| `PluginSetting<T> / IPluginService` | `Context.Settings.Register + PluginSetting<T>` |
| `MainView / NavigationViewItem / Harmony` | `RegisterView + RegisterNavigationItem` |
| `PluginScopedPage / .hxaml` | `PluginView / .xaml / LoadXaml` |
| `IMessenger / InfoBarMessage` | `Context.Notify` |
| `ITaskContext` | `CaptureDispatcher / InvokeAsync / RunOnUiAsync` |
| `inject/` | `manifest.gameLibraries + game-libraries` |
| `C# dynamic scripts` | `Native AOT / C++ plugin` |
| `ALC unload` | `Disable + restart` |


## 示例


```csharp
private PluginSetting<int> counter = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Counter setting");
}

public override void OnEnable()
{
    Context.RegisterCommand("increment", "Increment", async () =>
    {
        await counter.SetValueAsync(counter.Value + 1);
        Context.Notify(NotificationKind.Success, "Counter updated");
    });
}
```

使用新包替换旧包前，卸载旧插件并保留 `Plugins/<id>`。安装同 ID 的新包，确认设置值、页面、命令与通知，再禁用、重新启用并重启测试。原先依赖宿主内部实现的功能通过公开契约重新设计；新增业务接口的流程见宿主服务指南。

## 源代码

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## 另请参阅

- [创建第一个插件](./PluginSDK2-GettingStarted.md)
- [添加插件功能](./PluginSDK2-Cookbook.md)
- [插件包格式](./PluginSDK2-Packages.md)
