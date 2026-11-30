# Arsitektur dan Model Pengembangan SDK 2.0

## 1. Apa itu plugin

Plugin Snap Hutao adalah DLL native x64 yang dimuat ke proses host. Plugin bukan WinUI Application terpisah ataupun class library C# yang dimuat melalui reflection. C++ dan C# Native AOT (kompilasi Ahead-of-Time menjadi kode mesin) dapat menghasilkan DLL tersebut. Host hanya mengenali WinRT ABI (Application Binary Interface: konvensi pemanggilan dan tata letak interface) publik, bukan tipe implementasi C++ atau tipe CLR C#. Plugin dan host berbagi objek WinUI native Windows, thread UI, dan izin proses, tetapi modul Native AOT yang berdiri sendiri tidak berbagi status runtime terkelola.

```mermaid
flowchart TD
    IDL["HutaoPlugin.idl: kontrak lifecycle inti"] --> MIDL["Compiler MIDL"]
    MIDL --> WM["Contracts.winmd"]
    AUTH["Interface bisnis C#: contracts/Services"] --> AW["CsWinRT Authoring → Services.winmd"]
    WM --> CPP["Proyeksi C++/WinRT"]
    AW --> CPP
    AW --> CS
    WM --> CS["Proyeksi CsWinRT C#"]
    CS --> SDK["Facade SDK C#"]
    CPP --> CP["Link plugin C++"]
    SDK --> AP["Publish Native AOT plugin C#"]
    CP --> DLL["DLL native x64"]
    AP --> DLL
    DLL --> PACK["PluginPack: DLL + resource + manifest"]
    PACK --> ZIP[".hutao"]
    ZIP --> HOST["Snap Hutao / PrototypeHost"]
    HOST --> ABI["HutaoPluginCreate → IHutaoPlugin"]
    CS --> HOST
```

Panah menunjukkan artefak build atau hubungan pemakaian. Panah tersebut tidak berarti host menjalankan MIDL, NuGet, atau alat build lain saat runtime.

API bisnis baru mengikuti pendekatan **C# First**: CsWinRT Authoring membuat Services.winmd dari interface C#, lalu proyeksi dibuat bersama Contracts.winmd inti. Plugin mengakses layanan host nyata melalui GetService. Layanan pertama mencari lokasi game. Lihat [Arsitektur, pengembangan, dan verifikasi bersama Authoring](PluginSDK2-Authoring.md). IDL inti untuk saat ini tidak dimigrasikan.

## 2. Distribusi SDK dan template proyek Visual Studio

Kode plugin C# memerlukan compiler untuk mengenali tipe seperti `HutaoPlugin`, `PluginContext`, dan `IPluginContext`. Kami mendistribusikan proyeksi C# dan helper pengembangan sebagai paket NuGet yang direferensikan plugin author dengan PackageReference; mereka tidak perlu mengompilasi atau mereferensikan aplikasi Snap Hutao. Native AOT mengompilasi kode terkelola plugin ke DLL native miliknya sendiri. Instalasi dan pemakaian paket `.hutao` tidak memerlukan klien NuGet, nupkg SDK, source host, atau DLL SDK terkelola tambahan. NuGet adalah mekanisme distribusi dan resolusi dependensi, bukan runtime plugin atau sistem hot-reload.

| Komponen | Isi | Pengguna |
|---|---|---|
| Snap.Hutao.Plugin.Projection.nupkg | Proyeksi interface dari CsWinRT dan helper marshaling PluginAbi | SDK C#; source host memperoleh kode setara dari proyek proyeksi yang sama |
| Snap.Hutao.Plugin.SDK.nupkg | SDK C# dan dependensi proyeksi, template `tools/VisualStudio/`, kontrak dan header native di `tools/native/` | Direferensikan proyek C#; author C# dan C++ dapat mengambil template VS dari paket ini |
| native/include + native/metadata | HutaoPlugin.hpp, header C ABI, WinMD, IDL | Author plugin C++; C++ tidak bergantung pada dua paket C# di atas |
| PluginPack.exe | Pembuatan ZIP, hash file, validasi manifest dan PE | Developer kedua bahasa |
| PrototypeHost.exe | Menjalankan, menampilkan, dan men-debug DLL plugin nyata | Developer kedua bahasa; opsional |
| .hutao | DLL native, resource plugin, dan manifest | Pengguna akhir |

Facade SDK tidak mengubah WinRT ABI. Contohnya, C# `Context.Settings.Register("Counter", 0, "Counter")` memanggil `IPluginSettings.RegisterInt32` publik, yang implementasinya berasal dari host; paket NuGet tidak menyimpan pengaturan host sendiri. `PluginExport.Create<T>` membungkus class C# biasa milik author sebagai objek WinRT yang mengimplementasikan IHutaoPlugin. Author C++ dapat mengimplementasikan IHutaoPlugin secara langsung tanpa facade C#.

