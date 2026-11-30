# Format Paket SDK 2.0 dan Perilaku Runtime Host

## 1. Manifest schemaVersion 2

File `.hutao` adalah paket ZIP, bukan assembly. Root ZIP wajib berisi `manifest.json`, dan setiap file reguler lain harus tercantum di `files`. Edit `manifest.template.json` pada proyek source; packager membuat `files`. Berikut contoh minimal UI programmatic:

```json
{
  "schemaVersion": 2,
  "id": "Example.MyPlugin",
  "name": "My Plugin",
  "version": { "major": 1, "minor": 0, "patch": 0 },
  "author": ["Example Author"],
  "description": "Example programmatic plugin",
  "api": { "major": 1, "minMinor": 0 },
  "minHostVersion": "1.0.0",
  "runtime": { "kind": "winrt-native", "architecture": "x64", "entry": "bin/x64/MyPlugin.dll" },
  "ui": { "mode": "programmatic" },
  "capabilities": ["navigation", "notifications"]
}
```

| Field | Tipe dan batasan |
|---|---|
| schemaVersion | Integer 2; menandai format manifest paket |
| id | 1–128 karakter ASCII; diawali huruf/angka, karakter berikutnya boleh alfanumerik ._-; tidak boleh `..`, titik di akhir, atau nama device; unik tanpa membedakan huruf besar/kecil |
| name | 1–128 karakter; nama yang mudah dibaca, bukan ID |
| version | major/minor/patch; masing-masing Int32 non-negatif |
| author | 1–16 string author tidak kosong, masing-masing maksimal 128 karakter |
| description | String maksimal 4096 karakter; boleh kosong |
| iconPath | Path relatif opsional yang harus terdaftar di files |
| minHostVersion | Version tiga bagian; host membandingkan tiga bagian versi produk pertama. 1.0.0 adalah placeholder contoh tes, bukan klaim dukungan host lama |
| api | major=1, minMinor=0; nilai lain saat ini ditolak |
| runtime | kind=winrt-native, architecture=x64, entry=bin/x64/xxx.dll |
| ui.mode | none / programmatic / loose / compiled |
| ui.metadataProvider | Wajib hanya untuk compiled; nama runtimeclass WinRT komponen berkualifikasi penuh, misalnya TestPlugin.Native.XamlMetaDataProvider |
| capabilities | Array string capability unik; lihat tabel berikut |
| gameLibraries | Array opsional hingga 16 path unik level teratas `inject/*.dll`; wajib dideklarasikan bersama capability game-libraries, masuk files, dan lolos validasi native x64 PE |
| files | Dibuat packager sebagai `[{path,sha256}]`; hash 64 digit hex huruf kecil; manifest.json tidak boleh didaftarkan sendiri |

`schemaVersion` menandai format manifest; `api.major/minMinor` menandai versi binary interface (ABI) host/plugin; `version` dinaikkan author untuk setiap rilis. Manifest historis SDK 1.x tidak memiliki `schemaVersion` atau field v2 `runtime`, `api`, `ui`, dan `files`. Host menampilkan paket tersebut sebagai SDK 1.x dan meminta author membangun ulang dengan SDK v2. Manifest yang tidak memiliki `schemaVersion` tetapi berisi field v2 dianggap error.

Untuk paket compiled, PRI bernama sama berada di sebelah DLL entry dan tercantum dalam `files`. Nama file DLL komponen tanpa ekstensi sebaiknya sama dengan prefix komponen di URI XAML. XBF disimpan sebagai EmbeddedData dalam PRI agar dibaca MRT (Modern Resource Technology) host.

Pemetaan capability:

| capability | Layanan terkait |
|---|---|
| settings | IPluginSettings |
| notifications | IPluginNotifications |
| navigation | IPluginContributions.RegisterView / RegisterNavigationItem |
| commands | IPluginContributions.RegisterCommand |
| dialogs | IPluginDialogs |
| xaml | IPluginUi; hanya untuk mode loose |
| game-path | Layanan pencarian path game C# First; dapat menyinkronkan path yang sudah ditemukan aplikasi dan memerlukan active UI STA |
| game-libraries | Mendeklarasikan library pihak ketiga untuk alur peluncuran game Island yang sudah ada; bukan layanan kendali proses WinRT sembarang |

Mode `none` tidak mengizinkan navigation; mode `compiled` tidak mengizinkan xaml. Dispatcher, Log, dan metadata lifecycle tidak membutuhkan capability terpisah. Capability membatasi API SDK; **capability tidak dapat mencegah kode native dalam proses mengakses file, network, dan memori**, sehingga bukan sandbox.

## 2. Staging dan validasi

```text
stage/
  bin/x64/MyPlugin.dll
  bin/x64/OptionalNativeDependency.dll
  views/Main.xaml
  assets/icon.png
```

