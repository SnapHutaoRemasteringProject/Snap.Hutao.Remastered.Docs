---
title: "從 SDK 1.x 移轉"
description: "SDK 2.0 將 SDK 1.x 的 Managed 組件載入模型移轉至原生 DLL 和 WinRT 合約。使用新範本移轉業務程式碼、資源及外掛程式資料。"
dir:
  order: 16
---

# 從 SDK 1.x 移轉

SDK 2.0 將 SDK 1.x 的 Managed 組件載入模型移轉至原生 DLL 和 WinRT 合約。使用新範本移轉業務程式碼、資源及外掛程式資料。

## 步驟

建立 SDK 2.0 範本專案，保留外掛程式 ID、設定索引鍵名稱及型別。複製業務邏輯與資源，依下列對應替換主機呼叫。C# 專案以 Native AOT Publish 產生 `NativeLib=Shared` 原生 DLL；C++ 專案由連結器產生 DLL。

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


## 範例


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

以新套件取代舊套件前，解除安裝舊外掛程式並保留 `Plugins/<id>`。安裝相同 ID 的新套件，確認設定值、頁面、命令和通知，再測試停用、重新啟用及重啟。原先依賴主機內部實作的功能透過公用合約重新設計；新增業務介面參閱主機服務指南。

## 原始碼

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## 另請參閱

- [建立第一個外掛程式](./PluginSDK2-GettingStarted.md)
- [新增外掛程式功能](./PluginSDK2-Cookbook.md)
- [外掛程式套件格式](./PluginSDK2-Packages.md)
