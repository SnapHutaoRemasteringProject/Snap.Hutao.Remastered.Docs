# Catatan Engineering SDK 2.0

Dokumen ini mencatat kegagalan, perbaikan, reproduksi, dan risiko yang belum diverifikasi selama pengembangan branch aot/plugin pada 2026-11-26 hingga 27. Baca [Architecture](PluginSDK2-Architecture.md) dan [Getting Started](PluginSDK2-GettingStarted.md) terlebih dahulu. Pendekatan gagal historis dipertahankan sebagai catatan, **bukan konfigurasi yang direkomendasikan saat ini**. Status tes hanya berlaku untuk commit dan lingkungan yang disebut: Pass berarti ada laporan aktual; Fail berarti benar-benar gagal; NotRun berarti belum ada pengujian lanjutan. Sebagian log asli tidak tersimpan, jadi hanya error yang terkonfirmasi dikutip; HRESULT, output, atau hasil tes tidak dibuat-buat. Keberhasilan versi lama tidak menggantikan verifikasi HEAD saat ini.

## 1. Toolchain, MIDL, dan pembuatan proyeksi

### E01: Referensi WinMD tidak lengkap atau versinya tercampur

Gejala: skrip awal meminta file WinMD WinAppSDK diberikan manual. Memberikan direktori metadata WinUI saja tidak memastikan semua tipe yang dirujuk didefinisikan. WinMD adalah metadata Windows Runtime, bukan DLL managed hasil CsWinRT. Tipe di Microsoft.UI.Xaml.winmd juga merujuk komponen Composition, Dispatching, Input, InteractiveExperiences, dan lain-lain. MIDL, cppwinrt, dan cswinrt harus memakai set dependensi restore yang sama.

Riwayat perbaikan: [9f9d842](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/9f9d842728904fd32b13de568a1ac5b638881028) menerima file atau direktori; [3b143fe](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/3b143fe921f0c8ac3f949346aba8ec505eeff88f) mengaitkan pembuatan dengan VS/MSBuild; [0d8a64d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/0d8a64d3d2679cb7661c273a698c151cfc0b4a9e) menangani direktori berversi dan WebView2 WinMD.

Implementasi saat ini: `GenerateHutaoContracts` pada Projection.csproj bergantung pada ResolvePackageAssets dan menjalankan `build/Generate-Contracts.ps1` sebelum CsWinRTGenerateProjection. Skrip membaca versi restore aktual dari libraries dan packageFolders pada `obj/project.assets.json` proyek ini, bukan menelusuri seluruh cache NuGet. Untuk WinMD bernama sama dari komponen yang sama, pilih metadata berversi tertinggi yang tidak melampaui TargetPlatformVersion; jika tidak ada, pakai item tanpa versi. Nama file duplikat ditolak dan referensi disalin ke `artifacts/references`. MIDL menggabungkan Windows SDK UnionMetadata/Windows.winmd dengan referensi tersebut untuk menghasilkan satu Contracts.winmd. Dependensi build solution C++ memastikan proyek proyeksi dibangun lebih dahulu. Jangan menjalankan dua solution build mandiri secara paralel saat keduanya menulis ke direktori artifacts yang sama.

Verifikasi: log build Debug x64 aktual menunjukkan dependensi ditelusuri, MIDL memproses IDL, serta proyeksi C# dan C++ dibuat; konfigurasi lama berhasil dibangun. Error tipe hilang awal yang persis tidak tersimpan, jadi jangan menyajikan pesan hasil inferensi sebagai fakta. Build ulang branch saat ini NotRun.

### E02: MSBuild tidak menemukan preprocessor C yang dipakai MIDL

MIDL memanggil preprocessor C/C++ `cl.exe` untuk memproses IDL. PATH pada Exec C# MSBuild belum tentu berisi tool C++ VS, jadi build VS atau dotnet publish biasa tidak boleh mengasumsikan proses sudah berjalan dari shell Native Tools.

[0d8a64d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/0d8a64d3d2679cb7661c273a698c151cfc0b4a9e) menambahkan Find-MsvcCompiler: periksa VSInstallDir/VSINSTALLDIR, VCToolsInstallDir bila sesuai, lalu vswhere dan PATH; baca Microsoft.VCToolsVersion.default.txt alih-alih mengunci edisi VS atau versi kecil MSVC. Setelah ditemukan, direktori `cl.exe` ditambahkan hanya pada proses skrip. Titik di akhir VSInstallDir mencegah backslash terakhir sebelum tanda kutip penutup mengubah parsing argumen.

Log aktual menemukan VS 18, MSVC 14.52.37025 Hostx64/x64/cl.exe, dan Windows SDK 10.0.28000.0. TargetPlatformVersion proyek 10.0.26100.0 adalah konsep terpisah dari SDK yang dipakai tool. MIDL selanjutnya sukses; skrip saat ini belum dijalankan ulang.

### E03: Skrip parser metadata PowerShell rusak

[b8c9ea0](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/b8c9ea0cdfd5ded9ac64538b03d2c207fa306aed) memperbaiki regex terpotong dan blok resolver duplikat/rusak di Build-Prototype.ps1 awal. Error seperti ini berada pada parsing/eksekusi skrip, bukan definisi ABI MIDL yang salah. Saat meninjau penggantian teks otomatis, periksa khusus `$Matches`, regex, dan quoting PowerShell. Parse skrip dahulu, lalu jalankan sungguhan. Skrip saat ini adalah `build/Generate-Contracts.ps1`; nama lama hanya untuk rujukan historis.

