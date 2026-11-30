# Verifikasi SDK 2.0, Troubleshooting, dan Migrasi v1

Baca [Arsitektur dan Model Pengembangan](PluginSDK2-Architecture.md) terlebih dahulu. Kegagalan build/runtime historis, diagnostik asli, commit perbaikan, serta batas verifikasi dikumpulkan di [Engineering Notes](PluginSDK2-EngineeringNotes.md). Halaman ini menjalankan tes regresi versi saat ini; hasil Pass historis tidak dihitung sebagai Pass saat ini.

Untuk tes WinMD/IID, empat kombinasi, dan DI nyata untuk layanan C# First baru, lihat [Verifikasi Authoring](PluginSDK2-Authoring.md). Jalankan Exercise C# First service pada kedua contoh core. PrototypeHost memakai fixture; pada aplikasi produksi, pasang breakpoint untuk memastikan IGameService.GetGamePathAsync benar-benar dipanggil.

## 1. Build dan regresi

### A. Debug harian di Visual Studio

1. Tutup PrototypeHost yang sedang terbuka. Buka `src/Snap.Hutao.Plugin.SDK/Snap.Hutao.Plugin.SDK.slnx`, pilih Debug | x64, lalu Build Solution. MIDL/proyeksi dan kedua DLL C++ dibuat otomatis saat Build.
2. Di Samples, klik kanan TestPlugin.Aot → Publish → NativeAot → Publish. Periksa `artifacts/aot-plugin/TestPlugin.Aot.dll`. C# Build tidak menggantikan langkah ini.
3. Dari terminal di root SDK, kemas paket (satu-satunya skrip harian):

