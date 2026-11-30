# Referensi API SDK 2.0

Referensi ini mengikuti HutaoPlugin.idl, C# PluginContext.cs / PluginSettings.cs / HutaoPlugin.cs, serta PluginHostContext.cs pada host produksi. Versi produk SDK 2.0 berbeda dari ABI major 1 / minor 0. ABI adalah interface biner antara DLL dan host; refactor proyek C# atau C++ tidak boleh mengubah IID yang sudah ada atau urutan metode vtable.

Baca [Arsitektur dan Model Pengembangan](PluginSDK2-Architecture.md) untuk hubungan ABI, NuGet, host, dan plugin. [Engineering Notes](PluginSDK2-EngineeringNotes.md) menjelaskan masalah historis threading, marshaling, XAML, dan build.

Perbandingan kode API lama dan baru ada di [Migration](PluginSDK2-Migration.md). [Panduan Pengembangan XAML](PluginSDK2-Xaml.md) berisi contoh UI lengkap dan penjelasan XBF/PRI. Library ekstensi game adalah contribution yang dideklarasikan di [Packages](PluginSDK2-Packages.md); library tersebut tidak menambah ABI kendali proses umum.

Layanan bisnis baru didefinisikan melalui C# Authoring; lihat [API bisnis C# First](PluginSDK2-Authoring.md). C# `Context.GamePath` mengembalikan `IHutaoGamePathService?`; C++ memakai `GetService(guid_of<IHutaoGamePathService>())`. `LocateAsync()` memerlukan capability game-path dan active UI STA, memanggil layanan aplikasi yang sebenarnya, lalu mengembalikan string kosong jika lokasi tidak ditemukan.

## 1. Lifecycle dan threading

| Callback | Kapan dijalankan | Yang dapat dilakukan |
|---|---|---|
| OnLoad(context) | Setiap instance baru, setelah export berhasil | Simpan context, daftarkan setting default, baca setting, log, daftarkan contribution sementara; notifikasi ditahan sampai enable |
| OnInstall() | Setelah OnLoad pertama berhasil jika hash paket belum memiliki marker instalasi selesai | Inisialisasi data privat dan jalankan migrasi idempotent; jangan daftarkan contribution |
| OnEnable() | Setelah OnLoad dan OnInstall opsional berhasil | Daftarkan view, navigasi, command; host memvalidasi viewId dan menampilkannya setelah commit |
| OnDisable() | Disable, shutdown normal, atau kegagalan enable parsial | Cabut token, lepas langganan event, batalkan pekerjaan, lepaskan objek; jangan membuat view atau dialog |
| OnUninstall() | Uninstall instance aktif saat ini, setelah OnDisable | Bersihkan bisnis; kebijakan default host mempertahankan data pengguna; uninstall plugin disabled tidak menjalankan ulang DLL |

Callback lifecycle bukan Windows DLLMain. Host memanggil semua callback pada UI STA (Single-Threaded Apartment) utama. Marker sukses dicatat setelah OnInstall berhasil; crash proses tidak menjamin efek samping file/network pihak ketiga tepat sekali, jadi operasi install harus idempotent. Jangan melempar exception C++/CLR melintasi batas native. C++/WinRT dan CsWinRT mengubah kegagalan menjadi HRESULT; host mencatat error dan melakukan cleanup.

Lifecycle view: RegisterView hanya mendaftarkan factory. Saat navigasi, host memanggil CreateView(viewId), membaca Element, lalu menaruhnya di ContentControl. Saat keluar dari view, host memanggil OnClosing sebelum menghapus elemen dari visual tree. Satu sesi plugin dapat memiliki paling banyak satu view yang di-host pada waktu bersamaan. Jangan mengakses XamlRoot yang belum tersedia dari OnLoad atau menempatkan UIElement yang sama di beberapa parent.

## 2. Facade C#

`HutaoPlugin` adalah class abstrak yang diwarisi author plugin. `Context` tersedia setelah OnLoad dimulai; objek ini tidak dikirim melintasi ABI. `PluginExport.Create<T>(uint, nint*)` menginisialisasi ComWrappers sisi plugin, membuat T, dan mengekspor IHutaoPlugin; T harus mempunyai constructor publik tanpa parameter. DLL wajib mengekspor HutaoPluginCreate. Jika berhasil, `result` adalah IInspectable dengan satu reference milik pemanggil, lalu dilepas oleh host.