### E04: Publish gagal dengan MSB3073 / Get-FileHash

Error aktual: Exec di Projection.csproj menjalankan `powershell.exe -NoProfile ... Generate-Contracts.ps1`, keluar 1 dan dilaporkan MSBuild sebagai MSB3073. Setelah terminal logger dimatikan, log menunjukkan MIDL sudah memproses metadata; lalu Windows PowerShell melaporkan Get-FileHash bukan cmdlet yang dikenali.

Penyebabnya bukan kompilasi Native AOT atau NU1507, melainkan perintah hash diagnostik nonesensial yang tidak tersedia di lingkungan itu; ErrorActionPreference=Stop membuat seluruh target gagal. Perbaikan [cc13755](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/cc13755c3696a16e6425aefafc08de6d05a3432c) menghapus cetak hash di akhir pembuatan kontrak, bukan menonaktifkan pemeriksaan integritas PluginPackage. Laporan pengguna berikutnya menyatakan Projection, SDK, dan TestPlugin.Aot Release Publish sukses, dengan warning CsWinRT1028/1034 dan NU1507 tersisa. Pass untuk publish historis itu; publish saat ini NotRun.

Reproduksi/diagnostik dari root SDK:

```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```

MSB3073 membungkus kegagalan perintah eksternal; cari exception spesifik pertama sebelumnya. Jangan asal mengubah TFM, versi paket SDK, atau menonaktifkan target. Bagian distribusi Build-Sdk.ps1 tetap mencetak SHA256 file menggunakan PowerShell 7. Jalur ini berbeda dari pembuatan kontrak melalui Windows PowerShell 5.1 dan harus diverifikasi terpisah.

### E05: NU1507 dan CsWinRT1028

NU1507 adalah warning banyak source dari Central Package Management yang menyarankan packageSourceMapping; ini bukan penyebab Publish gagal. Petakan feed aktual, jangan berganti ke WinAppSDK yang tidak cocok hanya untuk menghapus warning.

CsWinRT1028 menyatakan tipe implementasi yang melintasi WinRT ABI perlu `partial` agar optimizer AOT menghasilkan metadata wrapper. Warning historis melibatkan wrapper PluginContext dan RegistrationHandle yang mengimplementasikan IDisposable; source kemudian diberi partial. Tidak semua objek CLR biasa harus menjadi objek WinRT. Periksa jalur ABI aktual dan jangan memakai blanket NoWarn. Pastikan daftar warning terkini lewat build baru.

## 2. C++/WinRT: header, module, dan kode hasil generate

### E06: C3779, C2039/C2059, dan C3536

Error build Debug aktual: C3779 karena return type auto Button::Click dipakai sebelum definisinya terlihat; C2039/C2059 karena tipe implementasi TestPlugin tidak punya member `as` yang cocok / sintaks template gagal diparse; C3536 karena action belum diinisialisasi sebagai efek lanjutan kegagalan ekspresi sebelumnya.

Dalam C++/WinRT, Button mewarisi ButtonBase; implementasi konsumsi Click berasal dari proyeksi Controls.Primitives. Hanya menyertakan Controls belum tentu membuat definisi metode tersebut terlihat. Mode header perlu `<winrt/Microsoft.UI.Xaml.Controls.Primitives.h>`; mode module perlu import modul yang cocok. Macro Win32 GetCurrentTime dapat bentrok dengan metode Timeline hasil proyeksi; undefine sebelum proyeksi.

Untuk `struct TestPlugin : implements<...>`, `this` adalah pointer objek implementasi, bukan interface proyeksi. Gunakan `auto self = get_strong();` untuk memperoleh com_ptr dengan reference, lalu `self.as<IPluginViewFactory>()`, `self.as<IPluginCommand>()`, atau `lifetime.as<IPluginAction>()` untuk QI. Jangan reinterpret_cast implementation::T* menjadi interface. Pertahankan get_strong() melintasi suspend coroutine agar objek tidak hancur terlalu dini.

Perbaikan: [402d640](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/402d640221db13282e75f4d004a0aa2d3d360a7d). Build Debug aktual berikutnya berhasil; build Release CoreView baru NotRun.

### E07: Ambiguitas C2872 TestPlugin dan module C++23

Setelah beralih dari DLL biasa ke template WinUI runtime component, proyeksi IDL/XAML membuat namespace `winrt::TestPlugin`. `struct TestPlugin` global bentrok dengan namespace bernama sama yang diimpor oleh `using namespace winrt`, menghasilkan C2872; bukan module yang mengubah nama class.

Perbaikan [e46c420](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e46c420a67ca8c0440ab317fcad46b85a5cf63dd): ganti nama implementasi menjadi TestPluginImpl dan gunakan di template export; Page memakai namespace penuh `winrt::TestPlugin::Native::implementation::PluginPage`.

