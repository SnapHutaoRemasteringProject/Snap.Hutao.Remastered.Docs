---
title: "外掛程式架構"
description: "SDK 2.0 使用 Windows Runtime (WinRT) 作為主機與外掛程式的應用程式二進位介面 (ABI)。C# Native AOT 與 C++/WinRT 外掛程式共用合約和套件格式。"
dir:
  order: 11
---

# 外掛程式架構

SDK 2.0 使用 Windows Runtime (WinRT) 作為主機與外掛程式的應用程式二進位介面 (ABI)。C# Native AOT 與 C++/WinRT 外掛程式共用合約和套件格式。

## 概觀

核心介面由 MIDL 將 `HutaoPlugin.idl` 編譯為 `Contracts.winmd`；業務介面由 CsWinRT Authoring 產生 `Services.winmd`。WinMD 為 Windows Runtime 中繼資料，描述介面、參數和型別。C# 使用 CsWinRT 投影，C++ 使用 C++/WinRT 標頭或模組。Native AOT 將 C# 提前編譯為原生 DLL。主機以 `LoadLibraryExW` 載入 DLL，呼叫 `HutaoPluginCreate` 取得 `IHutaoPlugin`。
```text
HutaoPlugin.idl → MIDL → Contracts.winmd
C# Authoring → Services.winmd
         ↓
CsWinRT / C++/WinRT → native DLL → PluginPack → .hutao
         ↓
Host → HutaoPluginCreate → IHutaoPlugin → IPluginContext
```

## 生命週期

| 成員 | 描述 |
| --- | --- |
| `OnLoad(context)` | 取得內容、註冊預設設定及初始貢獻。 |
| `OnInstall()` | 新套件雜湊首次安裝時執行；以等冪操作初始化私人資料。 |
| `OnEnable()` | 註冊檢視、導覽和命令；成功後公開貢獻。 |
| `OnDisable()` | 撤銷貢獻、取消事件訂閱、取消工作並釋放工作階段物件。 |
| `OnUninstall()` | 解除安裝使用中執行個體時，在 OnDisable 後清理業務資料；預設保留使用者資料。 |

生命週期由主機 UI STA（單執行緒 Apartment）呼叫。`OnLoad` 成功後可執行 `OnInstall`，接著呼叫 `OnEnable`。停用時主機撤銷貢獻；DLL 對應保留至處理程序結束。解除安裝已停用套件時移除套件檔案。檢視處理站依導覽要求建立 UI，離開時主機呼叫 `OnClosing` 再移除控制項樹狀結構。

## 備註

在 UI 執行緒取得 `CaptureDispatcher()`（C++ 為 `context.Dispatcher()`），將發送器保存至背景工作。背景處理一般資料，透過 `InvokeAsync` 在 UI 執行回呼。C# WinUI 非同步事件使用 `RunOnUiAsync` 建立外掛程式執行階段的同步內容；由 UI 執行緒進入。主機與 Native AOT 外掛程式各有 Managed 執行階段和同步內容。

外掛程式以主機處理程序權限執行原生程式碼。功能宣告用於 SDK 服務授權檢查；檔案雜湊用於完整性驗證。安裝來自可信任發行者的套件。以 `PackageDirectory` 讀取資源，以 `DataDirectory` 保存私人持續性檔案。

## 原始碼

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs)

## 另請參閱

- [API 參考](./PluginSDK2-API.md)
- [外掛程式套件格式](./PluginSDK2-Packages.md)
- [定義主機服務](./PluginSDK2-Authoring.md)
