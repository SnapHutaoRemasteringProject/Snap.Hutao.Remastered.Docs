---
title: "XAML ページを開発する"
description: "プラグインは `IPluginView` を通じて WinUI の `UIElement` を提供します。コードによるコントロール、ルース XAML、コンパイル済み XAML を選択します。"
dir:
  order: 15
---

# XAML ページを開発する

プラグインは `IPluginView` を通じて WinUI の `UIElement` を提供します。コードによるコントロール、ルース XAML、コンパイル済み XAML を選択します。

## 概要

| ui.mode | 説明 |
| --- | --- |
| `none` | コマンド、設定などページを持たない機能。 |
| `programmatic` | C# または C++ で WinUI コントロールを作成します。 |
| `loose` | xaml を宣言し、実行時に XAML を読み込みまたは解析します。 |
| `compiled` | WinUI Page をコンパイルし、XBF を PRI に埋め込み、metadataProvider を宣言します。 |

## Compiled XAML

C# テンプレートは `PluginPage.xaml`、`PluginPage.xaml.cs`、`XamlExports.cs` を使用します。Page 項目としてコンパイルし、コンストラクターで InitializeComponent を呼び出します。DLL と同名 PRI を `bin/x64/` に発行します。XBF はコンパイル済み XAML、PRI は XBF を含むパッケージ リソース インデックスです。`ui.metadataProvider` は生成された WinRT ランタイム クラス名、URI のプレフィックスは DLL 名に対応します。ホストは PluginPriResources と IXamlMetadataProvider でリソースと型を解決します。

[PluginPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/PluginPage.xaml) · [XamlExports.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/XamlExports.cs)

## Loose XAML

`views/Main.xaml` を None 項目として配置し、`ui.mode` を `loose` に設定して navigation、xaml、notifications を宣言します。ルース XAML では実行時の名前検索とコードのイベント購読を使用します。x:Class、x:Bind、生成イベント コネクタはコンパイル済みページの機能です。C# AOT の WinRT キャスト先を DynamicWindowsRuntimeCast で指定します。
```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Button x:Name="RunButton" Content="Run" />
</StackPanel>
```

```csharp
[WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
[WinRT.DynamicWindowsRuntimeCast(typeof(Microsoft.UI.Xaml.Controls.Button))]
private PluginView CreateView()
{
    FrameworkElement root = (FrameworkElement)Context.LoadXaml("views/Main.xaml");
    var button = (Microsoft.UI.Xaml.Controls.Button)root.FindName("RunButton");
    void Click(object sender, RoutedEventArgs args) => Context.Notify(NotificationKind.Success, "Run");
    button.Click += Click;
    return new(root, () => button.Click -= Click);
}
```

## Binding

C# AOT の `{Binding}` は生成された ICustomPropertyProvider で ViewModel のプロパティにアクセスします。partial ViewModel に `[WinRT.GeneratedBindableCustomProperty]` を付与し、INotifyPropertyChanged を実装します。x:Bind はコンパイル時にコードを生成します。素材の絶対パスには PackageDirectory、コンパイル済みリソースにはコンポーネント URI を使用します。

[SampleViewModel.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs) · [BindingPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)

## ソース コード

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)
- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)

## 関連項目

- [プラグインに機能を追加する](./PluginSDK2-Cookbook.md)
- [API リファレンス](./PluginSDK2-API.md)
- [プラグインをビルドしてテストする](./PluginSDK2-Testing.md)
