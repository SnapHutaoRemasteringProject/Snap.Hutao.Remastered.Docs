# Migrasi dari Plugin SDK 1.0 ke 2.0

Jika Anda memiliki plugin `.hutao` lama, **jangan hanya mengubah versi manifest dan jangan memasukkan DLL managed lama ke paket baru.** Buat proyek dari template baru, lalu migrasikan logika bisnis dan resource. SDK baru mempertahankan kemampuan plugin untuk lifecycle, setting, notifikasi, navigasi, view, command, dan deklarasi DLL game. Yang berubah adalah batas pemanggilan antara host dan plugin.

Baseline versi lama: [TestPlugin 2.0.2](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/2.0.2/src/Snap.Hutao.Plugin.SDK/TestPlugin). Kode v1 di bawah berasal dari contoh tersebut atau contoh ringkas yang disebutkan; tidak diasumsikan kode lama memakai XAML compiled.

## 1. Apa yang perlu ditulis ulang?

| Perilaku v1 | Migrasi v2 | Status saat ini |
|---|---|---|
| DLL C# biasa + AssemblyLoadContext | DLL shared C# Native AOT atau DLL C++/WinRT | Entry native sudah dibuat; DLL managed lama tidak kompatibel |
| Atribut PluginMain / HutaoPlugin | Export HutaoPluginCreate + SDK HutaoPlugin | Diimplementasikan |
| Referensi csproj aplikasi / IServiceProvider | SDK NuGet + layanan WinRT tetap | Layanan publik sudah dibuat; layanan internal sembarang tidak diekspos |
| OnLoad/Install/Enable/Disable/Uninstall | Callback lifecycle dengan nama sama | Diimplementasikan; urutan callback lebih ketat |
| Reflection untuk menemukan MainView dan menyisipkan NavigationViewItem | RegisterView + RegisterNavigationItem | Navigasi produksi terintegrasi; regresi Windows menunggu |
| PluginScopedPage + .hxaml + XamlReader.Load | PluginView + LoadXaml / ParseXaml | Perilaku setara sudah diimplementasikan |
| Binding, ViewModel, ICommand | ViewModel milik plugin + metadata properti hasil generate AOT | Contoh pengujian lengkap; regresi AOT menunggu |
| Setting int/bool/string | Context.Settings.Register + `PluginSetting<T>` | Penyimpanan kompatibel untuk ID, nama, dan tipe yang sama |
| IMessenger / InfoBarMessage | Context.Notify | Diimplementasikan |
| ITaskContext | CaptureDispatcher + InvokeAsync / RunOnUiAsync | Diimplementasikan; regresi await berulang menunggu |
| Direktori inject/ | gameLibraries manifest eksplisit dan capability game-libraries | Jalur peluncuran Island yang ada dipulihkan; kompatibilitas game aktual belum diverifikasi |
| Harmony, private field, API host sembarang | Gunakan API publik; rancang kontrak terpisah jika capability bisnis belum ada | Tidak ada pengganti umum; tidak kompatibel |
| Skrip pengguna (kompilasi C# dinamis) | Tulis ulang fitur yang diperlukan sebagai plugin native | Runtime skrip lama tidak dipulihkan |
| Unload ALC atau mengganti DLL | Disable secara logis; restart proses sebelum mengganti | Hot-unload tidak didukung |
| GenerateHutaoPlugin | VS Build/Native AOT Publish + Pack-Plugin.ps1: staging→pack→verify | Skrip tersedia; verifikasi lokal menunggu |
| .xaml compiled / x:Bind | XAML compiled C++ atau C# + PRI dengan XBF tertanam | Sudah diuji di PrototypeHost untuk C++; jalur C# dan host produksi menunggu verifikasi Windows |

“Diimplementasikan” hanya berarti ada jalur kode, bukan bahwa semua kombinasi Windows/AOT sudah lulus.

## 2. Migrasi file proyek

Contoh v1 memiliki item proyek berikut:

```xml
<GenerateHutaoPlugin>true</GenerateHutaoPlugin>
<PackageReference Include="Snap.Hutao.Plugin.SDK" Version="1.0.0" />
<EmbeddedResource Include="TestPluginPage.hxaml">
  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
</EmbeddedResource>
<ProjectReference Include="..\..\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj" />
```

Hapus GenerateHutaoPlugin, referensi SDK lama, dan ProjectReference ke aplikasi. Salin `templates/CSharpPlugin` yang baru, lalu ubah nama proyek, ID plugin, dan manifest. Properti penting pada proyek baru (konfigurasi lengkap ada di template):

```xml
<PropertyGroup>
  <TargetFramework>net11.0-windows10.0.26100.0</TargetFramework>
  <OutputType>Library</OutputType>
  <RuntimeIdentifier>win-x64</RuntimeIdentifier>
  <PublishAot>true</PublishAot>
  <NativeLib>Shared</NativeLib>
  <SelfContained>true</SelfContained>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="Snap.Hutao.Plugin.SDK" Version="2.0.0-preview.1" />
  <PackageReference Include="Microsoft.Windows.CsWinRT" Version="2.3.1" />
  <PackageReference Include="Microsoft.WindowsAppSDK" Version="2.6.6-experimental" />
</ItemGroup>
```

**Plugin C# wajib memakai Native AOT Publish.** Walaupun host tidak memakai AOT dan proyek C# menyetel PublishAot=true, DLL IL dari `dotnet build` biasa tetap tidak bisa diinstal. Publish biasa dengan PublishAot=false juga tidak didukung. Host memakai loader DLL native Windows dan export HutaoPluginCreate; host tidak lagi memakai AssemblyLoadContext untuk memuat assembly CLR. SDK tidak mengompilasi DLL managed menjadi kode native saat runtime.

Plugin C++ tidak memerlukan Native AOT karena compiler dan linker sudah menghasilkan kode native. Gunakan template CppPlugin dan Contracts.winmd yang sama.

## 3. Migrasi lifecycle dan setting

TestPlugin.OnLoad v1:

```csharp
pluginService = context.ServiceProvider.GetRequiredService<IPluginService>();
Counter = new PluginSetting<int>(pluginService, nameof(Counter), 0);
Counter.Register(Manifest.Id, "Counter setting for Test Plugin");
messenger.Send(InfoBarMessage.Success("Hello Test Plugin"));
```

v2 (field instance plugin, bukan tipe host static):

```csharp
private PluginSetting<int> counter = null!;
private PluginSetting<string> message = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Counter setting");
    message = context.Settings.Register("Message", "Default Message", "Message setting");
    context.Notify(NotificationKind.Success, "Hello Test Plugin");
}
```

Tunggu sampai perubahan benar-benar disimpan:

```csharp
await counter.SetValueAsync(counter.Value + 1);
await message.SetValueAsync("New message");
await counter.ResetAsync();
```

Daftarkan nilai default di OnLoad; baca/tulis setting saat status active. Untuk migrasi file privat di OnInstall, pakai Context.DataDirectory dan pastikan operasinya idempotent. Pertahankan ID manifest, nama dan tipe setting agar JSON lama dapat dibaca; jangan mereset semua nilai secara paksa saat install.

## 4. Navigasi: tidak perlu mencari window utama atau Harmony

Contoh v1 memanggil SetupPage di OnEnable, memakai reflection untuk menemukan MainView, menelusuri VisualTree, lalu menjalankan:

```csharp
navigationView!.MenuItems.Add(testPluginItem);
```

Saat diklik, Frame.Content diganti langsung; patch Harmony menambahkan item itu kembali saat window dibuat ulang.

Di v2, daftarkan view dan item navigasi di OnEnable (entry point dan file proyek lengkap yang dapat dikompilasi ada di [Getting Started](PluginSDK2-GettingStarted.md)):

```csharp
public override void OnEnable()
{
    Context.RegisterView("counter", CreateCounterView);
    Context.RegisterNavigationItem("counter-nav", "Counter", "\uE74C", "counter");
}

private PluginView CreateCounterView()
{
    Button button = new() { Content = "Show counter" };
    void Click(object sender, RoutedEventArgs args)
    {
        Context.Notify(NotificationKind.Information, $"Counter: {counter.Value}");
    }
    button.Click += Click;
    return new(button, () => button.Click -= Click);
}
```

Capability manifest harus berisi navigation dan notifications; gunakan `ui.mode: programmatic` (atau gunakan loose dan tambahkan xaml jika memanggil LoadXaml). ID pertama, counter, adalah ID view factory; counter-nav adalah ID item menu; parameter terakhir counter merujuk ke view. Beberapa item navigasi dapat merujuk view berbeda; ID unik di masing-masing plugin. Glyph adalah karakter ikon font, bukan path gambar.

Setelah berhasil di-enable pada aplikasi produksi, PluginService.Navigation membaca contribution dari sesi active dan ServiceRecipientNavigationViewBehavior.RefreshPluginNavigation membuat NavigationViewItem nyata di MenuItems aplikasi. Saat diklik, PluginHostPage menampung UIElement hasil CreateView. Plugin tidak perlu—dan tidak bisa—mendapatkan instance MainView. Saat disable, contribution dicabut dan item menu dihapus; saat window dibuat kembali, service membuat ulang item tersebut. Registrasi saat ini hanya boleh di OnLoad / OnEnable; plugin tidak boleh memodifikasi menu host langsung kapan saja. Perilaku navigasi baru tetap perlu diuji pada host sebenarnya.

Implementasi setara C++ (di class yang mengimplementasikan IHutaoPlugin dan IPluginViewFactory):

```cpp
void OnEnable()
{
    auto contributions = context.Contributions();
    viewRegistration = contributions.RegisterView(L"counter", get_strong().as<IPluginViewFactory>());
    navigationRegistration = contributions.RegisterNavigationItem(
        L"counter-nav", L"Counter", L"\uE74C", L"counter");
}
```

Lihat [template C++ lengkap](../src/Snap.Hutao.Plugin.SDK/templates/CppPlugin/MyPlugin.cpp), termasuk CreateView, IPluginView, OnClosing, dan Revoke. Facade C# menyimpan token registrasi otomatis; C++ harus menyimpan dan mencabutnya sendiri.

## 5. UI, XAML, dan ViewModel

Inti dari v1 `TestPluginPage.hxaml.cs`:

```csharp
public TestPluginPage(HutaoPlugin plugin) : base(plugin)
{
    LoadXamlManually("TestPluginPage.hxaml");
}
```

PluginScopedPage.LoadXamlManually lama terlebih dahulu membaca EmbeddedResource memakai Assembly.GetManifestResourceStream, lalu jika tidak ada mencoba file di sebelah Assembly.Location; setelah itu memanggil XamlReader.Load(string) dan menetapkan hasilnya ke Page.Content. Ini bukan InitializeComponent hasil XAML compiler dan tidak memakai XBF/PRI milik plugin sendiri.

Di v2, gunakan ekstensi `.xaml` standar, masukkan file sebagai None bukan Page, letakkan di staging/views/, lalu panggil:

```csharp
[WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
private PluginView CreateCounterView()
{
    FrameworkElement root = (FrameworkElement)Context.LoadXaml("views/Counter.xaml");
    CounterViewModel model = new(counter);
    root.DataContext = model;
    return new(root, () =>
    {
        root.DataContext = null;
        model.Dispose();
    });
}
```

CounterViewModel adalah tipe milik Anda sendiri, bukan turunan base ViewModel aplikasi. Implementasi bindable minimal (untuk `TextBlock Text="{Binding Counter}"`):

```csharp
[WinRT.GeneratedBindableCustomProperty]
public sealed partial class CounterViewModel : System.ComponentModel.INotifyPropertyChanged, IDisposable
{
    private readonly PluginSetting<int> counter;
    private readonly IDisposable subscription;
    public CounterViewModel(PluginSetting<int> counter)
    {
        this.counter = counter;
        subscription = counter.Subscribe(() => PropertyChanged?.Invoke(this, new(nameof(Counter))));
    }
    public int Counter => counter.Value;
    public event System.ComponentModel.PropertyChangedEventHandler? PropertyChanged;
    public void Dispose() => subscription.Dispose();
}
```

Salin `samples/CSharpAot/SampleViewModel.cs` dan BindingPage.xaml untuk mempelajari OneWay, TwoWay, ICommand, INotifyPropertyChanged, dan GeneratedBindableCustomProperty. Kode lengkap dan tata letak resource ada di [Panduan XAML](PluginSDK2-Xaml.md). Jangan menganggap kontrol internal host, markup extension, atau Binding berbasis reflection pada XAML lama sebagai API publik.

## 6. Command, notifikasi, dan threading

Ganti IMessenger/InfoBarMessage v1 dengan Context.Notify; jangan mengambil IMessenger host. Daftarkan command yang bisa dijalankan dari plugin manager dan PrototypeHost:

```csharp
public override void OnEnable()
{
    Context.RegisterCommand("increment", "Increment counter", async () =>
    {
        await counter.SetValueAsync(counter.Value + 1);
        Context.Notify(NotificationKind.Success, "Counter updated");
    });
}
```

Tambahkan commands, settings, dan notifications ke capability manifest. Command async dijalankan melalui SDK adapter. Untuk callback UI Click biasa, panggil `Context.RunOnUiAsync(Func<Task>)` secara eksplisit, bukan ITaskContext host. Sebelum memulai pekerjaan background, tangkap dispatcher di UI; di worker proses data biasa saja dan gunakan dispatcher.InvokeAsync untuk kembali ke UI. Lihat API dan Engineering Notes E14.

## 7. Ekstensi DLL game yang ada

Di v1, [GameIslandInterop](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/2.0.2/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Game/Island/GameIslandInterop.cs) menelusuri DLL di direktori inject/ plugin enabled. Titik ekstensi host ini dipulihkan di v2, tetapi host tidak lagi menjalankan sembarang file yang kebetulan muncul di sana: paket harus secara eksplisit mendeklarasikan gameLibraries dan capability game-libraries. Pengguna dapat melihat permintaan spesifik di dialog trust. Validasi paket, sesi active, dan pemeriksaan integritas ditangani host; plugin tidak perlu memanggil API kendali proses Windows sendiri.

Untuk ekstensi game yang sudah ada, ikuti format deklarasi di [Format Paket](PluginSDK2-Packages.md), pertahankan komponen pihak ketiga yang boleh didistribusikan, lalu buat ulang paket v2. Entry plugin native v2 yang valid tetap wajib; plugin managed murni versi lama tidak bisa langsung digunakan ulang. Ini hanya mencakup jalur peluncuran game baru Island yang sudah ada; peluncuran biasa, game yang telah berjalan, dan Resume di luar cakupan. PrototypeHost tidak meluncurkan game atau menjalankan contribution ini. Periksa secara terpisah legalitas komponen pihak ketiga, aturan game, kompatibilitas anti-cheat, keamanan akun, dan lokasi file konfigurasi. ReShade belum diverifikasi.

## 8. Membuat paket baru, memasang, dan memverifikasi

Ikuti [Getting Started](PluginSDK2-GettingStarted.md) untuk membuat atau mendapatkan distribusi SDK. Setelah VS Build/Publish, jalankan Pack-Plugin.ps1 dari template dan periksa output `.hutao`. Di aplikasi produksi, uninstall plugin lama (pertahankan data `Plugins/<id>`), kemudian instal paket baru dengan ID sama dan konfirmasikan sumber serta hash-nya. Uji berurutan: enable, item navigasi terlihat, view terbuka, command berjalan, setting baca/tulis, disable, enable lagi, restart, uninstall. Jika ada ekstensi game, uji kompatibilitasnya hanya pada lingkungan terkontrol yang diizinkan; validasi paket yang sukses tidak membuktikan game akan berjalan normal.

Jangan mengubah file instalasi aplikasi, memulihkan Harmony/ALC, menggunakan objek internal yang tidak dipublikasikan, atau melewati mekanisme keamanan game. Jika interface bisnis yang diperlukan belum ada, kirim reproduksi minimal dan layanan publik yang diharapkan alih-alih bergantung pada implementasi internal.
