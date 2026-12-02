---
title: "プラグインのアーキテクチャ"
description: "SDK 2.0 はホストとプラグインの間のアプリケーション バイナリ インターフェイス (ABI) に Windows Runtime (WinRT) を使用します。C# Native AOT と C++/WinRT はコントラクトとパッケージ形式を共有します。"
dir:
  order: 11
---

# プラグインのアーキテクチャ

SDK 2.0 はホストとプラグインの間のアプリケーション バイナリ インターフェイス (ABI) に Windows Runtime (WinRT) を使用します。C# Native AOT と C++/WinRT はコントラクトとパッケージ形式を共有します。

## 概要

MIDL は `HutaoPlugin.idl` を `Contracts.winmd` にコンパイルし、CsWinRT Authoring は `Services.winmd` を生成します。WinMD はインターフェイス、パラメーター、型のメタデータです。CsWinRT は C# 投影を、C++/WinRT はヘッダーやモジュールを生成します。Native AOT は C# をネイティブ DLL に事前コンパイルします。ホストは `LoadLibraryExW` と `HutaoPluginCreate` で `IHutaoPlugin` を取得します。
```text
HutaoPlugin.idl → MIDL → Contracts.winmd
C# Authoring → Services.winmd
         ↓
CsWinRT / C++/WinRT → native DLL → PluginPack → .hutao
         ↓
Host → HutaoPluginCreate → IHutaoPlugin → IPluginContext
```

## ライフサイクル

| メンバー | 説明 |
| --- | --- |
| `OnLoad(context)` | コンテキストの取得、既定設定と初期拡張の登録。 |
| `OnInstall()` | 新しいパッケージ ハッシュの初回インストールで実行。冪等な処理でデータを初期化します。 |
| `OnEnable()` | ビュー、ナビゲーション、コマンドを登録し、成功後に公開します。 |
| `OnDisable()` | 拡張の解除、イベント購読の解除、処理のキャンセル、セッション オブジェクトの解放。 |
| `OnUninstall()` | アクティブ インスタンスのアンインストール時に OnDisable 後に実行し、既定でユーザー データを保持します。 |

ホストは UI シングルスレッド アパートメント (STA) でライフサイクルを実行します。OnLoad の成功後に必要に応じて OnInstall、続いて OnEnable を呼び出します。無効化で拡張を解除し、DLL はプロセス終了までマップされたままです。無効なパッケージのアンインストールではファイルを削除します。ナビゲーション時にビューを生成し、離れる際に OnClosing を呼び出してツリーを切り離します。

## 解説

UI スレッドで `CaptureDispatcher()`（C++ は `context.Dispatcher()`）を取得してからバックグラウンド処理を開始します。ワーカーで通常のデータを処理し、`InvokeAsync` で UI コールバックを実行します。C# の WinUI 非同期イベントでは UI スレッドから `RunOnUiAsync` を呼び出して同期コンテキストを設定します。ホストと Native AOT プラグインは別々のマネージド ランタイムと同期コンテキストを持ちます。

プラグインはホスト プロセスの権限でネイティブ コードを実行します。機能宣言は SDK サービスの認可に、ダイジェストは整合性検証に使用されます。信頼できる発行元のパッケージを使用してください。`PackageDirectory` からリソースを読み、`DataDirectory` に永続データを保存します。

## ソース コード

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs)

## 関連項目

- [API リファレンス](./PluginSDK2-API.md)
- [プラグイン パッケージ形式](./PluginSDK2-Packages.md)
- [ホスト サービスを定義する](./PluginSDK2-Authoring.md)