Proyek mengaktifkan CppWinRTBuildModule, BuildStlModules, C++23, dan menonaktifkan PCH tradisional. XamlWorkaround.h membatasi batas header teks Win32/COM dengan projection module; XamlGeneratedWorkaround.h menyediakan kompatibilitas untuk translation unit yang masih menerima textual include dari compiler XAML. Target MSBuild InjectModuleImportsIntoXamlGenerated mengatur ForcedIncludeFiles untuk XamlTypeInfo.g, XamlTypeInfo.Impl.g, XamlMetaDataProvider, dan XamlLibMetadataProvider.g setelah ComputeXamlGeneratedCompileInputs agar satu translation unit tidak memakai proyeksi textual dan module sekaligus. Jangan mengedit `.g.cpp` hasil generate.

HutaoPlugin.hpp memilih import/include berdasarkan WINRT_IMPORT_MODULE. Pada `instance.template as<IInspectable>()`, tipe instance bergantung pada T; `template` adalah keyword disambiguasi C++ yang memberi tahu compiler bahwa `as` adalah member template, bukan operator lebih kecil.

Log pengguna aktual: solution Debug x64 mencatat 6 succeeded, 0 failed, 2 up-to-date; translation unit XAML hasil generate dan linking DLL sukses. Pass untuk compile saat itu, tidak membuktikan runtime atau Release saat ini. Referensi: [OpenNet XamlWorkaround.h](https://github.com/hoshiizumiya/OpenNet/blob/master/OpenNet/XamlWorkaround.h), [CppWinRTModulesWinUI3Example](https://github.com/YexuanXiao/CppWinRTModulesWinUI3Example/commit/43a095f8e512252aeb7559577194b482624ea8ac). Template C++ pihak ketiga biasa tetap menggunakan header dan tidak mewajibkan module.

## 3. DLL native, ABI, dan lifecycle

### E08: Output Build bukan DLL Native AOT

Build biasa TestPlugin.Aot C# menghasilkan input managed. Walaupun proyek menyetel PublishAot=true, itu tidak berarti publish native selesai. Gunakan NativeLib=Shared, win-x64, dan `dotnet publish`; periksa PE native, CorHeader tidak ada, serta export HutaoPluginCreate. Link C++ langsung menghasilkan DLL native.

Pack-Samples.ps1 memisahkan direktori publish managed dan konfigurasi native C++, melakukan staging eksplisit, serta hanya mengemas DLL plugin dan resource yang dibutuhkan. PluginPack memvalidasi PE Machine, DLL flag, dan CorHeader; tool itu tidak membuktikan export, dependensi, ataupun kompatibilitas runtime. Di Developer PowerShell:

```powershell
dumpbin /headers .\artifacts\aot-plugin\TestPlugin.Aot.dll
dumpbin /exports .\artifacts\aot-plugin\TestPlugin.Aot.dll
dumpbin /dependents .\artifacts\aot-plugin\TestPlugin.Aot.dll
```

Publish dan packaging historis pernah dilaporkan berhasil; pembuatan tiga paket saat ini dan fixture negatif NotRun.

### E09: C ABI, reference COM, dan residency Native AOT

Entry seragam adalah Cdecl `HutaoPluginCreate(uint32_t abiMajor, IInspectable** result)` dengan return HRESULT. Inisialisasi result=null dan tolak ABI major yang tidak cocok. Interface WinRT sendiri memakai konvensi pemanggilan vtable yang ditentukan; jangan menerapkan Cdecl export pada semua metode COM. NativePluginLoader memperoleh export, PluginAbi.Import melakukan QI untuk IID IHutaoPlugin, lalu melepas reference owned awal. PluginExport C# menginisialisasi ComWrappers modul ini dan membungkus PluginAdapter. C++ detach_abi memberi pemanggil satu reference owned. Jangan menyalin alamat objek managed atau menghasilkan IID berbeda di host dan plugin.

NativePluginLoader menyimpan HMODULE tanpa FreeLibrary. PluginResidency membatasi dan mengarantina sesi menurut ID/path/versi/hash. Disable logis mencabut registrasi, menutup view, dan menunggu operasi async terlacak; ini berbeda dari unload fisik. Batasan ini bukan optimisasi opsional: DLL AOT tidak mendukung unload dan WinUI dapat menyimpan metadata serta objek. Tes tekanan reference count, jalur gagal, dan residency banyak plugin NotRun. Lihat [.NET Native AOT libraries](https://learn.microsoft.com/dotnet/core/deploying/native-aot/libraries).

## 4. XAML compiled: membuat Page belum membuktikan resource dapat dimuat

### E10: Path resource ms-appx untuk UserControl/Page eksternal

Pengguna merujuk [microsoft-ui-xaml#6299](https://github.com/microsoft/microsoft-ui-xaml/issues/6299): memuat UserControl dari luar app package/direktori menyebabkan InitializeComponent melempar XamlParseException, Cannot locate resource dari `ms-appx:///Plugin/PluginUserControl.xaml`. Kami awalnya mengubahnya menjadi Page ([49c73db](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/49c73db0d1663fbe059a4cd6a37768643a7c8f67)), tetapi plugin nyata masih melaporkan Cannot locate resource ... `ms-appx:///TestPlugin.Native/PluginPage.xaml`.

Penyebabnya adalah batas resolusi resource, bukan sekadar perbedaan pewarisan Page/UserControl: InitializeComponent hasil compiler XAML memakai URI relatif paket host, sementara DLL plugin diekstrak ke workspace eksternal. LoadLibrary tidak menjadikan direktori itu root resource aplikasi host. XBF adalah XAML biner hasil kompilasi, PRI adalah indeks resource; WinMD/metadata provider menyediakan informasi tipe, tetapi tidak otomatis membuat URI resource menemukan XBF yang benar.

### E11: make_self memanggil InitializeComponent otomatis; pemuatan tertunda perlu implementasi eksplisit

Alur: sesudah konstruksi, `make_self<implementation::PluginPage>()` memeriksa apakah tersedia InitializeComponent tanpa parameter dan memanggilnya. Pada saat itu context plugin belum diberikan ke Page. Constructor default saja tidak mencegah pemanggilan otomatis. Perbaikan pertama [153d43f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/153d43f5ac8a82636820009520bfed1c7934dbc7) menyembunyikan loader base class melalui private using; lalu [aefd31d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/aefd31d147c3fbef9129ee9c0e1dbb34bf0d46e5) menggantinya dengan hook InitializeComponent kosong eksplisit dan log di sekitar breakpoint.

```cpp
void PluginPage::InitializeComponent()
{
    // Context plugin belum tersedia; jangan muat resource host-relative hasil generate.
}
```

Sesudah konstruksi, InitializePluginView(context) memakai PackageDirectory tervalidasi, mengubah pemisah path dan URI-escape setiap segmen, membentuk `ms-appx:///C:/.../views/PluginPage.xaml` (XBF yang benar-benar di-deploy), menyetel `_contentLoaded`, lalu memanggil `Application::LoadComponent(*this, uri, ComponentResourceLocation::Application)`. Pertahankan Connect/GetBindingConnector hasil generate agar x:Bind, elemen bernama, dan Click code-behind berfungsi. Jangan pakai ulang objek yang inisialisasinya gagal di tengah.

Harness Debug lama pernah melaporkan Page berhasil dimuat/ditampilkan; URI relatif sebelumnya dipastikan gagal. Log lengkap tidak tersimpan, jadi jangan mengklaim semua kasus x:Bind/tema/template, banyak instance, URI, atau MSIX lulus. Saat mereproduksi, periksa InitializeComponent deferred, make_self returned, URI LoadComponent, LoadComponent returned successfully, lalu klik tombol sungguhan. Template standar dan Release/AOT saat ini NotRun.

### E12: Metadata provider XAML dan inisialisasi resource kontrol

NativePluginLoader.GetMetadataProvider memanggil DllGetActivationFactory pada DLL yang terpetakan untuk memperoleh runtimeclass factory, ActivateInstance, lalu QI IXamlMetadataProvider; reference asli sementara dilepas. Metadata provider menyelesaikan tipe/member XAML dan harus dibedakan dari masalah path resource.

PrototypeApp gaya kode lama mengimplementasikan IXamlMetadataProvider sendiri dan awalnya hanya menelusuri provider plugin, tanpa provider kontrol WinUI normal dan inisialisasi XamlControlsResources. [2d05b8f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/2d05b8ff2b0d2668ccfd4e39fba239660cd89ffb) menambahkan metadata platform serta resource kontrol; template standar kemudian menggantikan alur startup buatan tangan tersebut (lihat E15).

App.xaml.cs saat ini memakai AddOtherProvider hasil generate untuk mendaftarkan provider eksternal; ini hanya eksperimental. Provider harus tetap resident dan konflik nama sama/path berbeda ditolak. Ketersediaan API hasil generate, cache schema, serta perilaku resource banyak komponen harus diuji di Windows. Jangan memakai global resource hook privat atau menginjeksi file ke direktori instalasi host. Aplikasi produksi menolak mode compiled.

## 5. C# Native AOT: proyeksi dinamis, Binding, async

### E13: CsWinRT1034 / cast runtime type

XamlReader.Load mengembalikan Object/objek hasil proyeksi; tipe konkret runtimeclass dari FindName mungkin tidak dipakai secara statis dalam analisis AOT. Publish historis menampilkan CsWinRT1034 dan pembuatan view runtime juga pernah mengalami masalah cast. JIT dapat menyelesaikan tipe dinamis lebih banyak; JIT sukses tidak membuktikan AOT akan sukses.

[153d43f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/153d43f5ac8a82636820009520bfed1c7934dbc7) memberi atribut DynamicWindowsRuntimeCast(typeof(UIElement)) pada ParseXaml host dan target cast aktual seperti StackPanel/Button/TextBlock/TextBox pada CreateViewCore plugin. Gunakan `as` dan pesan exception spesifik untuk membedakan elemen mana yang gagal. Atribut tersebut memberi tahu generator CsWinRT tipe runtime cast yang perlu disediakan; bukan pengganti cast CLR sembarang dan tidak dapat memperbaiki file XAML yang hilang.

Ada laporan C# UI berhasil dimuat pada Debug lama; empat kombinasi saat ini NotRun. SampleViewModel baru memakai GeneratedBindableCustomProperty, partial, INotifyPropertyChanged; SampleCommand mengimplementasikan ICommand. BindingPage.hxaml menguji Binding asli, TwoWay, dan UpdateSourceTrigger melalui CCW lintas runtime independen. Ini kasus verifikasi, bukan dukungan AOT Binding umum yang sudah terkonfirmasi. Uji view berbasis event dan Binding secara terpisah.

### E14: Expected UI STA — masuk ke thread UI tidak menjamin await kembali ke sana

Gejala aktual: Exercise ABI C# AOT memunculkan Expected UI STA dalam rangkaian async. DispatcherQueue host dimiliki thread native Windows, sedangkan `SynchronizationContext.Current` pada .NET host dan Native AOT plugin adalah state terkelola milik runtime masing-masing. Memasang context pada host tidak berarti context juga terpasang saat plugin masuk ke thread OS UI yang sama.

Memasang DispatcherQueueSynchronizationContext hanya pada callback ABI awal belum cukup untuk await berulang. Saat Post menjadwalkan callback dan native dispatcher masuk kembali ke plugin, Current sisi plugin harus dibuat ulang. Jika tidak, await berikutnya dapat menangkap null dan continuation ThreadPool mengakses context.

[6b7d0d7](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/6b7d0d7ab147f482c199814c550c8aa6e32c45e3) membuat PluginUiSynchronizationContext di HutaoPlugin.cs UiCall. Setiap Post memakai queue.TryEnqueue dan menjalankan RunWithContext(this, ...) di callback, lalu memulihkan context lama dalam finally; Send menolak dispatch sinkron lintas thread. Adapter SDK membungkus lifecycle, view factory, command, dan action; event WinUI eksternal memakai PluginContext.RunOnUiAsync. Metode itu mensyaratkan caller sudah berada di UI; ini bukan perpindahan worker ke UI. Worker memakai PluginDispatcher yang sebelumnya ditangkap lewat CaptureDispatcher.

Ide regresi minimal:

```csharp
PluginDispatcher dispatcher = Context.CaptureDispatcher();
await Task.Yield();
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("first yield");
await Task.Yield();
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("second yield");
await counter.SetValueAsync(counter.Value + 1);
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("setting continuation");
```

Uji juga HasThreadAccess=false di Task.Run, true dalam callback dispatcher.InvokeAsync, kembali true sesudah await command asal, dan dialog selesai. Jangan hapus CheckThread, memaksa ConfigureAwait(false), Wait/Result sinkron di UI, atau menaruh seluruh command di Task.Run. Regresi async Windows lengkap setelah perbaikan NotRun; error belum terbukti terselesaikan.

## 6. PrototypeHost: Debug bisa berjalan bukan berarti Publish bisa berjalan

### E15: Startup FailFast host publish JIT/AOT, PRI, dan alur startup XAML normal

Program.cs lama buatan tangan memanggil Application.Start langsung serta membuat Application/Window manual tanpa inisialisasi hasil generate App.xaml standar. Harness Debug dapat berjalan, tetapi kedua host publish mandiri kemudian melaporkan FailFast startup. Tipe exception termasuk XAML stowed exception/fail-fast (0xC000027B / 0xC0000602). Kode ini adalah sinyal wrapper/exit terakhir, tidak cukup untuk membuktikan resources.pri pasti penyebabnya.

[53e19ef](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/53e19efdc50d0dceedd90f16714aa7a58f31b151) mengaktifkan EnableMsixTooling untuk memakai jalur publish PRI (tetap unpackaged) dan menangkap exception asli OnLaunched ke `%LOCALAPPDATA%/Snap.Hutao.Plugin.SDK.Tests/startup-error.txt`. Pengguna kemudian memasukkan template standar [dde7938](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/dde7938dd4c410ce945cde48768240b0db5df499); [e90a4ad](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e90a4ad83d7ab67f31f672dc22c017d1c2417cc6) memindahkan logika lama ke App.xaml/MainWindow/MainPage, menghapus entry ganda dan versi .NET 10/ARM64/paket floating yang tertimpa template; perbaikan berikutnya memulihkan ResolveReferences, GenerateProjectPriFile, penyalinan dan validasi publish.

PrototypeHost saat ini memakai WindowsPackageType=None dan WindowsAppSDKSelfContained=true serta membiarkan WinUI membuat kode startup. DLL plugin tidak menginisialisasi Windows App Runtime lagi. Periksa resources.pri, tipe EXE, dependensi WinUI, resource XAML, dan log startup di kedua direktori publish aktual. Pakai WinDbg untuk memeriksa HRESULT/pesan internal stowed exception; jangan hanya melihat stack RaiseFailFastException. Jika kegagalan terjadi sebelum App.OnLaunched, startup-error.txt mungkin tidak dibuat.

Reproduksi dengan mem-publish JitRelease dan NativeAot terpisah sesuai [Testing](PluginSDK2-Testing.md), mulai host kosong, lalu muat paket. Publish lama Fail; template baru JIT/AOT NotRun. PRI hilang adalah titik pemeriksaan penting, bukan satu-satunya penyebab yang telah dibuktikan.

## 7. Host produksi, pengelolaan paket, rilis, dan hal belum terselesaikan

[e90a4ad](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e90a4ad83d7ab67f31f672dc22c017d1c2417cc6) menghapus proyek Host terpisah dan memindahkan loader, session, context, settings store, residency ke Service/Plugin produksi; PrototypeHost memakai ulang source inti dengan Compile Link. Instalasi, navigasi, edit setting, command, update, dan distribusi SDK lokal kemudian dipulihkan. PrototypeHost tidak mencakup transaksi manager produksi maupun lifecycle window/DI aplikasi utama.

Keputusan penting dan risiko regresi:

| Keputusan | Alasan dan verifikasi |
|---|---|
| ABI tetap dan proyeksi dua bahasa | Tidak bergantung pada tipe CLR host; perubahan ABI perlu tes kompatibilitas |
| Hash paket dan allowlist ekstraksi | Mencegah pemuatan tak sengaja, kerusakan, konflik path; bukan sandbox keamanan; Test-Packaging.ps1 memiliki kasus negatif tetapi belum dijalankan |
| PluginHostPage host precompiled menampung UIElement | Menghindari Frame.Navigate dengan tipe plugin yang tak dikenal; uji navigasi banyak plugin, back, dan cleanup |
| Residency modul dan disable logis | FreeLibrary tidak aman; uji kegagalan, enable/disable berulang, callback, kebocoran |
| File JSON setting terpisah | Mempertahankan setting dengan ID/tipe sama; cache diubah setelah atomic write background; uji error I/O dan race shutdown |
| Stage update, apply eksplisit setelah restart | Tidak mengganti DLL terpetakan; backup dipertahankan sampai versi baru sukses; crash/putus transaksi perlu fault injection |
| Contoh C++ core dan compiled dipisah | Eksperimen resource tidak menghalangi ABI dasar; saat ini satu DLL memilih jalur menurut manifest PluginId |
| Migrasi v1 dan distribusi SDK | DLL managed lama tidak dimuat; instal ulang menjaga setting; NuGet dependensi development dan belum dipublikasikan |

### Tabel verifikasi saat ini (dicatat pada 00ebfee)

| Kasus | Bukti historis | HEAD saat ini |
|---|---|---|
| Solution Debug x64 | 6 succeeded, 0 failed | NotRun |
| Publish Release C# Native AOT | Sukses setelah perbaikan Get-FileHash, dengan warning | NotRun |
| UI harness Debug lama C++ / C# | Ada laporan tampil sukses | NotRun |
| Page eksternal C++ compiled | URI relatif Fail; pendekatan deferred eksplisit memiliki laporan sukses | NotRun / eksperimen |
| await berulang pada command C# | Expected UI STA Fail; perbaikan sudah di-commit | NotRun |
| Host publish JIT/AOT lama | Startup FailFast | NotRun (template standar) |
| Empat kombinasi ABI Release | Tidak ada bukti tes lengkap | NotRun |
| Binding / TwoWay / ICommand C# AOT | Contoh baru | NotRun |
| MSIX/unpackaged aplikasi produksi, update/rollback, shutdown, fault injection | Integrasi source | NotRun |
| Template eksternal, distribusi NuGet, paket negatif, reference-count dan baseline performa | Source/skrip | NotRun |

Catatan berikutnya harus menyertakan commit, Windows build, versi VS/MSVC/SDK, konfigurasi, path publish host, hash paket, error pertama lengkap, reproduksi minimal, commit perbaikan, perintah verifikasi, dan hasil. Tentukan dulu apakah error pada build, pemetaan native, ABI, resource XAML, proyeksi tipe, atau threading sebelum memilih perbaikan. Jangan menyalahkan semua masalah pada AOT atau melewatkan verifikasi produksi karena Debug berhasil.

## 8. Catatan migrasi tambahan

[cf77cd8](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/cf77cd8eaf28baf540d53282eee9f21ca36536b8) memulihkan ekstensi library game Island melalui deklarasi manifest yang disetujui, snapshot active, dan pemeriksaan hash sebelum penggunaan; tidak menambahkan API kendali proses sembarang. [b03b634](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/b03b6349fa426ffcb30970f0c9beec3ecdf12cef) menyediakan helper URI PluginXaml.hpp yang dapat dipakai ulang, Build-Plugin.ps1 template, perbaikan await event C#, dan kasus negatif paket. Regresi Windows penuh NotRun. Untuk migrasi EmbeddedResource/XamlReader.Load, penyisipan navigasi aktual, dan deklarasi library game dari v1, lihat [Migration](PluginSDK2-Migration.md); untuk perbedaan PRI/XBF dan integrasi resource global yang belum selesai, lihat [XAML](PluginSDK2-Xaml.md).

### E16: Error kompilasi PrototypeHost standar CS0103: AddOtherProvider tidak ada

AddOtherProvider bukan API publik Application; ini member partial App yang dibuat bersyarat oleh compiler XAML. Template upstream [CSharpAppPass1.tt](https://github.com/microsoft/microsoft-ui-xaml/blob/main/src/XamlCompiler/BuildTasks/Microsoft/Xaml/XamlCompiler/CodeGenerators/CSharpAppPass1.tt#L90-L99) membuatnya saat `!ProjectInfo.GenerateProviderCode && !ProjectInfo.EnableTypeInfoReflection`; implementasi forwarding `_AddOtherProvider` Pass2 memakai kondisi sama. `DoNotGenerateOtherProviders` mengatur GenerateProviderCode=false. Proyek PrototypeHost secara eksplisit menyetel `EnableTypeInfoReflection=false` dan `XamlCodeGenerationControlFlags=DoNotGenerateOtherProviders`, lalu memanggil AddOtherProvider sebelum App.InitializeComponent untuk mendaftarkan `Microsoft.UI.Xaml.XamlTypeInfo.XamlControlsXamlMetaDataProvider`. Setelah pembuatan OtherProviders otomatis dimatikan, provider kontrol platform wajib dipulihkan; jika tidak, XamlControlsResources di App.xaml standar mungkin tidak dapat ditemukan. Provider plugin tetap ditambahkan secara dinamis kemudian melalui RegisterMetadataProvider. Jangan mengedit file hasil generate atau memakai reflection. Lihat Microsoft [#5318](https://github.com/microsoft/microsoft-ui-xaml/issues/5318). Error CS0103 aktual sudah dikonfirmasi; Windows Debug, Release, dan JIT/AOT Publish setelah perbaikan masih NotRun. Bersihkan obj/bin PrototypeHost lalu build ulang; periksa deklarasi AddOtherProvider di App.g.i.cs, implementasi `_AddOtherProvider` di XamlTypeInfo.g.cs, startup host kosong, dan pemuatan Page eksternal. Perbaikan ini tidak membuktikan pemetaan resource PRI telah terintegrasi.

### E17: C++ Core tidak sengaja masuk ke Page compiled

Log menunjukkan Core menjalankan Creating Page / LoadComponent URI, artinya runtime masuk ke kode yang seharusnya hanya untuk mode compiled. Sebelumnya kedua paket berbagi TestPlugin.Native.dll dan PluginId memilih factory. DLL basi, paket salah, atau konfigurasi build tercampur dapat menyebabkan gejala ini, tetapi penyebab nyata belum dibuktikan dengan breakpoint/hash. Pengguna kemudian memastikan Core kembali normal. Untuk menghapus coupling contoh, `d8979f7` memisahkan kedua proyek dan DLL; `cb53dcb` memindahkan proyek ke samples/CppCore dan samples/CppCompiled; `f7bbe39` menerima `.xaml` standar sambil mempertahankan kompatibilitas input `.hxaml` lama. Tombol contoh PrototypeHost tidak lagi fallback ke bare DLL dan mencatat ID paket, mode, entry, hash, serta viewId. Pack-Samples mewajibkan konfigurasi build; Build-Samples membangun dan mengemas otomatis. Mekanisme URI Page/XBF eksternal yang sebelumnya terverifikasi tidak diubah, dan mode compiled belum dibuka di host produksi. Enam kombinasi positif setelah pemisahan dan tes DLL IL biasa masih NotRun; keberhasilan Core Debug lama tidak menggantikan verifikasi compile proyek baru.

### E18: Hapus kompatibilitas .hxaml dan prevalidasi ekstra bare DLL

SDK 2.0 tidak mewajibkan kompatibilitas mundur: LoadXaml hanya menerima `.xaml` dan tetap memeriksa path manifest tervalidasi; klasifikasi ukuran paket juga hanya mengenali `.xaml`. Untuk mengamati perilaku DLL IL C# biasa pada PrototypeHost JIT/AOT, precheck PE bare DLL/shared loader tambahan (ValidateNativeEntry) yang diperkenalkan f7bbe39 dibatalkan. Pemeriksaan PE native/CorHeader dan konfirmasi trust lama untuk `.hutao` produksi tetap ada. Bare DLL masuk langsung ke LoadLibraryExW; export HutaoPluginCreate dicari hanya jika pemetaan sukses. Kode error Windows aktual NotRun. Ini tidak menambah dukungan plugin C# biasa.

### E19: C# AOT LoadXaml ditolak setelah beralih ke .xaml standar

Log aktual 2026-11-27 menunjukkan OnInstall/OnLoad C# selesai, tetapi LoadXaml oleh CreateViewCore melempar UnauthorizedAccessException pada pemeriksaan ekstensi atau daftar file tervalidasi sebelum memanggil XamlReader. Source dan Pack-Samples sekarang memakai views/PluginPage.xaml; bedakan DLL/paket basi atau bare DLL tanpa manifest resource dari request dan bukti manifest aktual. Kedua pemeriksaan dipisah dan log kini memuat path, ID plugin, dan XAML yang dideklarasikan. Build-Samples membersihkan output publish/paket C# lama, menetapkan output publish secara eksplisit, dan mendukung rebuild CSharpAot saja. NativePluginLoader bersama beralih ke P/Invoke CsWin32 agar aplikasi produksi dan PrototypeHost menghasilkan pemanggilan Win32 yang sama tanpa mengubah ABI, residency, search flags, atau jalur diagnostik bare DLL. Verifikasi Windows setelah perbaikan NotRun.

### E20: Hasil aktual pemuatan DLL IL C# biasa dan alur VS-first

Pengguna melaporkan host JIT maupun AOT tidak dapat memuat `managed-fixture/TestPlugin.Aot.dll`. Log AOT jelas menunjukkan EntryPointNotFoundException: HutaoPluginCreate / Win32 127. LoadLibraryExW berhasil memetakannya, tetapi UnmanagedCallersOnly pada Build biasa hanya metadata; hanya Native AOT Publish yang menghasilkan export native. Jalur pemuatan plugin managed tidak ditambahkan. Pemeriksaan PE `.hutao` yang ada dan diagnostik bare DLL dipertahankan.

Alur harian disederhanakan: Build-Samples.ps1 dihapus; VS Build Solution otomatis membuat kontrak dan DLL C++; C# memakai profil VS NativeAot Publish; tiga contoh di-pack sesuai kebutuhan dengan Pack-Samples; dua template eksternal hanya memakai Pack-Plugin (tanpa build); profil Publish C# template ditambahkan. Generate-Contracts internal tetap otomatis; skrip distribusi dan kasus negatif bukan alat harian. XAML compiled plugin masih bergantung pada XBF fisik; PRI-only saat itu belum terverifikasi, jadi pendekatan URI eksternal yang telah lulus tidak diubah. Verifikasi Windows alur VS baru NotRun.

### E21: Beralih dari XBF fisik ke resource PRI tertanam

Pendekatan URI absolut lama pernah memuat Page dengan sukses, tetapi men-deploy XBF duplikat dan memerlukan URI khusus. `43dd0ce` beralih ke InitializeComponent hasil generate standar, DisableEmbeddedXbf=false, packaging PRI komponen, serta routing PrototypeHost ResourceManagerRequested + ResourceNotFound. MRT ResourceMap.cpp upstream membuktikan kegagalan TryGetValueWithContext juga memicu ResourceNotFound; WinUI ModernResourceProvider.cpp mencari path Files/ dan MRTResource.cpp dapat memuat EmbeddedData. Gunakan ResourceManager dan Context terpisah, salin qualifier; jangan mengubah PRI host, mengimplementasikan ResourceMap sealed, atau memakai hook privat. Paket mewajibkan PRI bernama sama dan menolak XBF mandiri; kasus negatif serta log hit aktual ditambahkan. ResourceMap.TryGetSubtree tidak melewati callback itu; perilaku x:Uid dan qualifier lengkap belum diuji. Pass Debug lama tidak sama dengan Pass PRI-only; jalur baru saat itu NotRun. Host produksi masih menolak compiled dan compiled C# belum dibuat.

### E22: Tes C++ PRI-only lulus; integrasi host produksi

Pada 2026-11-27 pengguna melaporkan TestPlugin.Native.hutao (SHA256 `585dd2390d3d29a887caf2ffffde072d620b0c9764f9e8c16b96fd9dfae030dc`): Generated InitializeComponent returned, Last embedded resource adalah Files/TestPlugin.Native/PluginPage.xbf, dua Click, worker UI callback, async round trip, dan Exercise ABI selesai. Item PRI-only tersebut Pass; mode publish host tidak disebutkan. Commit c95e27c memindahkan PluginPriResources ke Service/Plugin produksi dan menggunakannya ulang di PrototypeHost melalui Compile Link. App produksi berlangganan ResourceManagerRequested pada fase PreConstruct GeneratedConstructor; App.PluginXaml.cs mengimplementasikan IXamlMetadataProvider secara eksplisit, memakai lookup dependensi otomatis provider hasil generate lalu menambahkan pencarian provider plugin. Implementasi tidak memakai DoNotGenerateOtherProviders dan tidak mengunci daftar provider kontrol pihak ketiga. Upstream CSharpTypeInfoPass2.tt membuat XamlMetaDataProvider mandiri pada pass1/pass2, sedangkan forwarding method publik App hanya dibuat pada pass2; karena itu forwarding interface eksplisit memakai provider hasil generate mandiri. XamlProjectName ditetapkan ke nama proyek asli yang disanitasi, Snap_Hutao_Remastered. Gate compiled di enable, startup, dan update dihapus. Compile/runtime produksi baru NotRun. Loose / IPluginUi dipertahankan karena C# compiled belum diimplementasikan. E16/E21 hanya kondisi historis; ikuti entri ini dan panduan API/XAML saat ini.

## Keputusan arsitektur lanjutan C# First

Kontrak bisnis baru memakai CsWinRT 2.3.1 C# Authoring → WinMD → proyeksi consumer terpadu. Pertahankan ABI inti yang telah diverifikasi dan hindari API publik seluruh aplikasi yang tipenya tidak valid untuk WinRT serta konflik dependensi pada tahap generator. Lihat [Arsitektur dan verifikasi Authoring](PluginSDK2-Authoring.md). SourceGeneration PR #2 menangani analisis dan source generation XAML/AOT, bukan pengganti authoring WinMD. Verifikasi Windows saat ini NotRun.

## E16: CsWinRT 2.3.1 Authoring + WinMDOnly tidak menghasilkan WinRT.Module

Build Windows aktual (aplikasi produksi Debug / win-x64 / PublishAot=true) melaporkan `ExportsType.g.cs(16,20): error CS0234: The type or namespace name 'Module' does not exist in the namespace 'WinRT'` pada proyek Services.Authoring. Paket tes SourceGeneration lokal berhasil dibuat dan restore sukses. Error terjadi ketika mengompilasi Authoring; proyek utama dan kompilasi native Native AOT belum dimulai.

[Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L183-L190) melewati GenerateSources dalam mode WinMDOnly; tetapi [Execute](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L539-L551) tetap membuat ExportsType.g.cs saat CsWinRTComponent=true, yang memanggil `global::WinRT.Module.GetActivationFactory`. Module itu biasanya dibuat oleh `cswinrt.exe -component`. Perbaikan: hapus CsWinRTGenerateWinMDOnly dan CompilerVisibleProperty-nya, pertahankan Authoring lengkap, dan konsumsi hanya WinMD melalui dependensi build ReferenceOutputAssembly=false. Jangan menulis Module sendiri, upgrade dependensi, atau menonaktifkan diagnostik AOT. Kegagalan asli teramati; build Windows setelah perbaikan NotRun.
