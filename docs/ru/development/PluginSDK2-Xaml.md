---
title: "Разработка страниц XAML"
description: "Плагин предоставляет приложению `UIElement` WinUI через `IPluginView`. Для создания страниц используются элементы управления в коде, свободный XAML или скомпилированный XAML."
dir:
  order: 15
---

# Разработка страниц XAML

Плагин предоставляет приложению `UIElement` WinUI через `IPluginView`. Для создания страниц используются элементы управления в коде, свободный XAML или скомпилированный XAML.

## Обзор

| ui.mode | Описание |
| --- | --- |
| `none` | Команды, настройки и функции без страниц. |
| `programmatic` | Создавайте элементы WinUI в C# или C++. |
| `loose` | Объявите xaml; загружайте или разбирайте XAML во время выполнения. |
| `compiled` | Компилируйте WinUI Page, встраивайте XBF в PRI и укажите metadataProvider. |

## Compiled XAML

Шаблон C# использует `PluginPage.xaml`, `PluginPage.xaml.cs` и `XamlExports.cs`. Компилируйте страницу как элемент Page, вызывайте InitializeComponent в конструкторе. Опубликуйте DLL и одноимённый PRI в `bin/x64/`. XBF — компилированный XAML; PRI — индекс ресурсов пакета с XBF. `ui.metadataProvider` указывает полное имя класса WinRT, префикс URI соответствует имени DLL. Приложение разрешает ресурсы через PluginPriResources, типы — через IXamlMetadataProvider.

[PluginPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/PluginPage.xaml) · [XamlExports.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/XamlExports.cs)

## Loose XAML

Поместите `views/Main.xaml` как элемент None, задайте `ui.mode` равным `loose` и объявите navigation, xaml и notifications. Свободный XAML использует поиск имён во время выполнения и подписки из кода. x:Class, x:Bind и сгенерированные обработчики относятся к компилированным страницам. В C# AOT укажите целевые типы приведения через DynamicWindowsRuntimeCast.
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

В C# AOT `{Binding}` получает свойства ViewModel через сгенерированный ICustomPropertyProvider. Объявите partial ViewModel, добавьте `[WinRT.GeneratedBindableCustomProperty]` и реализуйте INotifyPropertyChanged. x:Bind генерирует код при компиляции. Для ресурсов используйте абсолютные пути на основе PackageDirectory или URI компонента для компилированных ресурсов.

[SampleViewModel.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs) · [BindingPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)

## Исходный код

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)
- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)

## См. также

- [Добавление функций плагина](./PluginSDK2-Cookbook.md)
- [Справочник API](./PluginSDK2-API.md)
- [Сборка и тестирование плагинов](./PluginSDK2-Testing.md)
