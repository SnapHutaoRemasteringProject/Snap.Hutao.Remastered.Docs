---
title: "开发 XAML 页面"
description: "插件通过 `IPluginView` 向宿主提供 WinUI `UIElement`。选择程序式控件、松散 XAML 或编译型 XAML 来创建页面。"
dir:
  order: 15
---

# 开发 XAML 页面

插件通过 `IPluginView` 向宿主提供 WinUI `UIElement`。选择程序式控件、松散 XAML 或编译型 XAML 来创建页面。

## 概述

| ui.mode | 描述 |
| --- | --- |
| `none` | 命令、设置等后台功能。 |
| `programmatic` | 使用 C# 或 C++ 创建 WinUI 控件。 |
| `loose` | 声明 xaml 能力；运行时使用 LoadXaml 或 ParseXaml。 |
| `compiled` | 编译 WinUI Page，将 XBF 嵌入 PRI，声明 metadataProvider。 |

## Compiled XAML

C# 模板使用 `PluginPage.xaml`、`PluginPage.xaml.cs` 和 `XamlExports.cs`。将页面作为 Page 项参与 XAML 编译，构造函数调用 `InitializeComponent()`。发布后 DLL 与同名 PRI 位于 `bin/x64/`；XBF 是编译后的 XAML，PRI 是包含 XBF 与资源索引的包资源索引文件。`ui.metadataProvider` 对应生成的 WinRT runtimeclass 全名，组件 URI 前缀对应 DLL 名称。宿主通过 `PluginPriResources` 将组件资源解析到插件的 PRI，并通过 `IXamlMetadataProvider` 解析类型。

[PluginPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/PluginPage.xaml) · [XamlExports.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/XamlExports.cs)

## Loose XAML

将 `views/Main.xaml` 作为 None 项放入包；设置 `ui.mode` 为 `loose`，声明 `navigation`、`xaml` 与 `notifications`。松散 XAML 使用运行时名称查找和代码事件订阅；`x:Class`、`x:Bind` 与生成的事件连接器属于编译型页面。C# AOT 转换 WinRT 控件时使用 `DynamicWindowsRuntimeCast` 标记目标类型。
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

C# AOT 的 `{Binding}` 使用生成的 `ICustomPropertyProvider` 访问 ViewModel 属性。将 ViewModel 声明为 partial，添加 `[WinRT.GeneratedBindableCustomProperty]`，并实现 `INotifyPropertyChanged` 发送属性变更通知。`x:Bind` 在编译时生成访问代码。使用 `PackageDirectory` 构造资源绝对路径；编译型组件资源使用正确的组件 URI。

[SampleViewModel.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs) · [BindingPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)

## 源代码

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)
- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)

## 另请参阅

- [添加插件功能](./PluginSDK2-Cookbook.md)
- [API 参考](./PluginSDK2-API.md)
- [构建和测试插件](./PluginSDK2-Testing.md)