Ada tiga pendekatan pengembangan: contoh di dalam repository memakai ProjectReference; proyek eksternal sebaiknya memakai feed NuGet lokal atau publik; developer juga dapat mereferensikan dua DLL proyeksi/SDK secara manual dan mengelola semua dependensi serta analyzer AOT yang cocok, tetapi cara ini tidak direkomendasikan. Mempertahankan dua proyek yang dapat di-pack bermanfaat, namun publikasi ke NuGet.org bukan prasyarat ABI atau instalasi plugin. Build-Sdk.ps1 saat ini hanya membuat distribusi lokal; belum dipublikasikan dan belum diverifikasi di luar repository. Paket v1 lama bernama sama, NuGet 1.0.0, adalah paket build-only yang terutama mengemas otomatis lewat target MSBuild dan tidak boleh dicampur dengan v2.

### Membuat proyek plugin di Visual Studio

Setelah membuat distribusi dengan `Build-Sdk.ps1`, buka `Snap.Hutao.Plugin.SDK.<version>.nupkg` di folder `nuget/`. Folder `tools/VisualStudio/` berisi tiga ZIP template proyek:

| ZIP template | Proyek yang dibuat |
|---|---|
| `Snap.Hutao.Plugin.CSharp.zip` | C# Native AOT, mereferensikan versi SDK NuGet yang sesuai, memakai XAML compiled dan PRI komponen dengan nama yang sama |
| `Snap.Hutao.Plugin.Cpp.zip` | C++/WinRT tradisional, memakai header hasil generate melalui `#include` |
| `Snap.Hutao.Plugin.CppModules.zip` | Modul bernama C++/WinRT 3.0, memakai modul hasil generate melalui `import` |

Salin ZIP yang diperlukan tanpa perubahan ke direktori template proyek pengguna Visual Studio, mulai ulang VS, lalu cari **Snap Hutao Plugin** di Create a new project. Proses ini tidak memerlukan VSIX (ekstensi Visual Studio). Kedua template C++ memakai kontrak interface WinMD yang sama; proyek hasilnya memilih mode proyeksi melalui `CppWinRTBuildModule`. Untuk langkah build, import, dan packaging lengkap, lihat [Membuat plugin pertama dengan SDK](PluginSDK2-GettingStarted.md).

## 3. Alur pemanggilan runtime

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant H as Host
    participant D as DLL plugin native
    participant A as IPluginContext host
    U->>H: Instal/aktifkan .hutao, konfirmasi SHA256
    H->>H: Verify / ExtractApproved
    H->>D: LoadLibraryExW + GetExport
    H->>D: HutaoPluginCreate(1, result)
    D-->>H: IInspectable (satu reference yang dimiliki)
    H->>D: QueryInterface(IHutaoPlugin)
    H->>D: OnLoad(context)
    D->>A: Register setting / Log
    H->>D: OnInstall (pertama kali)
    H->>D: OnEnable
    D->>A: RegisterView / RegisterNavigationItem / RegisterCommand
    H->>H: Validasi contribution dan commit Active
    U->>H: Klik navigasi plugin
    H->>D: IPluginViewFactory.CreateView
    D-->>H: IPluginView.Element
    H->>H: PluginHostPage.ContentControl menampung view
    U->>H: Nonaktifkan atau uninstall
    H->>D: OnClosing / OnDisable (OnUninstall saat uninstall)
    H->>H: Cabut contribution; DLL tetap resident di proses
