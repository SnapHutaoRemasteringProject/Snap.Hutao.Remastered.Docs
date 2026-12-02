---
title: "定义宿主服务"
description: "宿主通过公共 WinRT 接口提供业务服务。维护者在独立的 C# Authoring 项目定义接口，宿主实现接口并根据 IID（接口标识符）分发服务。"
dir:
  order: 17
---

# 定义宿主服务

宿主通过公共 WinRT 接口提供业务服务。维护者在独立的 C# Authoring 项目定义接口，宿主实现接口并根据 IID（接口标识符）分发服务。

## 步骤

在 `contracts/Services` 中声明 WinRT 支持的签名并分配稳定 GUID。CsWinRT Authoring 生成 `Services.winmd`；Projection 项目同时消费它和 `Contracts.winmd`。主程序在 `PluginHostContext.GetService(Guid)` 中按 IID 返回实现对象，在服务调用时检查能力、会话和线程，并将现有业务服务的结果转换为公共类型。扩展已有接口布局时使用新的接口及 IID。


```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64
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

```csharp
Context.RegisterCommand("locate", "Locate game", async () =>
{
    var service = Context.GamePath;
    if (service is null) return;
    string path = await service.LocateAsync();
    Context.Log(NotificationKind.Information, path);
});
```

```cpp
using namespace winrt::Snap::Hutao::Plugin::Services;
auto service = context.GetService(winrt::guid_of<IHutaoGamePathService>()).try_as<IHutaoGamePathService>();
if (service)
{
    auto path = co_await service.LocateAsync();
}
```


## 说明

在 UI 线程获取 `CaptureDispatcher()`（C++ 为 `context.Dispatcher()`），将调度器保存到后台任务。后台处理普通数据，通过 `InvokeAsync` 在 UI 上运行回调。C# WinUI 异步事件使用 `RunOnUiAsync` 建立插件运行时的同步上下文；该方法要求从 UI 线程进入。宿主和 Native AOT 插件各自拥有托管运行时，同步上下文也各自独立。

## 源代码

- [`contracts/Services`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services)
- [`libraries/Snap.Hutao.Plugin.Projection`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection)

## 另请参阅

- [插件架构](./PluginSDK2-Architecture.md)
- [API 参考](./PluginSDK2-API.md)
- [构建和测试插件](./PluginSDK2-Testing.md)
