---
title: "定義主機服務"
description: "主機透過公用 WinRT 介面提供業務服務。維護者在獨立的 C# Authoring 專案定義介面，主機實作介面並依 IID（介面識別碼）分派服務。"
dir:
  order: 17
---

# 定義主機服務

主機透過公用 WinRT 介面提供業務服務。維護者在獨立的 C# Authoring 專案定義介面，主機實作介面並依 IID（介面識別碼）分派服務。

## 步驟

在 `contracts/Services` 宣告 WinRT 支援的簽章並配置穩定 GUID。CsWinRT Authoring 產生 `Services.winmd`；Projection 同時使用它與 `Contracts.winmd`。主程式在 `PluginHostContext.GetService(Guid)` 依 IID 回傳實作物件，呼叫時檢查功能、工作階段和執行緒，並轉換既有服務結果。擴充既有介面配置時使用新介面及 IID。


```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64
```

## IHutaoGamePathService

`IHutaoGamePathService.LocateAsync()` 需要 `game-path` 功能和使用中 UI 工作階段。回傳定位路徑；空字串表示未找到。呼叫可能更新主機路徑設定。C# 使用強型別 `Context.GamePath`，C++ 依 IID 查詢及轉換。未知或目前無法使用的服務回傳 null。PrototypeHost 提供測試路徑，正式應用程式使用實際服務。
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


## 備註

在 UI 執行緒取得 `CaptureDispatcher()`（C++ 為 `context.Dispatcher()`），將發送器保存至背景工作。背景處理一般資料，透過 `InvokeAsync` 在 UI 執行回呼。C# WinUI 非同步事件使用 `RunOnUiAsync` 建立外掛程式執行階段的同步內容；由 UI 執行緒進入。主機與 Native AOT 外掛程式各有 Managed 執行階段和同步內容。

## 原始碼

- [`contracts/Services`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services)
- [`libraries/Snap.Hutao.Plugin.Projection`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection)

## 另請參閱

- [外掛程式架構](./PluginSDK2-Architecture.md)
- [API 參考](./PluginSDK2-API.md)
- [建置和測試外掛程式](./PluginSDK2-Testing.md)