```

- IInspectable adalah interface dasar objek WinRT. QueryInterface memakai IID (GUID interface) untuk memperoleh interface, bukan reflection runtime. HRESULT adalah kode hasil lintas ABI; proyeksi bahasa mengubah kegagalan menjadi exception. C# CCW (COM Callable Wrapper) dan RCW (Runtime Callable Wrapper) masing-masing mengekspos implementasi terkelola ke COM dan memproyeksikan objek native ke kode terkelola. Reference mengikuti aturan AddRef/Release ABI; jangan mengirim alamat objek CLR atau pointer implementasi C++ secara langsung melintasi batas.
- Host membuat IPluginContext, Settings, Contributions, dan layanan lain. Plugin memanggil layanan host nyata melalui interface. Host menggunakan sistem navigasi, notifikasi, dan pengaturannya sendiri; IServiceProvider internal tidak diekspos ke pihak ketiga.
- UI STA berarti Single-Threaded Apartment. Operasi kontrol dan callback lifecycle berjalan pada thread UI host. Pekerjaan latar kembali ke UI melalui IPluginDispatcher yang telah ditangkap. SynchronizationContext.Current tidak dibagi antar dua runtime .NET, meski berada pada thread OS yang sama.
- Menonaktifkan plugin tidak membongkar DLL. DLL Native AOT tidak aman di-FreeLibrary. Kebijakan residency yang sama berlaku pada C++ agar COM vtable, callback, tipe XAML, dan reference objek yang masih hidup tidak menunjuk ke kode yang sudah di-unmap. Untuk mengganti DLL hasil build ulang, mulai ulang host.

## 4. Tanggung jawab source dan arah dependensi

Path relatif terhadap `src/`:

| Path | Tanggung jawab |
|---|---|
| Snap.Hutao.Plugin.SDK/contracts | HutaoPlugin.idl inti dan HutaoPluginAbi.h |
| Snap.Hutao.Plugin.SDK/contracts/Services | Kontrak bisnis C# First; menghasilkan Services.winmd |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection | GenerateHutaoContracts → CsWinRTGenerateProjection; PluginAbi |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK | Facade dan adapter C#; tidak mereferensikan host |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK.Native | Header helper entry point C++ |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging | Library validasi paket mandiri; tidak memuat DLL |
| Snap.Hutao.Plugin.SDK/tools/PluginPack | Program CLI yang memakai Packaging |
| Snap.Hutao.Plugin.SDK/tests/PrototypeHost | WinUI App.xaml, MainWindow, MainPage standar; menautkan source host inti |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin | Host produksi: NativePluginLoader, PluginResidency, PluginSession, PluginHostContext, PluginPriResources, SettingStore, PluginService, PluginPackageStore |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/UI/Xaml/View/Page | PluginPage, PluginSettingPage, PluginHostPage; pengelolaan, edit setting, hosting view |

PrototypeHost memakai ulang source loader, residency, session, context, dan settings store, tetapi tidak menjalankan transaksi install/update PluginService produksi atau logika navigasi aplikasi utama. Ini alat debug dan regresi ABI mandiri, bukan pengganti host produksi. Template ada di `templates/CSharpPlugin` dan `templates/CppPlugin`; `samples/CSharpAot`, `samples/CppCore`, dan `samples/CppCompiled` adalah contoh regresi mandiri, bukan dependensi wajib plugin pihak ketiga.

## 5. Bagaimana sebaiknya saya mengembangkan?

Untuk kerja sehari-hari, gunakan VS Build / Publish (profil C# NativeAot), lalu jalankan `Pack-Samples.ps1` (contoh repository) atau `Pack-Plugin.ps1` (template eksternal) untuk membuat `.hutao`. MIDL dibuat otomatis oleh proyek. Build-Sdk.ps1 hanya untuk distributor SDK; Test-Packaging.ps1 hanya regresi maintainer, bukan kewajiban author plugin.

Root source SDK dikelompokkan menurut tanggung jawab: `contracts` (IDL/ABI), `libraries` (library yang dapat dipakai ulang), `samples` (contoh runnable mandiri), `templates` (titik awal proyek eksternal), `tools` (alat CLI), `tests` (host pengujian), dan `build` (skrip build). CppCore dan CppCompiled adalah DLL berbeda; pemuatan XBF tidak lagi dipilih berdasarkan ID.

Library ekstensi game yang sudah ada melewati deklarasi `gameLibraries` pada paket yang disetujui ke layanan peluncuran Island yang sudah ada, bukan melalui operasi kendali proses pada ABI plugin. Lihat [Migration](PluginSDK2-Migration.md) untuk perbandingan lengkap dengan kode lama dan [XAML](PluginSDK2-Xaml.md) untuk batas resource XAML serta contoh lengkap.

| Tujuan | Tindakan |
|---|---|
| Menulis plugin C# | Gunakan template Native AOT C#, atur feed NuGet SDK, dan publish DLL native x64 |
| Menulis plugin C++ | Gunakan template header atau module, arahkan ke WinMD dan header native SDK, build DLL x64 |
| Membuat UI | Buat kontrol melalui kode atau embed XBF XAML compiled ke PRI komponen dengan nama sama. Author C# dapat mulai dari halaman template |
| Menguji plugin | Siapkan staging → PluginPack pack → PrototypeHost Inspect and load → pilih view/command |
| Mengubah kode plugin | Tutup host pengujian, build ulang, pack ulang, dan mulai ulang; Disable dan re-enable hanya menguji lifecycle |
| Merilis ke pengguna | Distribusikan `.hutao`; pengguna memeriksa sumber dan hash di plugin manager produksi lalu menyetujuinya sebelum mengaktifkan |
| Memperluas API host | Rancang dan tinjau ABI/IID, capability, threading, ownership, versioning, dan tes terlebih dahulu; jangan mereferensikan tipe bisnis internal langsung |

C++ compiled Page memakai DLL komponen + PRI embedded. Ada laporan uji pengguna yang berhasil untuk inisialisasi PrototypeHost, Click, dan async ABI. Aplikasi produksi telah mengintegrasikan PluginPriResources yang sama; enable/startup/update tidak lagi menolak paket compiled. Build dan runtime aplikasi produksi baru belum diverifikasi. Aplikasi mempertahankan auto-discovery provider library kontrol oleh compiler XAML; App mengimplementasikan IXamlMetadataProvider secara eksplisit dan memeriksa provider plugin setelah provider hasil generate. Template dan contoh C# memakai XAML compiled melalui PRI komponen bernama sama dan provider metadata. Paket V2 loose yang ada tetap menggunakan ABI sebelumnya. Untuk perintah, lihat [Getting Started](PluginSDK2-GettingStarted.md); interface di [API](PluginSDK2-API.md); aturan paket di [Packages](PluginSDK2-Packages.md); masalah historis di [Engineering Notes](PluginSDK2-EngineeringNotes.md); bukti verifikasi di [Testing](PluginSDK2-Testing.md).
