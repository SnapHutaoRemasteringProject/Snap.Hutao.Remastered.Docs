---
title: "疑難排解"
description: "本頁依建置、載入、執行緒和資源問題提供診斷方式。從第一個具體錯誤開始檢查，修正後重新執行對應案例。"
dir:
  order: 19
---

# 疑難排解

本頁依建置、載入、執行緒和資源問題提供診斷方式。從第一個具體錯誤開始檢查，修正後重新執行對應案例。

## 概觀

### MSB3073 / MIDL

查看 Exec 首個錯誤；檢查 Windows SDK、cl.exe、已還原 WinMD 和 `project.assets.json`。

### NU1507

依實際套件來源設定 packageSourceMapping。

### CsWinRT1028 / 1034

跨 ABI 實作型別使用 partial；動態 WinRT 轉換使用 DynamicWindowsRuntimeCast。

### C3779

包含或匯入定義成員的 WinRT 投影（如 Controls.Primitives 的 ButtonBase）。

### 0x8001010E / RPC_E_WRONG_THREAD

在 UI 執行緒取得 `CaptureDispatcher()`（C++ 為 `context.Dispatcher()`），將發送器保存至背景工作。背景處理一般資料，透過 `InvokeAsync` 在 UI 執行回呼。C# WinUI 非同步事件使用 `RunOnUiAsync` 建立外掛程式執行階段的同步內容；由 UI 執行緒進入。主機與 Native AOT 外掛程式各有 Managed 執行階段和同步內容。

### DLL load / export

使用 C# Native AOT Publish 或 C++ x64 Build；檢查 native PE、HutaoPluginCreate 匯出和相依 DLL。

### XAML / PRI

核對 DLL 與 PRI 基名、metadataProvider 全名、元件 URI 及 XBF EmbeddedData。

### Binding

C# AOT 的 `{Binding}` 使用產生的 `ICustomPropertyProvider` 存取 ViewModel 屬性。將 ViewModel 宣告為 partial，新增 `[WinRT.GeneratedBindableCustomProperty]` 並實作 `INotifyPropertyChanged`。`x:Bind` 在編譯時產生存取程式碼。使用 `PackageDirectory` 組成資源絕對路徑；編譯型元件使用正確的 URI。

## 範例


```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```


## 原始碼

- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)

## 另請參閱

- [API 參考](./PluginSDK2-API.md)
- [開發 XAML 頁面](./PluginSDK2-Xaml.md)
- [建置和測試外掛程式](./PluginSDK2-Testing.md)