```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

Untuk publish ulang hanya C#, tambahkan `-Sample CSharpAot`; jika hanya mengubah contoh C++, tambahkan `-Sample CppCore` atau `-Sample CppCompiled`. Skrip tidak menjalankan Build/Publish. Sebelum mengubah C#, tutup host dan pack hanya setelah Publish sukses. Bila perlu, hapus `artifacts/aot-plugin` lama. Jangan mengira file lama adalah hasil publish baru.

4. Jadikan PrototypeHost startup project dan tekan F5. Saat mengganti paket, tutup seluruh proses lalu mulai lagi:

| Tombol | Paket | View untuk diuji |
|---|---|---|
| C++ core | artifacts/TestPlugin.Native.Core.hutao | programmatic, loose |
| C++ compiled (experimental) | artifacts/TestPlugin.Native.hutao | main, x:Bind, Click |
| C# AOT sample | artifacts/TestPlugin.hutao | main, binding, programmatic |

Launcher contoh hanya menerima path. Klik Inspect and load → Trust this package; pilih tiap Plugin view dan klik kontrolnya. Pada C# main periksa counter, edit, dan Save; pada binding periksa OneWay/TwoWay dan ICommand. Pilih Exercise ABI → Run command → klik OK pada dialog; pastikan Command completed. Kemudian Disable and re-enable, lalu Uninstall session. Bare DLL tidak memiliki manifest resource tervalidasi; tes UI normal wajib memakai paket `.hutao`.

### B. Matriks host Release

1. Di VS pilih Release | x64 dan Build Solution. Jika kode plugin C# berubah, Publish ulang TestPlugin.Aot (NativeAot).
2. Dari root SDK jalankan `pwsh -File .\build\Pack-Samples.ps1 -Configuration Release`.
3. Klik kanan PrototypeHost → Publish → JitRelease → Publish untuk membuat `artifacts/jit-host/PrototypeHost.exe`; kemudian pilih NativeAot → Publish untuk membuat `artifacts/aot-host/PrototypeHost.exe`. Kedua direktori semestinya berisi resources.pri. Jangan mencampur atau menimpa dua direktori publish tersebut.
4. Jalankan masing-masing EXE hasil publish dan ulangi tiga paket pada langkah A; tutup proses sebelum mengganti paket. F5 Debug tidak sama dengan Release Native AOT.
5. Kasus negatif paket: jalankan `build/Test-Packaging.ps1` (khusus regresi maintainer). Diagnostik DLL managed biasa dijelaskan di bawah.

Workspace tes ada di `LocalAppData/Snap.Hutao.Plugin.SDK.Tests`, terisolasi dari aplikasi produksi; marker instalasi adalah state memori proses tes.

## 2. Kasus inti dan bukti

| ID | Langkah | Hasil yang harus tampak |
|---|---|---|
| ABI-01 | Muat C++ core / C# AOT di tiap host | Export, QI, OnLoad, OnInstall, OnEnable selesai; UIElement nyata tampil |
| UI-01 | Pilih view programmatic dan klik Button | Teks kontrol native berubah dan notifikasi tampil; tanpa parsing XAML |
| UI-02 | Pilih view loose dan klik tombol | `.xaml` dalam manifest dimuat; kontrol bernama dan callback Click berfungsi |
| UI-03 | Pada view C# Binding klik Increment, edit Message, lalu Save | Counter OneWay update, TextBox TwoWay update draft, ICommand berjalan; membuka ulang view menampilkan nilai tersimpan |
| ASYNC-01 | Pilih Exercise ABI lalu Run command | Setting int/bool/string bolak-balik; worker tidak punya akses UI, callback dispatcher punya; dialog OK; dua Task.Yield C# dan assertion tiap tahap lolos |
| LIFE-01 | Disable and re-enable | UI/contribution hilang setelah OnDisable; instance baru paket/modul sama menjalankan OnLoad/OnEnable; OnInstall tidak diulang |
| LIFE-02 | Uninstall session | OnDisable/OnUninstall pada instance active; tidak ada FreeLibrary |
| LIFE-03 | Plugin sengaja melempar error; ulang enable/disable dan buka/tutup | HRESULT/log akurat; tidak ada contribution duplikat atau view/event/observer bocor; modul gagal tidak bisa diganti pada proses ini |
| PKG-01 | Test-Packaging.ps1 | Paket valid lulus; file ekstra, path traversal, bentrok huruf, manifest hilang, DLL diubah ditolak |
| PKG-02 | Tambahkan DLL managed, arsitektur salah, ID duplikat, atau hash salah | pack/verify/install menolak; scan tidak menjalankan DLL |
| SEC-01 | Tolak trust, ubah byte paket, jalankan elevated, exit abnormal | Hash belum disetujui tidak pernah dimuat; host elevated tidak auto-enable; marker running masuk recovery mode |
| SET-01 | Ubah/Reset setting di aplikasi lalu restart | Cache dan file persisten cocok, halaman plugin refresh; simulasi I/O gagal tidak dilaporkan sukses |
| UPDATE-01 | Instal test v1, stage v2, restart/apply, enable | Proses lama tidak mengganti modul; backup dipertahankan sampai versi baru sukses; uji proses terputus dan Roll back |
| GAME-01 | Uji capability hilang, path tak dideklarasikan, deklarasi duplikat, PE invalid, paket diubah | Validator menolak; game tidak dijalankan |
| GAME-02 | Di lingkungan terisolasi yang diizinkan game, uji ekstensi peluncuran Island dari paket active yang disetujui | Hanya library deklarasi masuk peluncuran ini; paket belum disetujui/disabled dan peluncuran biasa/Resume tidak; kompatibilitas tidak dijamin (NotRun) |
| NAV-01 | Beberapa contribution plugin, navigasi lintas halaman/kembali, konstruksi ulang window | Navigasi bawaan tetap berfungsi; ID plugin unik; PluginHostPage menampung view; view ditutup saat keluar |
| BUILD-01 | Aplikasi produksi JIT/AOT MSIX dan peluncuran unpackaged yang didukung | Instalasi, navigasi, notifikasi, setting, dan keluar normal; perilaku rilis lama tidak regresi |

### Matriks lengkap host × plugin

| Output plugin | JIT PrototypeHost | Native AOT PrototypeHost |
|---|---|---|
| C++ Core (UI programmatic, loose .xaml) | Tes positif | Tes positif |
| C++ Compiled (XBF, x:Bind) | Eksperimen positif | Eksperimen positif |
| C# Native AOT | Tes positif | Tes positif |
| DLL C# IL biasa (PublishAot=false, bare DLL) | Pengguna memastikan gagal: export hilang | Teramati EntryPointNotFoundException / Win32 127 |

Catat hasil aktual masing-masing dari enam kombinasi pertama; XAML compiled tetap eksperimental. Dua kombinasi terakhir adalah kasus diagnostik, bukan dukungan plugin managed biasa. Entry debugging bare DLL PrototypeHost tidak melakukan prevalidasi PE tambahan agar terlihat error nyata dari loader native Windows LoadLibraryExW atau CsWin32 GetProcAddress. `.hutao` produksi tetap mensyaratkan DLL native x64 dan mempertahankan pemeriksaan CorHeader. Build contoh diagnostik terpisah tanpa menimpa output Native AOT:

```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```

Skrip mengganti entry paket valid dengan DLL managed biasa lalu menghitung ulang SHA256 yang benar, kemudian mengharuskan verifikasi menolaknya; jadi penolakan tidak dapat disalahkan hanya pada hash yang salah. Setelah itu, jalankan PrototypeHost JIT/AOT terpisah, masukkan path lengkap bare DLL secara manual (jangan mengemasnya), klik Inspect and load, dan pastikan hanya sampel tepercaya yang Anda build sendiri yang diuji. Catat apakah LoadLibraryExW sukses. Jika gagal, catat Win32Exception.NativeErrorCode; jika pemetaan sukses tetapi export HutaoPluginCreate tidak ada, catat EntryPointNotFoundException dari CsWin32 GetProcAddress. Pada 2026-11-27, pengguna melaporkan kedua host tidak dapat memuat DLL IL biasa; log AOT yang diberikan menunjukkan LoadLibraryExW sukses, tetapi GetProcAddress(HutaoPluginCreate) mengembalikan ERROR_PROC_NOT_FOUND (127). JIT juga gagal, tetapi stack lengkap tidak diberikan. Ini membuktikan Build biasa tidak membuat export native; ini tidak mengembalikan loader managed ALC. Catat commit, versi SDK, path host, SHA256 paket, Windows build, log, serta Pass/Fail/NotRun setiap kasus. Mode compiled sudah diintegrasikan pada host Snap Hutao produksi, tetapi build/runtime aktual masih perlu diverifikasi.

C++ compiled tetap eksperimen terpisah: build ulang CppCompiled, kemas paket baru yang hanya berisi DLL + PRI, pilih C++ compiled (experimental), lalu pastikan Generated InitializeComponent returned, `[PluginPRI] Last embedded resource` menunjuk resource komponen (bukan none), teks x:Bind, dan Click. Uji juga tema, kontrol bersarang, resource bernama sama, banyak plugin, dan kedua host hasil publish. Integrasi AddOtherProvider pada App template standar juga perlu diverifikasi. Kegagalan tidak membatalkan tes core programmatic/loose. Aplikasi produksi kini bisa menginstal dan mengaktifkan mode compiled; ulangi langkah sama untuk C#. Verifikasi dua export dengan `dumpbin /exports`, periksa XBF kedua halaman sebagai EmbeddedData lewat `makepri dump`, dan uji perubahan counter serta teks tema pada halaman Binding.

## 3. Status saat ini dan syarat rilis

Tes nyata yang pernah dilaporkan (harness Debug lama): build/publish dan packaging kedua DLL berhasil, kedua plugin berhasil memuat UI. Page C++ compiled berhasil dengan pendekatan lama XBF mandiri/URI absolut; jalur PRI-only baru kemudian dikonfirmasi lulus oleh pengguna (lihat bukti E22 di bawah). Pada 2026-11-27 pengguna juga mengonfirmasi C++ Core dimuat normal (sebelum pemisahan proyek). Proyek hasil pemisahan, ekstensi standar, dan matriks enam positif/dua negatif masih harus diuji ulang. C# Exercise ABI pernah gagal dengan Expected UI STA; perbaikan synchronization context yang dibuat setelahnya belum memiliki bukti regresi lengkap. Host publish JIT/AOT lama sama-sama FailFast saat startup; pengguna kemudian memasukkan template WinUI standar.

Perubahan struktur, integrasi host produksi, tiga mode UI inti, contoh Binding, distribusi SDK lokal, pemulihan update, dan skrip tes pada putaran ini adalah implementasi source; **tidak ada hasil build/runtime baru dari lingkungan eksekusi Windows**. Jangan menganggap implementasi sama dengan tes lulus. Sebelum merge/rilis, jalankan tes di atas, terutama metadata provider hasil generate WinUI standar, publish resource, Binding C# AOT, generator DI aplikasi, shutdown, dan fault injection update. Perbedaan dari target Design.md awal: update memerlukan restart aplikasi eksplisit; paket lama di-uninstall sambil mempertahankan data sebelum penggantinya diinstal; XAML compiled sudah tersedia pada source produksi tetapi runtime belum diverifikasi; NuGet belum dirilis; tes tekanan reference-count ABI, seluruh fault injection transaksi, dan baseline performa produksi belum ada. Hanya log Windows nyata yang dapat menutup syarat ini; semua itu bukan janji kompatibilitas tersembunyi.

## 4. Tes aplikasi produksi

Buka `src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx` dan gunakan alur build serta publish MSIX AOT/non-AOT yang sudah ada di repository. Jangan mengubah TFM aplikasi, Windows App SDK, atau konfigurasi CI publish untuk menghindari masalah plugin. Sebaiknya gunakan profile terisolasi dahulu (repository mendukung `SNAP_HUTAO_PROFILE_ROOT` hanya pada mode unpackaged) agar tidak menyentuh direktori Plugins pengguna sebenarnya. Instal kedua paket core `.hutao` di halaman pengelolaan plugin dan jalankan kasus di atas; tes konfirmasi pengguna elevated, shutdown normal, crash simulasi, restart, update/rollback, daftar paket lama, serta retensi data. Aplikasi produksi memuat source host inti; PrototypeHost mengompilasi file tersebut lewat Compile Link dan tidak bergantung pada Snap.Hutao.Plugin.Host.dll.

## 5. Troubleshooting umum

| Error | Penyebab dan pemeriksaan |
|---|---|
| MSB3073 Generate-Contracts.ps1 | Exit code skrip eksternal; pakai `-tl:off -v:normal` untuk melihat error MIDL/MSVC/WinMD aktual |
| Package entry must be native x64 DLL | C# Build biasa, arsitektur salah, atau PE rusak; jalankan ulang Native AOT Publish |
| LoadLibrary / missing export | Periksa `dumpbin /exports`, `/dependents`; entry point, VC runtime, dependensi native |
| XAML parsing failed / Cannot locate resource | Periksa ui.mode, path manifest, hash resource; mode compiled periksa PRI komponen, key resource logis, kandidat EmbeddedData; jangan langsung menyimpulkan ABI gagal |
| Specified cast is not valid / CsWinRT1034 | Proyeksi runtimeclass dinamis dipangkas Native AOT; anotasi target cast aktual dengan DynamicWindowsRuntimeCast |
| Expected UI STA / 0x8001010E | Worker mengakses layanan host atau synchronization context runtime plugin hilang saat continuation; periksa CaptureDispatcher, UiCall, dan tiap await; jangan hapus CheckThread |
| 0xC000027B / 0xC0000602 | XAML stowed exception / fail-fast; periksa `$stowedexception` debugger, HRESULT asli, startup-error.txt, bukan hanya stack RaiseFailFastException terakhir |
| Debug normal, Publish crash saat startup | Bandingkan resources.pri, output publish, inisialisasi WinUI; proyek standar perlu App.xaml dan InitializeComponent hasil generate; PrototypeHost juga memastikan PRI ada |
| Plugin ID already mapped / restart required | Residency atau karantina modul; tutup proses; jangan FreeLibrary |
| NU1507 | Peringatan beberapa source NuGet Central Package Management; atur Package Source Mapping sesuai feed aktual; jangan anggap sebagai error AOT |

## 6. Migrasi v1 → v2

Untuk migrasi kode baris demi baris secara lengkap, lihat [Migration](PluginSDK2-Migration.md). Untuk resource compiled, PRI, dan contoh loose XAML, lihat [XAML](PluginSDK2-Xaml.md).

Snap.Hutao.Plugin.SDK 1.0.0 lama adalah paket NuGet build-only netstandard2.0 (`IncludeBuildOutput=false`) yang memakai `.targets/GenerateHutaoPlugin` untuk membuat `.hutao` otomatis setelah Build biasa. TestPlugin lama juga mereferensikan aplikasi dengan ProjectReference dan memakai [PluginMain], AssemblyLoadContext, serta API internal host. README lama ada di parent commit yang dihapus 6ce3721469609913121c955c0115a01bde94dca5. README tersebut tidak menyediakan hot-reload native yang aman.

| Lama | Baru |
|---|---|
| Paket build-only SDK 1.0.0 | NuGet facade C# + NuGet proyeksi SDK 2.0 |
| [PluginMain] | Export HutaoPluginCreate + `PluginExport.Create<T>` |
| ProjectReference ke aplikasi | Hapus; referensikan SDK, proyeksi, dan WinAppSDK yang cocok |
| Build menghasilkan DLL managed | PublishAot/NativeLib=Shared menghasilkan DLL native |
| GenerateHutaoPlugin / HutaoPluginOutputPath | staging eksplisit dan PluginPack setelah Publish |
| PluginScopedPage / ViewModel host lama | Kembalikan UIElement nyata; PluginHostPage host mengelola visual tree |
| Embedded .hxaml + reflection runtime | .xaml yang dideklarasikan manifest + LoadXaml, event, atau Binding hasil generate AOT |
| API setting lama | Daftarkan int/bool/string di OnLoad dengan `PluginSetting<T>`; path sama mempertahankan setting bernama/bertipe sama |
| inject/ | gameLibraries eksplisit + capability game-libraries memulihkan ekstensi Island lama; verifikasi game aktual menunggu |
| Patch Harmony | Tidak ada pengganti umum; gunakan interface contribution publik dan rancang ekstensi bisnis yang belum tersedia secara terpisah |
| Unload ALC | Disable logis; modul native tetap resident sampai proses keluar |

Uninstall paket lama (jangan hapus setting/data), build paket SDK2 dengan ID sama, lalu setujui trust lagi. Pertahankan nama dan tipe setting. Jangan memalsukan upgrade dengan mengubah schemaVersion manifest atau nama DLL. Migrasi selesai hanya bila ada bukti paket nyata, empat kombinasi, dan regresi aplikasi produksi.

### Verifikasi paket PRI-only (maintainer)

Dari root SDK jalankan `pwsh -File .\build\Test-Packaging.ps1 -Package .\artifacts\TestPlugin.Native.hutao`. Paket valid seharusnya diterima, sedangkan dua kasus negatif ditolak: PRI hilang (manifest sudah disesuaikan) dan XBF mandiri. Ini hanya memeriksa aturan paket; validasi data embedded memerlukan run WinUI nyata dan makepri dump, seperti di Panduan XAML.

### Verifikasi integrasi compiled pada host produksi (E22)

Log pengguna 2026-11-27 (SHA256 paket `585dd2390d3d29a887caf2ffffde072d620b0c9764f9e8c16b96fd9dfae030dc`): TestPlugin.Native, compiled, `[PluginPRI] Last embedded resource: Files/TestPlugin.Native/PluginPage.xbf`, `Generated InitializeComponent returned`, dua pesan `Compiled C++ XAML click`, worker callback, async round trip, dan Exercise ABI selesai. Item tersebut Pass (mode publish host tidak disebutkan); hasil itu tidak membuktikan Pass untuk teks x:Bind, matriks JIT/AOT, atau aplikasi produksi.

Commit integrasi produksi c95e27c: pertama Rebuild aplikasi produksi Debug|x64 tanpa plugin dan verifikasi SettingsCard, tema DevWinUI, window, navigasi, serta resource/kontrol custom yang sudah ada. Lalu instal TestPlugin.Native.hutao yang sebelumnya lulus, enable, klik navigasi, periksa halaman/event/command, disable lalu enable kembali, dan uji auto-load setelah restart. Setelah itu verifikasi publish biasa dan Native AOT serta staged update/rollback ke versi lebih tinggi. VS Output seharusnya menunjukkan `[PluginPRI] EmbeddedData: Files/TestPlugin.Native/PluginPage.xbf`. Jika tipe provider hasil generate, marshaling IXamlMetadataProvider, atau inisialisasi App gagal, catat error kompilasi atau exception pertama; integrasi source saja bukan Pass. Semua verifikasi integrasi host produksi baru berstatus NotRun.