### PluginContext

| Member | Return / parameter | Batasan dan kegunaan |
|---|---|---|
| PluginId, PluginName, PluginVersion | string | Metadata manifest |
| PackageDirectory | string | Workspace hasil ekstraksi tervalidasi; anggap read-only; bukan penyimpanan persisten |
| DataDirectory | string | Direktori data persisten privat plugin |
| ApiMinor | uint | ABI minor host saat ini = 0 |
| Settings | PluginSettings | Memerlukan capability settings |
| HasThreadAccess | bool | Tersedia di callback UI; di worker gunakan dispatcher yang telah ditangkap sebelumnya |
| Log(kind,message) | void | Log pada UI STA; tidak memerlukan izin notifications |
| Notify(kind,message) | void | Memerlukan notifications; ditahan selama aktivasi dan ditampilkan host saat active |
| LoadXaml(relativePath) | UIElement | Perlu xaml + loose; file harus .xaml yang dideklarasikan manifest |
| ParseXaml(markup) | UIElement | Perlu xaml + loose; diproses host XamlReader.Load; maksimum 1 MiB |
| ShowMessageAsync(title,message,primaryText="OK",secondaryText="Cancel") | `Task<DialogResult>` | Memerlukan dialogs dan status active; XamlRoot disediakan host; mengembalikan pilihan pengguna |
| RegisterView(id,factory) | IDisposable | Perlu navigation; mendaftarkan `Func<PluginView>`; viewId unik di dalam plugin |
| RegisterNavigationItem(id,title,iconGlyph,viewId) | IDisposable | Perlu navigation; merujuk viewId yang sudah terdaftar; iconGlyph satu Unicode scalar atau kosong |
| RegisterCommand(id,title,execute) | IDisposable | Perlu commands; execute adalah `Func<Task>`; jangan memulai pekerjaan panjang yang tidak di-await |
| CaptureDispatcher() | PluginDispatcher | Panggil hanya di thread UI; menghasilkan dispatcher yang dapat dibawa ke worker |
| InvokeAsync(Action) | Task | Dari UI masuk ke callback dispatcher; worker wajib memakai PluginDispatcher yang sudah ditangkap |
| `RunOnUiAsync(Func<Task>)` | Task | Untuk event UI plugin; memasang synchronization context plugin agar await berikutnya kembali ke UI; bukan API perpindahan worker-ke-UI |
| Dispose() | void | SDK juga membersihkan registrasi secara internal; author jangan Dispose context host lebih awal |

NotificationKind: Information=0, Success=1, Warning=2, Error=3. DialogResult: None=0, Primary=1, Secondary=2. Membatalkan atau menutup dialog tidak berarti Primary. Setiap plugin hanya boleh membuka satu dialog SDK pada satu waktu.

### Settings

Yang didukung hanya int (Int32), bool (Boolean), dan string (String). Daftarkan nilai default di OnLoad:

```csharp
private PluginSetting<int> counter = null!;
private PluginSetting<string> message = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Number of clicks");
    message = context.Settings.Register("Message", "Default Message", "Saved message");
}
```

Di `PluginSetting<T>`, Name adalah nama setting; Value membaca cache secara sinkron; SetValueAsync(T) menunggu penulisan disk, pembaruan cache, dan notifikasi; ResetAsync() mengembalikan default terdaftar; Subscribe(Action) mengamati perubahan yang sudah disimpan dan mengembalikan IDisposable. Penulisan hanya diizinkan saat active. Jangan menulis sembarang nilai di OnInstall/OnLoad; gunakan DataDirectory untuk data migrasi instalasi privat. Nama case-insensitive di dalam plugin dan registrasi duplikat gagal. Batas: 128 setting dan 32 observer.

```csharp
IDisposable subscription = counter.Subscribe(() => countText.Text = counter.Value.ToString());
await counter.SetValueAsync(counter.Value + 1);
await counter.ResetAsync();
// Saat halaman ditutup:
subscription.Dispose();
```

