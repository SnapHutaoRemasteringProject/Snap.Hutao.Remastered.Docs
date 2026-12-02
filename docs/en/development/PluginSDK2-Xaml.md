---
title: "Develop XAML pages"
description: "A plugin provides a WinUI `UIElement` through `IPluginView`. Create pages using programmatic controls, loose XAML, or compiled XAML."
dir:
  order: 15
---

# Develop XAML pages

A plugin provides a WinUI `UIElement` through `IPluginView`. Create pages using programmatic controls, loose XAML, or compiled XAML.

## Overview

| ui.mode | Description |
| --- | --- |
| `none` | Commands, settings, and other non-page features. |
| `programmatic` | Create WinUI controls in C# or C++. |
| `loose` | Declare xaml; load or parse XAML at runtime. |
| `compiled` | Compile WinUI Page, embed XBF in PRI, and declare metadataProvider. |

## Compiled XAML

The C# template uses `PluginPage.xaml`, `PluginPage.xaml.cs`, and `XamlExports.cs`. Compile the page as a Page item and call InitializeComponent in its constructor. Publish the DLL and matching PRI in `bin/x64/`. XBF is compiled XAML; PRI is the package resource index containing XBF and indexed resources. `ui.metadataProvider` identifies the generated WinRT runtime class; the component URI prefix matches the DLL name. The host uses PluginPriResources to resolve component resources and IXamlMetadataProvider to resolve types.

[PluginPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/PluginPage.xaml) · [XamlExports.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/XamlExports.cs)

## Loose XAML

Stage `views/Main.xaml` as a None item, set `ui.mode` to `loose`, and declare navigation, xaml, and notifications. Loose XAML uses runtime name lookup and code-based event subscriptions. x:Class, x:Bind, and generated event connectors belong to compiled pages. In C# AOT, annotate WinRT control cast targets with DynamicWindowsRuntimeCast.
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

In C# AOT, `{Binding}` uses generated ICustomPropertyProvider metadata to access ViewModel properties. Declare a partial ViewModel, add `[WinRT.GeneratedBindableCustomProperty]`, and implement INotifyPropertyChanged for updates. x:Bind generates access code at compile time. Use PackageDirectory to form absolute paths for packaged assets and the component URI for compiled resources.

[SampleViewModel.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs) · [BindingPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)

## Source

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)
- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)

## See also

- [Add plugin features](./PluginSDK2-Cookbook.md)
- [API reference](./PluginSDK2-API.md)
- [Build and test plugins](./PluginSDK2-Testing.md)
