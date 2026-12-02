---
title: "Membuat plugin pertama"
description: "Buat plugin dari templat proyek Visual Studio, terbitkan DLL native x64, kemas sebagai `.hutao`, lalu buka halamannya di Snap Hutao Remastered."
dir:
  order: 10
---

# Membuat plugin pertama

Buat plugin dari templat proyek Visual Studio, terbitkan DLL native x64, kemas sebagai `.hutao`, lalu buka halamannya di Snap Hutao Remastered.

## Prasyarat

Instal Visual Studio 2026, workload Desktop development with C++, .NET 11 SDK, Windows SDK, dan PowerShell 7. Templat modul bernama C++ menggunakan VS 18.7, v145, dan C++/WinRT 3.0. Gunakan versi dependensi pada templat SDK.

## Langkah

Dari akar repositori sumber, buat distribusi SDK lokal. `2.0.0-preview.1` adalah contoh versi paket lokal; ganti dengan versi distribusi Anda. Salin hasil ke `C:\HutaoSdk`.
```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

1. Buka `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` sebagai ZIP dan ekstrak ZIP templat dari `tools/VisualStudio/`.
2. Salin `Snap.Hutao.Plugin.CSharp.zip`, `Snap.Hutao.Plugin.Cpp.zip`, atau `Snap.Hutao.Plugin.CppModules.zip` ke folder templat proyek pengguna Visual Studio.
3. Mulai ulang Visual Studio, cari **Snap Hutao Plugin**, lalu pilih C# Native AOT, C++/WinRT Headers, atau Modules.
4. Tetapkan `id` yang stabil, nama, penulis, dan versi di `manifest.template.json`.

### C#

Tambahkan sumber NuGet lokal untuk `Snap.Hutao.Plugin.SDK` dan `Snap.Hutao.Plugin.Projection`. Profil NativeAot menghasilkan pustaka native bersama. Jalankan perintah dari direktori proyek.
```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

### C++

Atur `HutaoNativeSdkRoot` ke `C:\HutaoSdk\native` (berisi `include` dan `metadata`). Build Release | x64 di Visual Studio, lalu jalankan skrip pengemasan. Templat header dan modul memakai kontrak WinMD yang sama.
```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

Temukan `.hutao` di `artifacts/`, instal dari halaman pengelolaan plugin, dan konfirmasi kepercayaan. Aktifkan plugin, pilih My Plugin, lalu klik tombol untuk melihat notifikasi. Setelah mengubah DLL, build atau terbitkan ulang, kemas, dan mulai ulang host.

## Contoh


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


## Kode sumber

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## Lihat juga

- [Arsitektur plugin](./PluginSDK2-Architecture.md)
- [Menambahkan fitur plugin](./PluginSDK2-Cookbook.md)
- [Format paket plugin](./PluginSDK2-Packages.md)
- [Membangun dan menguji plugin](./PluginSDK2-Testing.md)
