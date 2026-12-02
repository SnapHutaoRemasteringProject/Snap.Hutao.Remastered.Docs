---
title: "外掛程式套件格式"
description: "`.hutao` 是 ZIP 格式的外掛程式套件。根目錄包含 `manifest.json`，資訊清單記錄識別碼、版本、執行階段、功能和檔案的 SHA-256 摘要。"
dir:
  order: 14
---

# 外掛程式套件格式

`.hutao` 是 ZIP 格式的外掛程式套件。根目錄包含 `manifest.json`，資訊清單記錄識別碼、版本、執行階段、功能和檔案的 SHA-256 摘要。

## 範例

編輯範本資訊清單 `manifest.template.json`。封裝工具讀取暫存目錄，為每個一般檔案產生 `files`（path、sha256），並寫入套件根目錄的 `manifest.json`。以下是 C# 編譯型 XAML 範本的完整範例。
```json
{
  "schemaVersion": 2,
  "id": "Example.MyPlugin",
  "name": "My Plugin",
  "version": {
    "major": 1,
    "minor": 0,
    "patch": 0
  },
  "author": [
    "Example Author"
  ],
  "description": "Compiled WinUI XAML SDK2 template",
  "api": {
    "major": 1,
    "minMinor": 0
  },
  "minHostVersion": "1.0.0",
  "runtime": {
    "kind": "winrt-native",
    "architecture": "x64",
    "entry": "bin/x64/MyPlugin.dll"
  },
  "ui": {
    "mode": "compiled",
    "metadataProvider": "Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider"
  },
  "capabilities": [
    "navigation",
    "notifications"
  ]
}
```

## 需求

| 成員 | Type / value | 描述 |
| --- | --- | --- |
| `schemaVersion` | `2` | 資訊清單格式版本。 |
| `id` | `1–128 ASCII; [A-Za-z0-9][A-Za-z0-9._-]*` | 穩定且唯一的識別碼，不區分大小寫。亦適用路徑及 Windows 裝置名稱規則。 |
| `name` | `1–128` | 顯示名稱。 |
| `version` | `major / minor / patch: Int32 ≥ 0` | 外掛程式發佈版本。 |
| `author` | `1–16 × 1–128` | 作者名稱陣列。 |
| `description` | `String ≤ 4096` | 外掛程式說明。 |
| `iconPath` | `relative path` | 選用圖示檔案。 |
| `api` | `major: 1, minMinor: 0` | 主機 ABI 版本。 |
| `minHostVersion` | `major.minor.patch` | 最低主機產品版本。 |
| `runtime` | `winrt-native / x64 / bin/x64/*.dll` | 執行階段種類、架構和進入點 DLL。 |
| `ui.mode` | `none / programmatic / loose / compiled` | 頁面建置模式。 |
| `ui.metadataProvider` | `runtimeclass name` | compiled 模式所需 WinRT 中繼資料提供者全名。 |
| `capabilities` | `String[]` | 要求的 SDK 功能集合。 |
| `gameLibraries` | `inject/*.dll (≤16)` | 宣告的遊戲附加程式庫，搭配 game-libraries 功能。 |
| `files` | `{ path, sha256 }[]` | 封裝工具產生的檔案清單，SHA-256 為 64 個小寫十六進位字元。 |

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

暫存目錄使用 `/` 分隔的相對路徑；進入點為 x64 原生 PE DLL。路徑上限 1024 字元，單段 255 字元。ZIP 上限 256 MiB、單項 256 MiB、解壓總量 512 MiB、4096 項；manifest 256 KiB、XAML 1 MiB、圖示 4 MiB。compiled 模式將同名 PRI 放在入口 DLL 旁。
```text
stage/
  bin/x64/MyPlugin.dll
  bin/x64/MyPlugin.pri
  assets/icon.png
```

```powershell
& C:\HutaoSdk\PluginPack\PluginPack.exe pack manifest.template.json stage MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify MyPlugin.hutao
```


## 備註

安裝啟用套件時，主機驗證資訊清單、雜湊與 ABI 並要求使用者信任。`.hutao` 表示啟用意圖，`.hutaodisabled` 表示停用意圖。更新使用相同 ID 和較高版本，先暫存新套件；重新啟動後套用更新，啟用成功後清理備份。復原將舊套件還原為停用狀態，再確認信任並啟用。解除安裝預設保留 `Plugins/<id>` 的設定及 `data/`。

外掛程式以主機處理程序權限執行原生程式碼。功能宣告用於 SDK 服務授權檢查；檔案雜湊用於完整性驗證。安裝來自可信任發行者的套件。以 `PackageDirectory` 讀取資源，以 `DataDirectory` 保存私人持續性檔案。

## 原始碼

- [`libraries/Snap.Hutao.Plugin.Packaging`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging)
- [`tools/PluginPack`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tools/PluginPack)

## 另請參閱

- [建立第一個外掛程式](./PluginSDK2-GettingStarted.md)
- [API 參考](./PluginSDK2-API.md)
- [從 SDK 1.x 移轉](./PluginSDK2-Migration.md)
