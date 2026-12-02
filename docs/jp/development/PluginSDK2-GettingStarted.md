---
title: "最初のプラグインを作成する"
description: "Visual Studio のプロジェクト テンプレートでプラグインを作成し、x64 ネイティブ DLL を発行して `.hutao` パッケージにまとめ、Snap Hutao Remastered でページを開きます。"
dir:
  order: 10
---

# 最初のプラグインを作成する

Visual Studio のプロジェクト テンプレートでプラグインを作成し、x64 ネイティブ DLL を発行して `.hutao` パッケージにまとめ、Snap Hutao Remastered でページを開きます。

## 前提条件

Visual Studio 2026、C++ によるデスクトップ開発、.NET 11 SDK、Windows SDK、PowerShell 7 をインストールします。C++ 名前付きモジュール テンプレートは VS 18.7、v145、C++/WinRT 3.0 を使用します。SDK テンプレートに指定された依存バージョンを使用します。

## 手順

ソース リポジトリのルートからローカル SDK を生成します。`2.0.0-preview.1` はローカル パッケージの例です。実際のバージョンに置き換え、出力を `C:\HutaoSdk` にコピーします。
```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

1. `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` を ZIP として開き、`tools/VisualStudio/` のテンプレート ZIP を展開します。
2. `Snap.Hutao.Plugin.CSharp.zip`、`Snap.Hutao.Plugin.Cpp.zip`、または `Snap.Hutao.Plugin.CppModules.zip` を Visual Studio のユーザー プロジェクト テンプレート フォルダーにコピーします。
3. Visual Studio を再起動し、**Snap Hutao Plugin** を検索して C# Native AOT、C++/WinRT Headers、または Modules を選択します。
4. `manifest.template.json` で永続的な `id`、名前、作成者、バージョンを設定します。

### C#

`Snap.Hutao.Plugin.SDK` と `Snap.Hutao.Plugin.Projection` の復元用にローカル NuGet ソースを追加します。NativeAot 発行プロファイルはネイティブ共有ライブラリを生成します。プロジェクト フォルダーで実行します。
```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

### C++

`HutaoNativeSdkRoot` を `C:\HutaoSdk\native`（`include` と `metadata` を含む）に設定します。Visual Studio で Release | x64 をビルドし、パッケージ スクリプトを実行します。ヘッダーとモジュールは同じ WinMD を使用します。
```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

`artifacts/` の `.hutao` をプラグイン管理ページでインストールし、信頼を確認します。プラグインを有効にして My Plugin を選択し、ボタンの通知を確認します。DLL 更新後は再ビルドまたは発行、パッケージ化、ホストの再起動を行います。

## 例


```csharp
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;
using Microsoft.UI.Xaml;
using Snap.Hutao.Plugin.Contracts;
using Snap.Hutao.Plugin.SDK;

namespace Example.MyPlugin;

public static unsafe class Exports
{
    [UnmanagedCallersOnly(EntryPoint = "HutaoPluginCreate", CallConvs = [typeof(CallConvCdecl)])]
    public static int Create(uint abiMajor, nint* result) => PluginExport.Create<MyPlugin>(abiMajor, result);
}

public sealed class MyPlugin : HutaoPlugin
{
    public override void OnLoad(PluginContext context) => context.Log(NotificationKind.Information, "Loaded");

    public override void OnEnable()
    {
        Context.RegisterView("main", CreateView);
        Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
    }

    private PluginView CreateView()
    {
        PluginPage page = new();
        void Click(object sender, RoutedEventArgs args) => Context.Notify(NotificationKind.Success, "Hello from plugin");
        page.ActionButton.Click += Click;
        return new(page, () => page.ActionButton.Click -= Click);
    }
}
```


## ソース コード

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## 関連項目

- [プラグインのアーキテクチャ](./PluginSDK2-Architecture.md)
- [プラグインに機能を追加する](./PluginSDK2-Cookbook.md)
- [プラグイン パッケージ形式](./PluginSDK2-Packages.md)
- [プラグインをビルドしてテストする](./PluginSDK2-Testing.md)
