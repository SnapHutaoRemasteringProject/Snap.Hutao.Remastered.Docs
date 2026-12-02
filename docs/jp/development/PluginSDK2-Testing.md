---
title: "プラグインをビルドしてテストする"
description: "PrototypeHost で ABI 呼び出し、ページ、ライフサイクルを確認し、Snap Hutao Remastered で実際のサービスと UI 統合をテストします。"
dir:
  order: 18
---

# プラグインをビルドしてテストする

PrototypeHost で ABI 呼び出し、ページ、ライフサイクルを確認し、Snap Hutao Remastered で実際のサービスと UI 統合をテストします。

## 手順

SDK ルートで `Snap.Hutao.Plugin.SDK.slnx` を開き、Debug | x64 を選択してビルドします。Samples/TestPlugin.Aot を NativeAot で発行し、以下を実行します。PrototypeHost をスタートアップに設定し、F5 でサンプル パッケージを選び、Inspect and load を実行します。
```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

CSharpAot、CppCore、CppCompiled について次のケースを実行します。PrototypeHost を JitRelease と NativeAot で発行し、本体の通常 .NET 版と Native AOT 版で確認します。

| メンバー | 説明 |
| --- | --- |
| Load / enable | 信頼確認後にナビゲーションとコマンドが表示され、成功ログが出ます。 |
| Views | 開く、閉じる、再度開く。ビューと共にイベント購読を解除します。 |
| Settings | 読み書き、リセット、変更監視、再起動後の永続値を確認。 |
| Commands / ABI | コマンド、ダイアログの承認・キャンセル、通知とディスパッチを確認。 |
| Disable / uninstall | 拡張が消え、再有効化で復元され、アンインストールでデータを保持。 |
| Update / rollback | 同じ ID の上位版をステージ、再起動、適用、有効化。ロールバックとダイジェストを検証。 |
| Game path | PrototypeHost は fixture、本体は実際のパスまたは空文字列を返します。 |


## 例


```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```


## ソース コード

- [`tests/PrototypeHost`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tests/PrototypeHost)
- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)

## 関連項目

- [最初のプラグインを作成する](./PluginSDK2-GettingStarted.md)
- [プラグイン パッケージ形式](./PluginSDK2-Packages.md)
- [トラブルシューティング](./PluginSDK2-EngineeringNotes.md)
