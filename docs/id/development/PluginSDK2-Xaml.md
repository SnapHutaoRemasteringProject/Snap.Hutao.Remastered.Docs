---
title: "Mengembangkan halaman XAML"
description: "Plugin menyediakan `UIElement` WinUI melalui `IPluginView`. Buat halaman dengan kontrol programatik, XAML lepas, atau XAML terkompilasi."
dir:
  order: 15
---

# Mengembangkan halaman XAML

Plugin menyediakan `UIElement` WinUI melalui `IPluginView`. Buat halaman dengan kontrol programatik, XAML lepas, atau XAML terkompilasi.

## Gambaran umum

| ui.mode | Deskripsi |
| --- | --- |
| `none` | Perintah, pengaturan, dan fitur tanpa halaman. |
| `programmatic` | Buat kontrol WinUI dalam C# atau C++. |
| `loose` | Deklarasikan xaml; muat atau parse XAML saat runtime. |
| `compiled` | Kompilasi WinUI Page, sematkan XBF di PRI, dan deklarasikan metadataProvider. |

## Compiled XAML

Templat C# memakai `PluginPage.xaml`, `PluginPage.xaml.cs`, dan `XamlExports.cs`. Kompilasi halaman sebagai item Page dan panggil InitializeComponent pada konstruktor. Terbitkan DLL dan PRI bernama sama ke `bin/x64/`. XBF adalah XAML terkompilasi; PRI indeks sumber daya paket yang memuat XBF. `ui.metadataProvider` menunjuk nama kelas runtime WinRT; awalan URI cocok dengan nama DLL. Host menyelesaikan sumber daya melalui PluginPriResources dan tipe melalui IXamlMetadataProvider.

[PluginPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/PluginPage.xaml) · [XamlExports.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin/XamlExports.cs)

## Loose XAML

Tempatkan `views/Main.xaml` sebagai item None, atur `ui.mode` ke `loose`, deklarasikan navigation, xaml, dan notifications. XAML lepas menggunakan pencarian nama runtime dan langganan event melalui kode. x:Class, x:Bind, dan konektor event hasil generator milik halaman terkompilasi. Di C# AOT tandai target cast WinRT dengan DynamicWindowsRuntimeCast.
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

Di C# AOT, `{Binding}` menggunakan ICustomPropertyProvider hasil generator untuk mengakses properti ViewModel. Deklarasikan ViewModel partial, tambahkan `[WinRT.GeneratedBindableCustomProperty]`, implementasikan INotifyPropertyChanged. x:Bind menghasilkan kode saat kompilasi. Gunakan PackageDirectory untuk path absolut aset dan URI komponen untuk sumber daya terkompilasi.

[SampleViewModel.cs](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs) · [BindingPage.xaml](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)

## Kode sumber

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)
- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)

## Lihat juga

- [Menambahkan fitur plugin](./PluginSDK2-Cookbook.md)
- [Referensi API](./PluginSDK2-API.md)
- [Membangun dan menguji plugin](./PluginSDK2-Testing.md)