Letakkan `manifest.template.json` di luar staging. Entry wajib ada dan berupa DLL native x64 PE tanpa CLR CorHeader. Packager menelusuri file reguler pada staging, mengurutkan path secara ordinal, dan memakai timestamp tetap untuk ZIP entry. Hash yang reproducible memerlukan byte input identik dan toolchain yang sama. Path memakai `/`, bersifat relatif, maksimal 1024 karakter (tiap segmen maksimal 255). Yang dilarang: `..`, backslash, titik dua, spasi/titik di akhir, nama device, karakter kontrol, reparse point, duplikat tanpa membedakan huruf besar/kecil, serta konflik file/direktori. Batas validasi: paket 256 MiB, entry 256 MiB, total ekstraksi 512 MiB, maksimal 4096 ZIP entry, manifest 256 KiB, `.xaml` 1 MiB, ikon 4 MiB. Properti JSON duplikat ditolak. Validasi tidak menjalankan DLL pihak ketiga. Validasi PE tidak menjamin export, dependensi, atau kompatibilitas ABI; aktivasi tetap harus memeriksa HutaoPluginCreate dan IID IHutaoPlugin.

`PluginPack.exe pack <manifest-template> <staging-dir> <output.hutao>` membuat dan memvalidasi paket lalu mencetak SHA256. `verify <package>` mencetak ID, versi, dan SHA256. Exit code 0 berarti sukses, 1 operasi gagal, 2 penggunaan perintah salah. SHA256 ZIP bukan signature atau autentikasi penerbit; pengguna harus memastikan sumbernya.

## 2.1 Mendeklarasikan library ekstensi game (migrasi v1 inject/)

Host baru tidak memproses DLL hanya karena ada di suatu direktori. Author paket harus mendeklarasikan capability game-libraries dan mendaftarkan file di `gameLibraries`. Ini terpisah dari `runtime.entry`: yang terakhir adalah entry plugin SDK yang berjalan di host; gameLibraries adalah ekstensi untuk layanan peluncuran game yang ada. File kedua tidak memerlukan export HutaoPluginCreate, tetapi wajib berupa DLL native x64. File `inject/` yang tidak dideklarasikan tidak dimuat otomatis. Entry plugin v2 `runtime.entry` tetap wajib.

Contoh deklarasi ekstensi game yang diizinkan:

```json
"capabilities": ["game-libraries"],
"gameLibraries": ["inject/ExampleGraphicsExtension.dll"]
```

Contoh ini mengasumsikan `ui.mode=none` dan tidak ada contribution host lain. Setiap file yang dideklarasikan harus ada pada staging dan ditambahkan ke manifest hash files oleh PluginPack. Paket yang meminta capability ini menampilkan permintaan serta risikonya di dialog trust. Hanya plugin active dan disetujui yang masuk snapshot alur peluncuran game Island yang ada; file diperiksa sebelum peluncuran dan hash diperiksa lagi sebelum digunakan. Menonaktifkan paket memengaruhi peluncuran berikutnya; library yang sudah dimuat game berjalan tidak di-unload. Disable setelah snapshot peluncuran dibuat tidak mencabut snapshot itu; jangan ubah paket saat startup. Resume, peluncuran non-Island biasa, dan PrototypeHost tidak menjalankan library ekstensi game. Ini bukan API kendali PID/proses sembarang dan tidak menjamin kompatibilitas komponen pihak ketiga, anti-cheat, atau versi game. Gunakan hanya pada lingkungan yang diizinkan game.

## 3. Penyimpanan instalasi produksi dan trust

Path di bawah berada dalam HutaoRuntime.DataDirectory aktual:

```text
Plugins/
  Example.MyPlugin.hutao                 # niat tetap untuk enabled
  OtherPlugin.hutaodisabled              # niat disabled
  Example.MyPlugin/
    Counter.json
    Message.json
    data/
  .sdk2-state/
    host.lock
    running
    Example.MyPlugin/
      state.json
      pending.hutao                     # saat update distaging
      backup.hutao                      # setelah update diterapkan hingga enable pertama yang sukses
    workspaces/<process-generation>/<id>/...
```

Plugin management memindai dan memvalidasi paket tanpa memetakan DLL. ID duplikat, suffix yang konflik, atau nama file yang tidak sama dengan manifest ID tidak dijalankan. Setelah konfirmasi, pengguna harus memindahkan manual salah satu file konflik lalu refresh. Instalasi `.hutaodisabled` hanya menyimpan paket tervalidasi. Instalasi `.hutao` terlebih dahulu menampilkan ID/versi/hash ZIP SHA256 aktual dan peringatan izin satu proses yang sama; setelah pengguna mempercayainya, host menginstal dan mengaktifkannya. Enable memvalidasi kembali hash persis serta file hasil ekstraksi. ZIP lama dan DLL managed tidak dapat dijalankan. Host produksi tidak memuat DLL development tanpa paket.

