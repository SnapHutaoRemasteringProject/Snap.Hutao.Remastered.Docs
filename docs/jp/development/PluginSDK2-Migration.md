---
title: "SDK 1.x から移行する"
description: "SDK 2.0 では SDK 1.x のマネージド アセンブリ読み込みモデルからネイティブ DLL と WinRT コントラクトへ移行します。新しいテンプレートに処理、リソース、データを移行します。"
dir:
  order: 16
---

# SDK 1.x から移行する

SDK 2.0 では SDK 1.x のマネージド アセンブリ読み込みモデルからネイティブ DLL と WinRT コントラクトへ移行します。新しいテンプレートに処理、リソース、データを移行します。

## 手順

SDK 2.0 テンプレートでプロジェクトを作成し、ID、設定名、設定の型を保持します。処理とリソースをコピーし、ホスト呼び出しを表のとおり移行します。C# は Native AOT (`NativeLib=Shared`)、C++ はリンカーで DLL を生成します。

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


## 例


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

旧プラグインをアンインストールし、`Plugins/<id>` を保持します。同じ ID の新パッケージをインストールして設定、ページ、コマンド、通知を確認し、無効化、再有効化、再起動をテストします。ホスト内部実装を使う機能は公開コントラクトで再設計します。サービス追加はホスト サービス ガイドを参照してください。

## ソース コード

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## 関連項目

- [最初のプラグインを作成する](./PluginSDK2-GettingStarted.md)
- [プラグインに機能を追加する](./PluginSDK2-Cookbook.md)
- [プラグイン パッケージ形式](./PluginSDK2-Packages.md)
