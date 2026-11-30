# Snap Hutao Plugin SDK 2.0: Panduan Memulai

Panduan ini ditujukan untuk source SDK 2.0 dan distribusi preview lokal: Windows x64, .NET 11, Windows App SDK 2.6.6-experimental, CsWinRT 2.3.1, C++/WinRT 3.0.260818.1, dan Windows SDK 10.0.28000.0. Gunakan versi aktual di Directory.Packages.props repository. Jangan upgrade WinAppSDK secara terpisah atau mengganti arsitektur untuk mengatasi masalah ABI. `2.0.0-preview.1` adalah contoh build lokal, bukan rilis paket publik.

Untuk memanggil layanan bisnis Hutao yang nyata, bukan hanya membuat UI sendiri, baca [Authoring C# First dan pemanggilan layanan bisnis](PluginSDK2-Authoring.md). IHutaoGamePathService baru tersedia pada SDK C# dan WinMD C++.

## 0. Jalur terpendek: tampilkan item navigasi dari plugin pertama

Anda hanya memerlukan distribusi SDK, bukan seluruh aplikasi. Langkah berikut mengasumsikan SDK diekstrak ke `C:\HutaoSdk`; jika belum ada, buat dari repository seperti dijelaskan di bagian 2.

### Membuat plugin dari Create a new project Visual Studio

1. Buka `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` sebagai ZIP dan ekstrak ZIP template yang diperlukan dari `tools/VisualStudio/`. `Snap.Hutao.Plugin.CSharp.zip` adalah C# Native AOT; `Snap.Hutao.Plugin.Cpp.zip` adalah mode header C++/WinRT tradisional; `Snap.Hutao.Plugin.CppModules.zip` adalah mode named module C++/WinRT 3.0. Salin ZIP tanpa perubahan ke direktori user project templates Visual Studio. Default-nya `Documents/Visual Studio <version>/Templates/ProjectTemplates`.
2. Mulai ulang Visual Studio dan cari **Snap Hutao Plugin** di Create a new project. Nama proyek dipakai untuk nama file DLL dan ID default manifest. ID hanya menerima huruf ASCII, angka, titik, garis bawah, dan tanda hubung. Sebelum rilis, ganti ID dan author contoh di `manifest.template.json`.
3. Template C# mereferensikan versi SDK yang sama dengan templatenya. Tambahkan source paket untuk paket SDK dan Projection. Publish memakai profil `NativeAot` yang disertakan. Untuk template C++, set `HutaoNativeSdkRoot` ke `tools/native` yang diekstrak dari paket NuGet yang sama, atau `native` di distribusi lengkap. Direktori tersebut harus berisi `include` dan `metadata`. Kedua template C++ memerlukan workload C++ desktop dan Windows SDK yang ditentukan proyek. Template named-module memakai VS 2026 18.7, toolset v145, dan C++/WinRT 3.0 untuk menghasilkan dan mengimpor modul `winrt.*`. Mode header memakai proyeksi WinRT yang cocok melalui `#include`.
4. Di direktori proyek, jalankan `Pack-Plugin.ps1` dengan `-SdkDirectory` yang menunjuk ke distribusi SDK lengkap berisi `PluginPack/PluginPack.exe`.

Visual Studio memindai direktori user-template; VSIX (ekstensi Visual Studio) tidak diperlukan. Dependensi proyek NuGet dipulihkan setelah proyek dibuat, jadi ZIP template harus disalin manual.

### Menyalin template source

**C#:** Salin `templates/CSharpPlugin` ke `C:\MyPlugin`. Di Visual Studio buka Tools → NuGet Package Manager → Package Manager Settings → Package Sources, lalu tambahkan `C:\HutaoSdk\nuget` (pertahankan source yang diperlukan Windows App SDK). Buka MyPlugin.csproj, klik kanan proyek → Publish → NativeAot → Publish. Hasilnya `publish/MyPlugin.dll` dan `publish/MyPlugin.pri`. Lalu jalankan dari direktori proyek:

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

**C++:** Salin `templates/CppPlugin` ke `C:\MyNativePlugin`. Di MyNativePlugin.vcxproj set HutaoNativeSdkRoot ke `C:\HutaoSdk\native`, pilih Release | x64, lalu build proyek. Kemudian jalankan:

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

Skrip packaging ini memakai hasil build yang sudah ada; skrip tidak menjalankan dotnet publish atau MSBuild. Paket yang diharapkan adalah `artifacts/MyPlugin.hutao` dan `artifacts/MyNativePlugin.hutao`. Di PrototypeHost, masukkan path paket → Inspect and load → trust → klik tombol view. Aplikasi produksi membuat item navigasi nyata setelah instalasi. Skrip mempertahankan direktori `resources/` yang opsional. C# Page dikompilasi saat build dan PRI dengan nama yang sama di-deploy bersama DLL. Mulai ulang host setelah mengubah DLL native. C# wajib memakai Native AOT Publish; Build biasa hanya untuk memeriksa kompilasi. Untuk plugin lama, lihat [Migration](PluginSDK2-Migration.md); untuk UI, lihat [Panduan XAML](PluginSDK2-Xaml.md).

Source contoh ada di `samples/`, kontrak bersama di `contracts/`, dan proyek SDK di `libraries/`.

## 1. Pahami batas build dan runtime

Host adalah `Snap Hutao Remastered.exe` WinUI 3 yang sudah berjalan. Plugin adalah DLL native Windows. Host memetakannya dengan LoadLibraryExW dan memanggil export Cdecl `HutaoPluginCreate` untuk memperoleh interface WinRT IHutaoPlugin. Plugin C# memerlukan Native AOT (kompilasi ahead-of-time menjadi kode mesin); DLL terkelola biasa dari `dotnet build` bukan entry point plugin yang dapat diinstal. C++ memakai linker MSVC untuk menghasilkan DLL native. Kedua bahasa tidak perlu mereferensikan assembly host saat kompilasi.

SDK bukan host: SDK menyediakan kontrak dan implementasi helper; PrototypeHost adalah aplikasi tes mandiri yang ringan; PluginPack mengemas dan memvalidasi; host produksi menangani trust, penyimpanan paket persisten, enable/disable, update, UI, dan setting.

```text
Source plugin C# → SDK NuGet + proyeksi CsWinRT → kompilasi XAML + publish Native AOT → DLL native + PRI komponen
Source plugin C++ → Contracts.winmd + C++/WinRT → Link → DLL native
DLL native + manifest + resource → PluginPack → .hutao
.hutao → host memvalidasi/mengekstrak/memuat → IHutaoPlugin → UI WinRT nyata dan layanan host
```

NuGet mendistribusikan dependensi kompilasi SDK/proyeksi untuk developer C#. Ini bukan loader runtime; pengguna akhir tidak memasang paket NuGet. ProjectReference di dalam repository dapat menggantikan NuGet. Proyek eksternal sebaiknya memakai feed lokal atau feed publik di masa depan. C++ memakai WinMD yang sama, bukan NuGet SDK C#. Untuk arah dependensi, alur ABI, dan tanggung jawab proyek, lihat [Architecture](PluginSDK2-Architecture.md). Untuk troubleshooting build/runtime, lihat [Engineering Notes](PluginSDK2-EngineeringNotes.md).

## 2. Toolchain dan mendapatkan SDK

Di Windows, instal Visual Studio 2026, Desktop development with C++, komponen pengembangan C++ WinUI, Windows SDK 10.0.28000.0, .NET 11 SDK, dan PowerShell 7. Publish Native AOT C# juga memerlukan tool linker C++. Buka Developer PowerShell for VS agar tool MSVC tersedia.

### Membuat distribusi SDK dari repository aplikasi

Jalankan dari Developer PowerShell pada root repository. Jika output untuk versi yang sama sudah ada, gunakan nomor versi preview lain agar build tidak tercampur.

```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

Skrip menjalankan `dotnet pack` untuk Projection dan SDK secara terpisah, meneruskan `-Version` yang sama ke keduanya. Projection membuat proyeksi C# untuk memakai kontrak WinRT. Paket SDK mereferensikan versi Projection tersebut, menyediakan aturan MSBuild untuk plugin C# compiled di `build/Snap.Hutao.Plugin.SDK.targets`, menyertakan tiga template VS di `tools/VisualStudio/`, dan membawa WinMD serta header C++ di `tools/native/`. Skrip kemudian mem-publish `PluginPack.exe` dan menyalin dokumentasi serta template source.

Dari `src/Snap.Hutao.Plugin.SDK`, struktur output tampak seperti berikut:

```text
artifacts/sdk/2.0.0-preview.1/
  nuget/
    Snap.Hutao.Plugin.SDK.2.0.0-preview.1.nupkg
    Snap.Hutao.Plugin.Projection.2.0.0-preview.1.nupkg
  native/include/HutaoPlugin.hpp
  native/include/HutaoPluginAbi.h
  native/metadata/Snap.Hutao.Plugin.Contracts.winmd
  native/metadata/Snap.Hutao.Plugin.Services.winmd
  native/metadata/HutaoPlugin.idl
  Snap.Hutao.Plugin.Native.2.0.0-preview.1.zip
  PluginPack/PluginPack.exe
  PrototypeHost/                     # dibuat dengan -IncludePrototypeHost
  templates/                         # template proyek untuk repository eksternal
  docs/                              # dokumentasi dalam paket
```

`Build-Sdk.ps1` hanya menulis ke direktori distribusi lokal. Author plugin memulihkan dua dependensi pengembangan dari `nuget/`, kompilasi, lalu memakai PluginPack untuk membuat paket `.hutao` yang diinstal pengguna. C++ memakai WinMD (metadata Windows); C++/WinRT menghasilkan header atau module darinya.

### Menambahkan direktori distribusi sebagai source paket

Jika distribusi sudah ada, langsung gunakan; tidak perlu mengkloning repository. Di Visual Studio buka Tools → NuGet Package Manager → Package Manager Settings → Package Sources dan tambahkan `C:\HutaoSdk\nuget`, misalnya dengan nama HutaoPluginSDK. Perintah CLI yang setara:

```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
```

Pertahankan nuget.org dan source yang diperlukan untuk mengambil paket Windows App SDK preview. Proyek dengan Central Package Management sebaiknya mendeklarasikan versi pada Directory.Packages.props masing-masing dan mengatur packageSourceMapping sesuai feed aktual; jangan gunakan versi floating pada build reproducible.

## 3. Membuat plugin C# dari awal

Mulai dari template VS atau salin `templates/CSharpPlugin`. Di `PluginPage.xaml`, ubah teks tombol, tetapi pertahankan `x:Class` dan `x:Name`. Compiler WinUI memakai yang pertama untuk menghubungkan Page ke partial class di `PluginPage.xaml.cs`, dan yang kedua agar tombol dapat diakses dari C#. Lalu temukan baris berikut di `Plugin.cs`:

```csharp
Context.RegisterView("main", CreateView);
Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
```

Baris pertama mendaftarkan factory halaman sebagai `main`; baris kedua memberi tahu host factory mana yang dipanggil saat pengguna mengklik item navigasi. `new PluginPage()` di factory memanggil InitializeComponent dan memuat halaman hasil kompilasi. Gunakan callback cleanup PluginView untuk melepas langganan event saat halaman ditutup. Kode lengkap dan alur build ada di [Tutorial halaman C# compiled](PluginSDK2-Xaml.md#halaman-compiled-c).

Jalankan dari Developer PowerShell atau pilih profil publish proyek `NativeAot` di VS:

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

Jika proyek dibuat dari template VS, ganti `MyPlugin.csproj` dengan nama file proyek aktual. Pastikan `publish/` berisi `.dll` dan `.pri` dengan nama yang sama. Native AOT mem-publish DLL sebagai kode mesin; PRI (Package Resource Index) menyimpan XBF hasil kompilasi XAML. Periksa `HutaoPluginCreate` dan `DllGetActivationFactory` memakai `dumpbin /exports .\publish\MyPlugin.dll`. Di PrototypeHost, muat `artifacts/MyPlugin.hutao`, pilih halaman, dan klik tombolnya; notifikasi dari plugin seharusnya tampil.

## 4. Membuat plugin C++/WinRT dari awal

Gunakan `templates/CppPlugin` dari distribusi atau buat proyek DLL C++ x64 di VS; WinUI Application tidak diperlukan untuk UI programmatic. Lihat konfigurasi toolchain `samples/CppCore/TestPlugin.Native.Core.vcxproj`. Template source yang disalin default-nya memakai header; untuk named module, pilih varian template proyek langsung di VS. Jika template dipindahkan, set properti MSBuild HutaoNativeSdkRoot ke direktori `native` pada distribusi SDK.

Konfigurasi utama mencakup paket NuGet CppWinRT, paket NuGet Windows App SDK, Windows SDK, windowsapp.lib, Reference/HintPath ke WinMD kontrak, dan path include SDK. Generator proyeksi C++/WinRT membuat `winrt/Snap.Hutao.Plugin.Contracts.h` dari WinMD. Mode header tradisional tidak memerlukan XamlGeneratedWorkaround.h; file tersebut hanya untuk proyek eksperimental repository yang menggabungkan XAML compile-time dengan modul C++20.

Dua template C++ VS berbagi source `MyNativePlugin.vcxproj`. Saat dikemas, keduanya ditulis sebagai proyek terpisah: `CppWinRTBuildModule` bernilai `false` pada mode header dan `true` pada mode module.

| Opsi | Perilaku MSBuild | Entry pada `MyPlugin.cpp` |
|---|---|---|
| Header | C++/WinRT menghasilkan header | `#include <winrt/Microsoft.UI.Xaml.Controls.h>` |
| Named module | C++/WinRT menghasilkan dan mengompilasi interface module; mengaktifkan STL module dan macro `WINRT_IMPORT_MODULE` | `import winrt.Microsoft.UI.Xaml.Controls;` |

Kedua proyeksi memakai WinMD dan plugin ABI (binary interface) yang sama. Template module memerlukan VS 2026 18.7 dan v145. Setelah menyalin source, jika mode diganti, bersihkan output antara `obj` sebelum build ulang agar file hasil generate dari mode lama tidak dipakai.

Export minimal:

```cpp
#include <windows.h>
#include <winrt/Windows.Foundation.h>
#include <winrt/Microsoft.UI.Xaml.h>
#include <winrt/Microsoft.UI.Xaml.Controls.h>
#include <winrt/Snap.Hutao.Plugin.Contracts.h>
#include "HutaoPlugin.hpp"

using namespace winrt;
using namespace Snap::Hutao::Plugin::Contracts;

struct MyPlugin : implements<MyPlugin, IHutaoPlugin>
{
    void OnLoad(IPluginContext const& context)
    {
        context.Log(NotificationKind::Information, L"Loaded");
    }

    void OnInstall() {}
    void OnEnable() {}
    void OnDisable() {}
    void OnUninstall() {}
};

extern "C" __declspec(dllexport) HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, ::IInspectable** result)
{
    return hutao::plugin::create<MyPlugin>(abiMajor, result);
}
```

Contoh Button programmatic dan IPluginViewFactory lengkap ada di `templates/CppPlugin/MyPlugin.cpp`. Untuk plugin lifecycle saja, set `manifest` `ui.mode` menjadi none dan hapus capability navigation/xaml yang tidak dipakai.

Di VS, set HutaoNativeSdkRoot pada MyNativePlugin.vcxproj ke `C:\HutaoSdk\native`, pilih Release | x64, lalu klik kanan Build. Output-nya `bin/Release/MyNativePlugin.dll`. Jika perlu, jalankan `dumpbin /exports` dari Developer PowerShell untuk memeriksa entry point.

Developer mode module C++ dapat melihat `samples/CppCore/ModuleCommand.cpp` dan WinRTModules.h. Jangan mengedit file `.g.h` / `.g.cpp` hasil generate karena akan ditimpa. DLL Release harus memenuhi dependensi VC runtime mesin target. DLL Debug CRT hanya untuk debug lokal, bukan paket rilis.

## 5. Membuat manifest dan paket .hutao

Gunakan schemaVersion 2 dari [Referensi Format Paket](PluginSDK2-Packages.md). Template C# sudah memiliki manifest dengan `ui.mode: compiled` dan page metadata provider. Pilih ID unik bagi plugin Anda; ID tidak boleh sama dengan plugin lain. ID bukan nama file DLL; path entry ditentukan oleh `runtime.entry`.

Untuk kerja harian, gunakan `Pack-Plugin.ps1` dari bagian 0. Langkah manual di bawah ini hanya untuk struktur paket khusus; jangan diulang jika skrip sudah cukup:

```powershell
New-Item -ItemType Directory -Force .\stage\bin\x64 | Out-Null
Copy-Item .\publish\MyPlugin.dll, .\publish\MyPlugin.pri .\stage\bin\x64
& C:\HutaoSdk\PluginPack\PluginPack.exe pack .\manifest.template.json .\stage .\MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify .\MyPlugin.hutao
```

Untuk C++, ganti file entry dengan `bin\Release\MyNativePlugin.dll` dan samakan path relatif staging dengan manifest. Salin hanya dependensi dan resource milik plugin. Jangan menyalin host, seluruh DLL Windows App SDK, atau output Build managed biasa dari Native AOT.

Packager membuat daftar files SHA256 pada manifest root, memvalidasi path ZIP, serta memeriksa DLL PE native. Jangan mengubah paket setelah di-pack; perubahan byte apa pun membutuhkan pack ulang dan konfirmasi trust ulang. Pack-Plugin.ps1 template sudah membungkus langkah ini sehingga tidak perlu membuat skrip packaging sendiri. V2 tidak auto-package setelah C# Build biasa karena output-nya bukan hasil Native AOT Publish.

## 6. Debug, iterasi cepat, dan instalasi

PrototypeHost adalah aplikasi WinUI 3 biasa. Jalankan dari distribusi SDK atau pilih sebagai startup project di repository. PrototypeHost tidak bergantung pada database, login, layanan game, atau struktur window Snap Hutao; ia menautkan source session, loader, ABI context, dan settings store host produksi. PrototypeHost menerima paket uji dan DLL development yang disetujui secara eksplisit; aplikasi produksi hanya menerima paket `.hutao` / `.hutaodisabled`. Uji paket `.hutao` sungguhan jika memungkinkan agar resource dan dependensi tidak hilang.

```powershell
& C:\HutaoSdk\PrototypeHost\PrototypeHost.exe (Resolve-Path .\MyPlugin.hutao).Path
```

Command line hanya memberikan path; konfirmasi tidak dilewati. Klik Inspect and load, konfirmasi ID/versi/hash, pilih view dari dropdown, lalu uji. Untuk plugin Anda, pilih command yang terdaftar di dropdown Plugin command dan klik Run command; Exercise ABI di TestPlugin repository hanya salah satu command regresi. Halaman plugin manager produksi juga dapat menjalankan command terdaftar. Pasang debugger VS ke proses; pilih Native untuk C++, serta Native untuk C# Native AOT dengan PDB publish yang cocok. Debugger managed C# biasa tidak dapat men-debug DLL AOT sebagai modul IL biasa. Simpan PDB terpisah; biasanya tidak dimasukkan ke paket pengguna.

Untuk update DLL: tutup seluruh proses PrototypeHost → build/publish ulang → bersihkan dan build ulang staging → pack ulang → mulai proses baru. Disable lalu re-enable hanya menguji lifecycle modul yang sama dan sudah terpetakan; itu bukan reload. Konten XAML loose boleh diedit, di-pack ulang, lalu divalidasi setelah restart. VS XAML Hot Reload hanya berlaku untuk proyek debug dan resource compiled yang didukung; hot-replace DLL Native AOT pihak ketiga sembarang tidak dijanjikan.

Di aplikasi produksi: buka pengelolaan plugin → instal `.hutao` → periksa dialog trust → enable → klik item navigasi baru. Halaman setting membaca setting terdaftar plugin; tombol command menjalankan command yang terdaftar. Instal `.hutaodisabled` hanya menyimpan paket dan tidak menjalankan kodenya. Paket XAML compiled dapat dipasang dan diaktifkan (DLL komponen + PRI bernama sama). Template dan contoh C# compiled terhubung ke jalur ini, tetapi publish, instalasi, dan pembukaan halaman tetap perlu diuji di Windows.

## 7. Langkah selanjutnya

- UI, setting, threading, dan callback: [Referensi API](PluginSDK2-API.md).
- Versi, paket, keamanan, dan update: [Referensi Format Paket](PluginSDK2-Packages.md).
- Prosedur tes maintainer: [Verifikasi dan Migrasi](PluginSDK2-Testing.md).
