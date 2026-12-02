---
title: "トラブルシューティング"
description: "ビルド、読み込み、スレッド、リソースの問題を診断します。最初の具体的なエラーから調べ、修正後に対応するテストを再実行します。"
dir:
  order: 19
---

# トラブルシューティング

ビルド、読み込み、スレッド、リソースの問題を診断します。最初の具体的なエラーから調べ、修正後に対応するテストを再実行します。

## 概要

### MSB3073 / MIDL

最初の Exec エラーを確認し、Windows SDK、cl.exe、復元された WinMD、project.assets.json を調べます。

### NU1507

実際のパッケージ ソースに packageSourceMapping を設定します。

### CsWinRT1028 / 1034

ABI に公開する実装型を partial にし、動的 WinRT キャストに DynamicWindowsRuntimeCast を使用します。

### C3779

Controls.Primitives の ButtonBase など、メンバーを定義する投影を include または import します。

### 0x8001010E / RPC_E_WRONG_THREAD

UI スレッドで `CaptureDispatcher()`（C++ は `context.Dispatcher()`）を取得してからバックグラウンド処理を開始します。ワーカーで通常のデータを処理し、`InvokeAsync` で UI コールバックを実行します。C# の WinUI 非同期イベントでは UI スレッドから `RunOnUiAsync` を呼び出して同期コンテキストを設定します。ホストと Native AOT プラグインは別々のマネージド ランタイムと同期コンテキストを持ちます。

### DLL load / export

C# Native AOT 発行または C++ x64 ビルドを使用し、ネイティブ PE、HutaoPluginCreate エクスポート、依存 DLL を確認します。

### XAML / PRI

DLL と PRI のベース名、metadataProvider 名、コンポーネント URI、XBF EmbeddedData を確認します。

### Binding

C# AOT の `{Binding}` は生成された ICustomPropertyProvider で ViewModel のプロパティにアクセスします。partial ViewModel に `[WinRT.GeneratedBindableCustomProperty]` を付与し、INotifyPropertyChanged を実装します。x:Bind はコンパイル時にコードを生成します。素材の絶対パスには PackageDirectory、コンパイル済みリソースにはコンポーネント URI を使用します。

## 例


```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```


## ソース コード

- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)

## 関連項目

- [API リファレンス](./PluginSDK2-API.md)
- [XAML ページを開発する](./PluginSDK2-Xaml.md)
- [プラグインをビルドしてテストする](./PluginSDK2-Testing.md)