File persisten berada di `Plugins/<id>/<name>.json`. Setiap file berisi primitive JSON mentah, bukan objek JSON yang diserialisasi sebagai string. Setting lama dengan nama dan tipe sama akan dibaca. Ketidakcocokan tipe memakai default dan menulis log. Reset menulis file kosong sebagai marker pembersihan kompatibel ke belakang. Penulisan berjalan di background host; Value tidak berubah sebelum berhasil. Jangan mengedit file setting langsung dari plugin karena akan melewati cache, observer, dan serialisasi.

### Pekerjaan background dan thread UI

Dua DLL Native AOT independen—plugin dan host—memiliki runtime .NET masing-masing. Windows DispatcherQueue adalah objek native dan dapat dibagi, tetapi SynchronizationContext.Current milik runtime terkelola masing-masing. SDK membentuk context sisi plugin saat masuk ke C# dari callback ABI dan memasangnya kembali pada tiap callback Post. Jangan memakai ConfigureAwait(false) pada jalur yang masih perlu mengakses layanan host.

```csharp
private async Task ExecuteAsync()
{
    PluginDispatcher dispatcher = Context.CaptureDispatcher();
    string dataDir = Context.DataDirectory; // Baca string biasa di UI
    await Task.Run(async () =>
    {
        // Worker: hanya data biasa dan I/O; jangan akses Context, kontrol, atau Settings.
        string text = await File.ReadAllTextAsync(Path.Combine(dataDir, "message.txt"));
        await dispatcher.InvokeAsync(() => Context.Log(NotificationKind.Information, text));
    });
    // Seharusnya tetap di UI STA (SDK synchronization context melanjutkan di sini).
    await Context.ShowMessageAsync("Plugin", "Completed");
}
```

Dispatcher.InvokeAsync(Action) menjamin callback berjalan di UI; ini tidak membuat kode worker setelah pemanggilan itu berjalan di UI. Worker harus memakai `dispatcher.HasThreadAccess` yang telah ditangkap; jangan mengakses `Context.Dispatcher` dari worker untuk mendapatkan layanan. Layanan SDK default-nya UI STA; thread salah mengembalikan RPC_E_WRONG_THREAD 0x8001010E. Jangan menghindari pemeriksaan dengan menghapus validasi thread, memblokir UI, memakai Wait/Result sinkron, atau mengambil pointer internal.

Event WinUI seperti Click dan Command mungkin tidak melalui adapter ABI SDK. Bungkus event handler async dengan Context.RunOnUiAsync dan tangani exception di dalamnya. Saat halaman ditutup, lepaskan handler, cabut observer, dan batalkan pekerjaan milik plugin. SDK tidak dapat membatalkan Task pihak ketiga secara paksa; buat pekerjaan merespons shutdown dan periksa apakah halaman sudah ditutup saat pekerjaan selesai.

## 3. Tiga mode UI yang didukung dan satu eksperimen

| ui.mode | UI yang diizinkan | Catatan |
|---|---|---|
| none | Jangan daftarkan navigasi atau view | Command dan setting boleh |
| programmatic | Buat kontrol built-in seperti Button / StackPanel | Tanpa capability xaml |
| loose | Kontrol programmatic, LoadXaml/ParseXaml | Perlu capability xaml; XAML loose tidak memakai x:Class atau event hasil kompilasi |
| compiled | WinUI runtime component + PRI komponen dengan XBF tertanam | C++ sudah diuji di PrototypeHost; terintegrasi pada host produksi tetapi belum diverifikasi; C# compiled belum diimplementasikan |

### Loose XAML (.xaml)