`state.json` mencatat SHA256 paket yang disetujui, SHA256 callback install yang sukses, hash update tertunda dan backup, error, serta generasi proses staging. Suffix paket menyatakan niat enabled, bukan status sesi active. Host baru commit suffix enabled dan memublikasikan contribution setelah OnLoad/OnInstall/OnEnable berhasil. Saat gagal, host membersihkan context, mempertahankan paket disabled dan catatan error, serta tidak menjalankan ulang modul terkarantina yang sama.

Saat startup normal, auto-enable hanya untuk paket kompatibel yang disetujui, byte-nya tidak berubah, bersuffix `.hutao`, dan tidak memiliki update tertunda. Proses elevated melewati auto-enable; setiap enable eksplisit kemudian memerlukan konfirmasi pengguna. Jika marker `running` tersisa dari exit abnormal, host masuk recovery mode dan melewati auto-enable, tetapi pengguna dapat memilih enable manual secara eksplisit. `host.lock` mencegah beberapa host SDK2 mengelola direktori data yang sama; tiap profile sebaiknya memakai direktori data berbeda. Shutdown normal menutup instance active dan mempertahankan niat enabled; shutdown abnormal tidak menjamin callback dijalankan.

Workspace adalah isi hasil ekstraksi tervalidasi untuk proses saat ini, bukan direktori data pengguna. Setelah dipetakan, modul tetap resident sampai proses keluar; disable tidak menimpa/menghapus file yang telah dipetakan. Re-enable paket yang sama memvalidasi kumpulan file dan hash workspace. Saat lock eksklusif berikutnya diperoleh, workspace lama dibersihkan; jika ada reparse point atau error I/O, host mencatat masalah dan melewatinya.

## 4. Update, rollback, dan uninstall

Untuk update, pilih Update di plugin manager. Paket harus memiliki ID sama, versi tiga bagian yang lebih tinggi, kompatibel dengan ABI/versi host, dan pengguna harus mengonfirmasi hash-nya. Proses saat ini hanya menyiapkan update, bukan hot-replace; plugin active dapat terus berjalan. Setelah restart, pilih Apply staged update (implementasi saat ini meminta penerapan eksplisit, bukan penggantian otomatis diam-diam). Host menyimpan ZIP lama sebagai backup, memvalidasi pending, lalu menggantinya secara atomik dengan paket baru disabled. Pengguna mengaktifkan paket baru; jika berhasil backup dihapus, jika gagal backup dipertahankan untuk rollback.

Rollback: sebelum diterapkan, batalkan staging. Setelah diterapkan, jika versi baru belum berhasil di-enable, pulihkan ZIP lama tervalidasi sebagai disabled dan hapus approval; pengguna harus mengonfirmasi trust ulang. Jika proses saat ini pernah memetakan versi baru, restart lagi sebelum mengaktifkan versi pemulihan. Jika update terputus, periksa `state.json` dan SHA256 pending/backup; jika file dan marker tidak cocok, jangan otomatis mempercayai file lain. Implementasi pemulihan ini masih memerlukan fault-injection test; belum terbukti sebagai transaction log lengkap.

Uninstall instance active secara logis menonaktifkannya dan mencabut UI sebelum OnUninstall. Jika terjadi error, paket disabled dipertahankan dan error ditampilkan. Uninstall paket disabled/legacy tidak menjalankan DLL untuk memanggil callback. Secara default, setting dan data di `Plugins/<id>` dipertahankan; pengguna dapat menyetujui penghapusan manual saat aplikasi keluar. Migrasi paket lama saat ini dilakukan eksplisit: uninstall ZIP lama (data tetap), lalu instal paket hasil build SDK2 dengan ID sama. Kompatibilitas dengan AssemblyLoadContext atau API injection lama tidak dijanjikan.

## 5. Keamanan dan rilis

Plugin native memiliki izin OS proses yang sama dengan host. Kode jahat atau rusak dapat merusak host, membaca data, atau menyebabkan crash. Distribusikan hanya kode tepercaya dan jelaskan sumber, versi, SHA256, serta capability yang diminta; deklarasi izin dan hash bukan isolasi. Plugin tidak boleh menimpa file host, memaksa unload modul Native AOT, mereferensikan assembly internal, memasang hook resource global, atau melakukan injeksi reflection arbitrer. Ekstensi host inject/ lama dipulihkan melalui deklarasi eksplisit di atas; file tanpa deklarasi tidak dimuat. ABI SDK2 tidak mengekspos layanan kendali proses sembarang. Untuk titik ekstensi bisnis lain, rancang dan tinjau interface serta IID baru secara terpisah.
