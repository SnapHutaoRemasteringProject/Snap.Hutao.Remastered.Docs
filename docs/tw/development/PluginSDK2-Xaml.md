---
title: "開發 XAML 頁面"
description: "外掛程式透過 `IPluginView` 向主機提供 WinUI `UIElement`。選擇程式碼控制項、鬆散 XAML 或編譯型 XAML 建立頁面。"
dir:
  order: 15
---

# 開發 XAML 頁面

外掛程式透過 `IPluginView` 向主機提供 WinUI `UIElement`。選擇程式碼控制項、鬆散 XAML 或編譯型 XAML 建立頁面。

## 概觀

| ui.mode | 描述 |
| --- | --- |
| `none` | 命令、設定等背景功能。 |
| `programmatic` | 以 C# 或 C++ 建立 WinUI 控制項。 |
| `loose` | 宣告 xaml 功能；執行時使用 LoadXaml 或 ParseXaml。 |
| `compiled` | 編譯 WinUI Page，將 XBF 嵌入 PRI，宣告 metadataProvider。 |

## Compiled XAML

C# 範本使用 `PluginPage.xaml`、`PluginPage.xaml.cs` 和 `XamlExports.cs`。將頁面作為 Page 項目參與 XAML 編譯，建構函式呼叫 `InitializeComponent()`。發佈後 DLL 與同名 PRI 位於 `bin/x64/`；XBF 是編譯的 XAML，PRI 是包含 XBF 與資源索引的套件資源索引檔。`ui.metadataProvider` 對應產生的 WinRT runtimeclass 全名，元件 URI 前綴對應 DLL 名稱。主機透過 `PluginPriResources` 及 `IXamlMetadataProvider` 解析資源和型別。

[PluginPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/PluginPage.xaml) · [XamlExports.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/XamlExports.cs)

## Loose XAML

將 `views/Main.xaml` 作為 None 項目放入套件；設定 `ui.mode` 為 `loose`，宣告 `navigation`、`xaml` 與 `notifications`。鬆散 XAML 使用執行時名稱查詢與程式碼事件訂閱；`x:Class`、`x:Bind` 和產生的事件連接器屬於編譯型頁面。C# AOT 轉換 WinRT 控制項時使用 `DynamicWindowsRuntimeCast` 標記目標型別。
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

C# AOT 的 `{Binding}` 使用產生的 `ICustomPropertyProvider` 存取 ViewModel 屬性。將 ViewModel 宣告為 partial，新增 `[WinRT.GeneratedBindableCustomProperty]` 並實作 `INotifyPropertyChanged`。`x:Bind` 在編譯時產生存取程式碼。使用 `PackageDirectory` 組成資源絕對路徑；編譯型元件使用正確的 URI。

[SampleViewModel.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs) · [BindingPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)

## 原始碼

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)
- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)

## 另請參閱

- [新增外掛程式功能](./PluginSDK2-Cookbook.md)
- [API 參考](./PluginSDK2-API.md)
- [建置和測試外掛程式](./PluginSDK2-Testing.md)