Ekstensi standar bukan berarti file dikompilasi: proyek C# menonaktifkan EnableDefaultPageItems dan memasukkannya sebagai None; proyek C++ memakai None, bukan Page. SDK 2.0 `LoadXaml` hanya menerima `.xaml`, bukan format lama `.hxaml`.

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Button x:Name="RunButton" Content="Run"/>
</StackPanel>
```

Taruh file di `staging/views/Main.xaml`, lalu panggil `Context.LoadXaml("views/Main.xaml")`. XamlReader.Load mengembalikan kontrol native yang diproyeksikan melintasi WinRT ABI sebagai UIElement. C# Native AOT dapat memangkas proyeksi untuk tipe target dinamis; beri anotasi pada metode yang melakukan cast dengan tipe target:

```csharp
[WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
[WinRT.DynamicWindowsRuntimeCast(typeof(Button))]
private PluginView CreateView()
{
    FrameworkElement root = (FrameworkElement)Context.LoadXaml("views/Main.xaml");
    Button button = (Button)root.FindName("RunButton");
    void Click(object sender, RoutedEventArgs e) => Context.Notify(NotificationKind.Success, "Run");
    button.Click += Click;
    return new(root, () => button.Click -= Click);
}
```

DynamicWindowsRuntimeCast adalah atribut CsWinRT yang mempertahankan metadata cast runtime class saat trimming; bukan pengganti cast C# biasa. Jangan suppress CsWinRT1034. x:Name/FindName bekerja pada namescope yang sama. XAML loose tidak dapat mengandalkan `Click="Handler"` hasil XAML compiler atau x:Bind.

### Binding / MVVM C# AOT

Binding membaca properti C# melalui ICustomPropertyProvider; berbeda dari x:Bind, Binding bukan kode hasil kompilasi. ViewModel C# AOT buatan sendiri harus partial dan diberi `[WinRT.GeneratedBindableCustomProperty]`. Implementasikan INotifyPropertyChanged untuk notifikasi properti. Implementasi ICommand juga sebaiknya partial agar CsWinRT menghasilkan ABI wrapper-nya. Jangan mengandalkan reflection untuk menemukan properti. `samples/CSharpAot/SampleViewModel.cs` dan `BindingPage.xaml` berisi contoh lengkap (Counter OneWay, Message TwoWay dengan UpdateSourceTrigger=PropertyChanged, command Increment/Save, dan cleanup). Pengeditan TwoWay hanya mengubah draft; Save menyimpan secara eksplisit.

```csharp
[WinRT.GeneratedBindableCustomProperty]
public sealed partial class Model : System.ComponentModel.INotifyPropertyChanged
{
    public event System.ComponentModel.PropertyChangedEventHandler? PropertyChanged;
    private string message = "";
    public string Message
    {
        get => message;
        set
        {
            if (message == value) return;
            message = value;
            PropertyChanged?.Invoke(this, new(nameof(Message)));
        }
    }
}
```

Saat `root.DataContext = model`, WinUI native mengakses Model melalui CCW (COM Callable Wrapper) sisi plugin; host tidak perlu mengetahui tipe CLR Model. Implementasi ini masih memerlukan verifikasi nyata lintas runtime AOT independen; dukungan semua Binding, converter, dan template belum dapat dijanjikan. UI berbasis event adalah baseline terpisah, bukan bukti Binding berhasil.

### Eksperimen XAML compiled

Page runtime-component C++ memakai IDL normal, x:Class, x:Bind, Connect/GetBindingConnector hasil compiler, dan InitializeComponent. XBF tertanam di PRI komponen; XBF tidak didistribusikan terpisah. Kedua host memakai PluginPriResources yang sama: ResourceManagerRequested menyambungkan MRT manager biasa, sedangkan ResourceNotFound mengarahkan resource komponen yang tidak ditemukan ke PRI-nya lalu mengembalikan EmbeddedData. PrototypeHost menggunakan AddOtherProvider hasil generate; host produksi mempertahankan pembuatan provider otomatis dan mengimplementasikan IXamlMetadataProvider secara eksplisit untuk menambah pencarian provider plugin. Page PRI C++, Click, dan Exercise ABI memiliki laporan sukses dari pengguna; build produksi, kedua konfigurasi release, dan seluruh perilaku resource masih perlu diverifikasi. Template compiled C# menggunakan routing PRI dan interface aktivasi WinRT yang sama; lihat [Panduan XAML](PluginSDK2-Xaml.md).

## 4. Referensi ABI C++/WinRT

Empat belas interface dan IID dari MIDL didefinisikan dalam HutaoPlugin.idl. Parameter publik menggunakan WinRT String/Guid/Boolean/Int32/UInt32/IInspectable, UIElement, atau tipe async WinRT. Jangan melewatkan std::string, pointer C++, .NET Task, GCHandle, atau alamat objek terkelola melintasi ABI.

| Interface | Metode/properti | Kegunaan |
|---|---|---|
| IHutaoPlugin | OnLoad/OnInstall/OnEnable/OnDisable/OnUninstall | Lifecycle instance entry |
| IPluginContext | PluginId/Name/Version, PackageDirectory/DataDirectory, AbiMajor/ApiMinor, Settings/Notifications/Dispatcher/Dialogs/Contributions/Ui, Log, GetService(Guid) | Context terbatas dari host |
| IPluginSettings | RegisterInt32/Boolean/String, GetInt32/Boolean/String, SetInt32/Boolean/StringAsync, ResetAsync, Subscribe | Setting; Set/Reset mengembalikan IAsyncAction |
| IPluginNotifications | Show(kind,message) | Notifikasi |
| IPluginDialogs | ShowMessageAsync(title,message,primary,secondary) | `IAsyncOperation<DialogResult>` |
| IPluginDispatcher | HasThreadAccess, InvokeAsync(IPluginAction) | Satu-satunya entry ABI worker → UI |
| IPluginAction | Invoke() | Callback sinkron terjadwal |
| IPluginContributions | RegisterCommand, RegisterNavigationItem, RegisterView | Mengembalikan IPluginRegistration |
| IPluginRegistration | Revoke() | Pencabutan idempotent di UI STA |
| IPluginViewFactory | CreateView(viewId) | Mengembalikan IPluginView |
| IPluginView | Element, OnClosing | UIElement nyata dan cleanup saat tutup |
| IPluginCommand | ExecuteAsync(commandId) | Mengembalikan IAsyncAction |
| IPluginSettingObserver | OnChanged(name) | Observer setting persisten |
| IPluginUi | LoadXaml(relativePath), ParseXaml(markup) | Loose XAML |

GetService hanya mengenali IID layanan yang diizinkan di atas; Guid tak dikenal mengembalikan null. Memperoleh layanan tidak melewati validasi capability dan fase. Jangan meng-query IServiceProvider, Window, ViewModel, IMessenger, database, atau interface game-injection aplikasi. WinRT QI (QueryInterface) bukan batas keamanan; host memvalidasi izin kembali saat pemanggilan.

```cpp
auto settings = context.Settings();
settings.RegisterInt32(L"Counter", 0, L"Clicks");
// active:
co_await settings.SetInt32Async(L"Counter", settings.GetInt32(L"Counter") + 1);
auto dispatcher = context.Dispatcher();
winrt::apartment_context ui;
co_await winrt::resume_background();
// action mengimplementasikan IPluginAction dan merupakan objek WinRT agile
co_await dispatcher.InvokeAsync(action);
co_await ui;
auto result = co_await context.Dialogs().ShowMessageAsync(L"Plugin", L"Done", L"OK", L"Cancel");
```

Contoh coroutine, IPluginAction, token registrasi, dan get_strong lengkap ada di `samples/CppCore/TestPlugin.cpp`. Pertahankan lifetime objek melintasi suspend coroutine. Worker tidak memakai Context. Callback dan Dispatcher harus mendukung IAgileObject (objek yang dapat dipakai lintas COM apartment) atau skema marshaling yang telah diverifikasi. Jangan memblokir UI sambil menunggu co_await.

## 5. Error dan batasan

- Empat belas IID inti tetap bersumber dari IDL. Interface bisnis baru bersumber dari C# Authoring, menggunakan IID stabil eksplisit, dan tidak boleh mengurutkan ulang interface yang sudah ada.
- Error HRESULT: argumen entry tidak valid, ABI mismatch, izin, thread, dan resource diubah menjadi exception bahasa oleh proyeksi hasil generate. Gunakan hresult_error / check_hresult di C++, exception dan Task di C#. Pertahankan pesan asli pada batas plugin dan event handler.
- Contribution: setiap plugin dapat mendaftarkan 16 view, 16 item navigasi, dan 64 command. ID lokal maksimal 64 karakter ASCII, diawali huruf/angka, berikutnya boleh ._-, dan case-insensitive. Judul 1–128 karakter; glyph navigasi satu Unicode scalar atau kosong.
- Residency modul: dalam satu proses, satu ID hanya boleh merujuk versi, path, dan hash yang sama. Disable mencabut contribution, bukan unload DLL. Modul yang gagal dikarantina sampai proses berikutnya dimulai. Kode native bukan sandbox keamanan.
- Source of truth: HutaoPlugin.idl, HutaoPlugin.hpp, dan facade C# SDK. Dokumen ini tidak menambahkan layanan host yang belum diimplementasikan.
