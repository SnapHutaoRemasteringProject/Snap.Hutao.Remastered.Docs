---
title: "プラグイン パッケージ形式"
description: "`.hutao` は ZIP 形式のプラグイン パッケージです。ルートの `manifest.json` に ID、バージョン、ランタイム、機能、ファイルの SHA-256 ダイジェストを記述します。"
dir:
  order: 14
---

# プラグイン パッケージ形式

`.hutao` は ZIP 形式のプラグイン パッケージです。ルートの `manifest.json` に ID、バージョン、ランタイム、機能、ファイルの SHA-256 ダイジェストを記述します。

## 例

`manifest.template.json` を編集します。パッカーはステージング ディレクトリを読み、各通常ファイルの `files` (path, sha256) を生成し、ルートに `manifest.json` を書き込みます。以下は C# コンパイル済み XAML テンプレートのマニフェストです。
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

## 要件

| メンバー | Type / value | 説明 |
| --- | --- | --- |
| `schemaVersion` | `2` | マニフェスト形式のバージョン。 |
| `id` | `1–128 ASCII; [A-Za-z0-9][A-Za-z0-9._-]*` | 永続的な ID。大文字小文字を区別せず、パスと Windows デバイス名の規則も適用されます。 |
| `name` | `1–128` | 表示名。 |
| `version` | `major / minor / patch: Int32 ≥ 0` | プラグインのリリース バージョン。 |
| `author` | `1–16 × 1–128` | 作成者名の配列。 |
| `description` | `String ≤ 4096` | プラグインの説明。 |
| `iconPath` | `relative path` | 省略可能なアイコン ファイル。 |
| `api` | `major: 1, minMinor: 0` | ホスト ABI バージョン。 |
| `minHostVersion` | `major.minor.patch` | ホスト製品の最小バージョン。 |
| `runtime` | `winrt-native / x64 / bin/x64/*.dll` | ランタイムの種類、アーキテクチャ、エントリ DLL。 |
| `ui.mode` | `none / programmatic / loose / compiled` | ページ構築モード。 |
| `ui.metadataProvider` | `runtimeclass name` | compiled モードで必要な WinRT メタデータ プロバイダーの完全名。 |
| `capabilities` | `String[]` | 要求する SDK 機能の集合。 |
| `gameLibraries` | `inject/*.dll (≤16)` | game-libraries 機能で宣言するゲーム拡張 DLL。 |
| `files` | `{ path, sha256 }[]` | パッカー生成のファイル一覧。SHA-256 は小文字 16 進数 64 桁です。 |

| 機能 | WinRT | C# |
| --- | --- | --- |
| `settings` | `IPluginSettings` | `Context.Settings` |
| `notifications` | `IPluginNotifications` | `Context.Notify` |
| `navigation` | `IPluginContributions.RegisterView / RegisterNavigationItem` | `Context.RegisterView / RegisterNavigationItem` |
| `commands` | `IPluginContributions.RegisterCommand` | `Context.RegisterCommand` |
| `dialogs` | `IPluginDialogs` | `Context.ShowMessageAsync` |
| `xaml` | `IPluginUi` | `Context.LoadXaml / ParseXaml` |
| `game-path` | `IHutaoGamePathService` | `Context.GamePath` |
| `game-libraries` | `manifest.gameLibraries` | `manifest.gameLibraries` |

ステージングには `/` 区切りの相対パスと x64 ネイティブ PE DLL を使用します。パスは 1024 文字、セグメントは 255 文字まで。ZIP 256 MiB、単一項目 256 MiB、展開合計 512 MiB、4096 項目、manifest 256 KiB、XAML 1 MiB、アイコン 4 MiB が上限です。compiled では同名 PRI を DLL の隣に配置します。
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


## 解説

有効化するパッケージのインストール時にホストがマニフェスト、ダイジェスト、ABI を検証し、信頼確認を表示します。`.hutao` は有効化、`.hutaodisabled` は無効化の意図を表します。同じ ID と上位バージョンで更新をステージし、再起動後に適用、有効化成功後にバックアップを削除します。ロールバックは旧パッケージを無効状態に復元し、再度信頼を確認して有効化します。アンインストール時は既定で `Plugins/<id>` の設定と `data/` を保持します。

プラグインはホスト プロセスの権限でネイティブ コードを実行します。機能宣言は SDK サービスの認可に、ダイジェストは整合性検証に使用されます。信頼できる発行元のパッケージを使用してください。`PackageDirectory` からリソースを読み、`DataDirectory` に永続データを保存します。

## ソース コード

- [`libraries/Snap.Hutao.Plugin.Packaging`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging)
- [`tools/PluginPack`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tools/PluginPack)

## 関連項目

- [最初のプラグインを作成する](./PluginSDK2-GettingStarted.md)
- [API リファレンス](./PluginSDK2-API.md)
- [SDK 1.x から移行する](./PluginSDK2-Migration.md)
