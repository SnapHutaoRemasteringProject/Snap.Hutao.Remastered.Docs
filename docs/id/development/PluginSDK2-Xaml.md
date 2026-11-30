# Panduan Pengembangan Plugin XAML: Loose XAML, Binding, XBF, dan PRI

## 1. Pilih mode build halaman

| Tujuan | Mode | Isi paket |
|---|---|---|
| Membuat kontrol dengan kode atau menyelidiki masalah resource | `programmatic` | DLL native |
| Memakai `x:Class`, `x:Bind`, atau event XAML di C# atau C++ | `compiled` | DLL native + PRI bernama sama yang berisi XBF tertanam |
| Memelihara halaman v2 yang sudah memakai parsing runtime | `loose` | DLL native + teks `.xaml` di dalam paket |

### Halaman compiled C#

Mulai dari template proyek C# SDK. Buka halaman default dan verifikasi notifikasi klik sebelum menambahkan halaman sendiri. Aplikasi biasa dan plugin memakai compiler XAML WinUI yang sama. Karena plugin berjalan di instance aplikasi WinUI Hutao yang sudah ada, proyek menghasilkan DLL dan host mengelola window serta thread.

#### 1. Tambahkan halaman ke kompilasi

Misalnya `RootNamespace` proyek adalah `Example.MyPlugin`. Deklarasikan tipe halaman dan tombol di `PluginPage.xaml`:

```xml
<Page x:Class="Example.MyPlugin.PluginPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel Spacing="8">
        <TextBlock Text="{x:Bind Title}" />
        <Button x:Name="ClickButton" Content="Kirim notifikasi" />
    </StackPanel>
</Page>
```

`<Page Include="PluginPage.xaml" />` di file proyek menyerahkannya ke compiler XAML. Dengan `x:Class`, compiler membuat partial class bernama sama yang menyediakan InitializeComponent, kode akses x:Bind, dan field ClickButton. Tambahkan partial class sendiri di namespace yang sama:

```csharp
using Microsoft.UI.Xaml.Controls;

namespace Example.MyPlugin;

public sealed partial class PluginPage : Page
{
    public PluginPage() => InitializeComponent();

    public string Title => "My Plugin";

    internal Button ActionButton => ClickButton;
}
```

Di sini `x:Bind Title` membaca properti halaman satu kali secara default. Jika nilainya berubah saat runtime, set `Mode=OneWay` bila perlu dan sediakan notifikasi perubahan properti. `{Binding ...}` tradisional mencari properti berdasarkan nama lewat `DataContext`. Di Native AOT, source Binding custom memerlukan `[WinRT.GeneratedBindableCustomProperty]` dan `partial` agar CsWinRT menghasilkan lookup properti untuk XAML saat kompilasi. Keduanya dapat dipakai pada satu halaman; `samples/CSharpAot/BindingPage.xaml` menunjukkan cara kedua.

#### 2. Daftarkan halaman dan hubungkan lifecycle

Template mendaftarkan view factory di OnEnable, lalu mengarahkan item navigasi ke sana. Setiap kali halaman dibuka, factory dipanggil untuk membuat control tree baru. Kode inti `Plugin.cs`:

```csharp
private PluginView CreateView()
{
    PluginPage page = new();

    void Click(object sender, RoutedEventArgs args)
    {
        Context.Notify(NotificationKind.Success, "Hello from plugin");
    }

    page.ActionButton.Click += Click;
    return new(page, () => page.ActionButton.Click -= Click);
}
```

InitializeComponent memuat resource halaman saat konstruksi. Host memanggil callback cleanup PluginView setelah menutup halaman. Untuk halaman kedua, tambahkan item `Page` lain dan daftarkan view key berbeda. Halaman dalam plugin yang sama berbagi PRI dan metadata provider.

#### 3. Periksa nama metadata dan kompilasi dua tahap

Template menyetel `XamlProjectName=Plugin`, sehingga nama tipe lengkap provider hasil generate WinUI adalah `Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider`. Provider ini mengimplementasikan IXamlMetadataProvider dan memberikan nama tipe XAML, properti, serta perilaku aktivasi kepada host. Cantumkan nama lengkap ini di `ui.metadataProvider` pada `manifest.template.json` dan pertahankan `ui.mode=compiled`. Saat mengganti namespace, ubah juga x:Class halaman, file C#, dan manifest. Template Visual Studio akan mengganti lokasi tersebut.

Plugin memiliki dua native export. Host pertama-tama memperoleh instance plugin melalui HutaoPluginCreate; UI compiled kemudian memakai DllGetActivationFactory untuk mendapatkan metadata provider tersebut. `XamlExports.cs` template meneruskan panggilan ke tipe hasil generate WinUI melalui `PluginXamlExport.GetActivationFactory<T>` di SDK. Awalnya proyek mengeluarkan file ini dari compile item default; target SDK `CompiledPluginXaml.targets` memasukkannya setelah MarkupCompilePass2. Pass pertama membuat metadata terkelola untuk dibaca compiler XAML; pass kedua melengkapi kode hasil generate final. Export dikompilasi setelah pass kedua dan merujuk provider final.

#### 4. Publish, periksa resource, lalu buka halaman

Gunakan konfigurasi template `NativeAot` di Developer PowerShell:

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
dumpbin /exports .\publish\MyPlugin.dll
makepri dump /if .\publish\MyPlugin.pri /of .\plugin-pri.xml /dt detailed /o
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

`DisableEmbeddedXbf=false` menempatkan XBF hasil generate sebagai data biner dalam PRI (Package Resource Index). Di `plugin-pri.xml`, cari `EmbeddedData` untuk `Files/MyPlugin/PluginPage.xbf`. XBF adalah data halaman hasil kompilasi. Paket menyimpan `bin/x64/MyPlugin.dll` dan `bin/x64/MyPlugin.pri`; host memuat DLL dan mengarahkan lookup resource komponen tersebut ke PRI-nya.

Buka `artifacts/MyPlugin.hutao` di PrototypeHost dan periksa pemuatan halaman, judul, serta klik tombol. Ulangi instalasi, enable, dan pembukaan halaman di host produksi biasa maupun Native AOT. Jika pemuatan gagal, pertama periksa nama DLL/PRI di paket sama, lalu bandingkan tipe provider lengkap pada manifest dengan `XamlTypeInfo.g.cs` hasil generate, terakhir pastikan XBF pada PRI benar-benar EmbeddedData.

## 2. Memelihara plugin v2 yang memakai loose XAML

Loose dan compiled XAML sekarang sama-sama memakai ekstensi standar `.xaml`. Apakah file dikompilasi ditentukan tipe item proyek (Build Action), bukan ekstensi file. Template C# menonaktifkan item Page default; pastikan Build Action XAML loose adalah None. Proyek C++ Core menandai CoreView.xaml sebagai None; hanya PluginPage.xaml dalam CppCompiled yang menjadi Page. Loose XAML tidak menghasilkan XBF, koneksi code-behind, atau PRI sendiri; XAML compiled diproses oleh compiler XAML. SDK 2.0 tidak kompatibel dengan file `.hxaml` lama. Saat migrasi, ganti namanya menjadi `.xaml` dan selaraskan item proyek, path paket, serta argumen LoadXaml.

```xml
<!-- C#: jangan kompilasi resource teks sebagai Page -->
<PropertyGroup>
  <EnableDefaultPageItems>false</EnableDefaultPageItems>
</PropertyGroup>
<ItemGroup>
  <Page Remove="resources\views\Main.xaml" />
  <None Update="resources\views\Main.xaml" />
</ItemGroup>
```

```xml
<!-- C++: deklarasikan terpisah pada tiap proyek -->
<None Include="CoreView.xaml" />
<!-- Hanya ada pada proyek CppCompiled: -->
<Page Include="PluginPage.xaml" />
```

Salin resource ke staging sebelum pack: mode loose menyalin source `.xaml`; mode compiled menyalin PRI komponen yang berisi XBF (bukan `.xbf` mandiri). Jangan memasukkan satu file sebagai None sekaligus Page.

Contoh berikut untuk proyek v2 yang sudah memakai `ui.mode=loose` dan mendeklarasikan capability `xaml`. Buat `resources/views/Main.xaml`:

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Spacing="8">
    <TextBlock x:Name="CountText" Text="0" />
    <Button x:Name="IncrementButton" Content="Increment" />
</StackPanel>
```

Pertahankan Exports template, lalu ganti class MyPlugin dengan implementasi berikut. Using yang diperlukan:

```csharp
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Snap.Hutao.Plugin.Contracts;
using Snap.Hutao.Plugin.SDK;
```

```csharp
public sealed class MyPlugin : HutaoPlugin
{
    private PluginSetting<int> counter = null!;

    public override void OnLoad(PluginContext context)
    {
        counter = context.Settings.Register("Counter", 0, "Click count");
    }

    public override void OnEnable()
    {
        Context.RegisterView("main", CreateView);
        Context.RegisterNavigationItem("main-nav", "My Counter", "\uE74C", "main");
    }

    [WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
    [WinRT.DynamicWindowsRuntimeCast(typeof(TextBlock))]
    [WinRT.DynamicWindowsRuntimeCast(typeof(Button))]
    private PluginView CreateView()
    {
        FrameworkElement root = (FrameworkElement)Context.LoadXaml("resources/views/Main.xaml");
        TextBlock count = (TextBlock)root.FindName("CountText");
        Button button = (Button)root.FindName("IncrementButton");
        bool closed = false;
        bool busy = false;

        void Refresh() => count.Text = counter.Value.ToString();
        Refresh();
        IDisposable subscription = counter.Subscribe(Refresh);

        async void Increment(object sender, RoutedEventArgs args)
        {
            try
            {
                await Context.RunOnUiAsync(async () =>
                {
                    if (closed || busy) return;
                    busy = true;
                    try { await counter.SetValueAsync(counter.Value + 1); }
                    finally { busy = false; }
                });
            }
            catch (Exception error) { System.Diagnostics.Debug.WriteLine(error); }
        }

        button.Click += Increment;
        return new(root, () =>
        {
            closed = true;
            button.Click -= Increment;
            subscription.Dispose();
        });
    }
}
```

Ubah manifest menjadi:

```json
"ui": { "mode": "loose" },
"capabilities": ["navigation", "settings", "xaml"]
```

Disarankan meletakkan Main.xaml langsung di `resources/views/Main.xaml` dalam proyek template. Pack-Plugin.ps1 menyalin seluruh direktori resources ke staging dengan mempertahankan path tersebut; skrip tidak perlu diedit. Perintah staging manual yang setara (jangan menambahkan file setelah pack):

```powershell
New-Item -ItemType Directory -Force (Join-Path $stage 'resources\views') | Out-Null
Copy-Item -LiteralPath (Join-Path $root 'resources\views\Main.xaml') -Destination (Join-Path $stage 'resources\views\Main.xaml')
```

File akhir di paket: `manifest.json`, `bin/x64/MyPlugin.dll`, dan `resources/views/Main.xaml`. Nama file harus sama dengan argumen LoadXaml. Setiap pembukaan view membuat control tree baru; saat ditutup, handler event dan langganan setting dicabut.

Implementasi LoadXaml pada host: periksa capability xaml, status active, dan mode loose → selesaikan path relatif manifest di dalam PackageDirectory → baca teks → XamlReader.Load → kembalikan UIElement. Implementasi ini tidak memanggil GetManifestResourceStream milik assembly plugin dan tidak menjalankan kode hasil generate compiler XAML. Jangan memakai x:Class, x:Bind, atau `Click="Increment"`; hubungkan event secara eksplisit di C# atau C++. DynamicWindowsRuntimeCast mempertahankan dukungan cast runtime class WinRT untuk AOT; atribut ini tidak menghasilkan properti bindable.

## 3. Memakai Binding yang sebenarnya

Saat perlu memisahkan kontrol dari status bisnis, gunakan ViewModel milik plugin. Referensi lengkap:

- [SampleViewModel.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs)
- [BindingPage.xaml](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)
- CreateBindingView() di [TestPlugin.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/TestPlugin.cs)

XAML:

```xml
<TextBlock Text="{Binding Counter, Mode=OneWay}" />
<TextBox Text="{Binding Message, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
<Button Content="Save message" Command="{Binding SaveCommand}" />
```

Gunakan `[WinRT.GeneratedBindableCustomProperty]` + partial pada model untuk membuat properti yang dapat diakses WinRT, INotifyPropertyChanged untuk pemberitahuan perubahan, dan ICommand untuk aksi tombol. Set `root.DataContext=model`; OnClosing mengosongkan DataContext lalu memanggil Dispose. Berbeda dari Binding JIT v1 biasa, Native AOT tidak boleh bergantung pada reflection runtime untuk menemukan properti CLR sembarang. Observer setting memicu PropertyChanged setelah persistensi selesai; draft TwoWay disimpan oleh SaveCommand. Contoh ini tetap perlu diverifikasi pada host AOT × plugin AOT sungguhan.

## 4. Mengapa path relatif di XAML bisa gagal?

Bedakan tiga jenis path berikut:

| Path | Resolver |
|---|---|
| Context.LoadXaml("resources/views/Main.xaml") | Host SDK memakai path manifest workspace plugin |
| ms-appx:///Assets/Logo.png | Resolver resource paket/aplikasi WinUI; default-nya resource host |
| ms-resource:///Resources/Title atau x:Uid | MRT Core (resource manager); bergantung pada pemetaan resource/PRI |

Memetakan DLL plugin ke proses host dengan LoadLibrary tidak mengubah root resource aplikasi WinUI menjadi direktori di samping DLL tersebut. `XamlReader.Load(string)` juga tidak otomatis membuat root privat plugin bagi URI Source relatif berdasarkan lokasi file `.xaml` di disk. Jangan memakai direktori instalasi host sebagai workspace plugin.

Untuk gambar biasa, baca secara eksplisit file yang didistribusikan dalam paket plugin. Contoh membuat bitmap dari C# pada thread UI:

```csharp
using Windows.Storage;
using Microsoft.UI.Xaml.Media.Imaging;

string path = Path.Combine(Context.PackageDirectory, "assets", "logo.png");
StorageFile file = await StorageFile.GetFileFromPathAsync(path);
using var stream = await file.OpenAsync(FileAccessMode.Read);
BitmapImage bitmap = new();
await bitmap.SetSourceAsync(stream);
// Tetapkan ke Image.Source milik Anda
image.Source = bitmap;
```

File wajib ada di staging/assets/logo.png dan tidak boleh diubah setelah packing. Contoh ini membaca resource terpaket milik plugin; contoh ini tidak menambah ABI SDK. Batasi path string dinamis ke root resource plugin untuk mencegah path traversal; tulis data pengguna ke DataDirectory. Jangan menganggap ResourceDictionary.Source, x:Uid, atau custom control bersarang di XAML otomatis didukung.

## 5. Apa yang dilakukan eksperimen XAML compiled C++ saat ini?

Lihat source nyata [TestPlugin.Native](../src/Snap.Hutao.Plugin.SDK/samples/CppCompiled). Proyek tersebut adalah WinUI Runtime Component, bukan Application mandiri. Isinya PluginPage.idl, PluginPage.xaml, serta PluginPage.xaml.h/.cpp. IDL mendefinisikan runtime class; x:Class di XAML menghubungkannya ke kode hasil generate:

```xml
<Page x:Class="TestPlugin.Native.PluginPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel>
        <TextBlock Text="{x:Bind TitleText, Mode=OneTime}" />
        <Button x:Name="ClickButton" Content="Click" Click="OnClick" />
        <TextBlock x:Name="StatusText" />
    </StackPanel>
</Page>
```

Compiler XAML menghasilkan `.g.h`/`.g.cpp`, kode koneksi seperti Connect/GetBindingConnector, dan PluginPage.xbf. InitializeComponent default memakai URI logis seperti `ms-appx:///TestPlugin.Native/PluginPage.xaml`. Kegagalan lookup resource host sebelumnya menghasilkan 0x80004005 Cannot locate resource, lalu XamlParseException. Mengganti UserControl menjadi Page saja tidak menyelesaikan masalah.

Eksperimen Debug lama memuat XBF mandiri melalui URI absolut dan membuktikan jalur dasar Page eksternal/Metadata Provider. Deployment baru menghapus cara tersebut. Proyek komponen menetapkan properti berikut sambil mempertahankan proses kompilasi WinUI normal:

```xml
<EnablePriGenTooling>true</EnablePriGenTooling>
<AppxGeneratePriEnabled>true</AppxGeneratePriEnabled>
<DisableEmbeddedXbf>false</DisableEmbeddedXbf>
```

Developer plugin tidak perlu membuat URI absolut ke workspace plugin. Contoh C++ mempertahankan inisialisasi tertunda hanya agar context plugin dapat diatur sebelum memanggil metode native hasil generate compiler:

```cpp
void PluginPage::InitializeComponent()
{
    // Tunda pemanggilan make_self awal sampai context plugin tersedia.
}

void PluginPage::InitializePluginView(IPluginContext const& context)
{
    if (_contentLoaded) throw winrt::hresult_illegal_method_call();
    m_context = context;
    PluginPageT<PluginPage>::InitializeComponent();
}
```

Metode hasil generate tetap memakai URI `ms-appx:///TestPlugin.Native/PluginPage.xaml` semula serta kode Connect, GetBindingConnector, dan x:Bind. Tidak perlu menulis URI LoadComponent manual; PluginXaml.hpp lama sudah dihapus.

### Bagaimana host mengenali PRI?

DLL native, Metadata Provider, dan PRI menyelesaikan masalah berbeda. Sebelum InitializeComponent, PrototypeHost berlangganan Application.ResourceManagerRequested di constructor App dan memberikan MRT Core ResourceManager biasa kepada WinUI:

```csharp
ResourceManagerRequested += (_, args) =>
{
    pluginResources ??= new PluginPriResources();
    args.CustomResourceManager = pluginResources.Manager;
};
```

PluginPriResources berlangganan ResourceNotFound pada ResourceManager yang sebenarnya. Resource host normal tetap memakai PRI yang sudah ada. Hanya ketika lookup host gagal dan nama resource milik komponen plugin terdaftar, resource dicari pada PRI komponen tersebut. Registrasi dilakukan setelah paket yang disetujui dimuat dan sebelum OnLoad (bersamaan dengan registrasi Metadata Provider). Logika intinya:

```csharp
ResourceContext context = component.Manager.CreateResourceContext();
// Implementasi aktual menyalin nilai qualifier dari context host.
ResourceCandidate? candidate = component.Manager.MainResourceMap.TryGetValue(key, context);
if (candidate?.Kind == ResourceCandidateKind.EmbeddedData)
    args.SetResolvedCandidate(candidate);
```

Source lengkap: [PluginPriResources.cs](../src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin/PluginPriResources.cs). MRT Context dimiliki Manager yang membuatnya, jadi jangan berikan context host langsung ke PRI lain; salin qualifier seperti bahasa, skala, dan tema. Routing komponen memakai nama file DLL tanpa `.dll` sebagai prefix resource unik. Contohnya TestPlugin.Native.dll cocok dengan `Files/TestPlugin.Native/...`; PRI komponen dapat memakai prefix tersebut atau path relatif terhadap root komponen. Prefix URI hasil compiler harus cocok dengan nama DLL dan tidak boleh bentrok dengan host/komponen lain. Lookup host diprioritaskan; resource yang ada tidak ditimpa. FilePath candidate tidak ditangani, XBF sementara tidak ditulis, dan PRI host tidak diubah. Pemetaan resource bertahan sampai proses keluar bersama DLL yang resident.

Metadata Provider tetap wajib: manifest memakai `ui.mode=compiled` dan `metadataProvider=TestPlugin.Native.XamlMetaDataProvider`; kedua host mendapatkan provider melalui DllGetActivationFactory. PrototypeHost tetap memakai App.AddOtherProvider yang sudah diverifikasi. Aplikasi produksi tidak dapat menonaktifkan registrasi otomatis library kontrol yang sudah ada, sehingga App.PluginXaml.cs mengimplementasikan IXamlMetadataProvider secara eksplisit: pertama memeriksa provider host lengkap hasil compiler, lalu provider plugin. PreConstruct berlangganan ResourceManagerRequested sebelum constructor hasil source generator memanggil InitializeComponent. Keduanya memakai PluginPriResources yang sama tanpa mengubah PRI host. Proyek compiled C# memakai export dan routing PRI host yang sama. Build produksi biasa/AOT serta jalur C# baru masih menunggu verifikasi Windows.

## 6. PRI dan XBF: deployment serta verifikasi

XBF adalah data halaman biner runtime yang sebenarnya. PRI dapat memuat data (EmbeddedData) atau path file (FilePath). `DisableEmbeddedXbf=false` mengizinkan data XBF ditanam di PRI; **ini tidak berarti direktori build berhenti menghasilkan file `.xbf`**. `.xbf` mandiri dapat ada sebagai file intermediate toolchain, tetapi bukan file deployment paket compiled SDK 2.0.

Contoh struktur paket:

```text
TestPlugin.Native.hutao
  manifest.json
  bin/x64/
    TestPlugin.Native.dll
    TestPlugin.Native.pri
```

PRI harus berada di sebelah DLL entry dengan nama sama dan ekstensi `.pri`, serta tercantum dalam daftar hash files. Pack-Samples.ps1 membaca PRI dari output Build komponen dan menormalisasi namanya menjadi TestPlugin.Native.pri; jika tidak ada skrip gagal, bukan mencari XBF di obj. Validasi paket menolak paket compiled tanpa PRI terkait atau yang memiliki `.xbf` mandiri. Keberadaan PRI tidak membuktikan datanya tertanam; verifikasi EmbeddedData MRT dan inisialisasi Page aktual.

Pemeriksaan diagnostik saja (tidak wajib dalam pengembangan harian), dari Developer PowerShell:

```powershell
$pri = Get-ChildItem .\artifacts\native\Debug\compiled -Filter *.pri -File
foreach ($file in $pri) {
    makepri dump /if $file.FullName /of ($file.FullName + '.xml') /o
    if ($LASTEXITCODE -ne 0) { throw "makepri dump failed: $($file.FullName)" }
}
```

Di XML dump, cari nama resource PluginPage.xbf dan tipe candidate; pastikan berupa data tertanam, bukan Path. Saat menjalankan PrototypeHost, periksa `[PluginPRI] Last embedded resource` menampilkan nama resource plugin (bukan none), lalu Generated InitializeComponent returned, teks x:Bind, dan Click semuanya berhasil. Uji paket baru tanpa XBF mandiri; Pass dari URI absolut lama tidak dihitung.

Referensi upstream: [ResourceManagerRequested](https://learn.microsoft.com/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.application.resourcemanagerrequested), [MRT ResourceMap.cpp](https://github.com/microsoft/WindowsAppSDK/blob/main/dev/MRTCore/mrt/Microsoft.Windows.ApplicationModel.Resources/src/ResourceMap.cpp), [WinUI ModernResourceProvider.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/ModernResourceProvider.cpp), dan [MRTResource.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/MRTResource.cpp). TryGetValue yang gagal juga memicu ResourceNotFound sehingga WinUI dapat memakai EmbeddedData. Lihat [WinUI #10308](https://github.com/microsoft/microsoft-ui-xaml/issues/10308) untuk laporan deployment XBF ganda.

Pada 2026-11-27, pengguna memverifikasi inisialisasi halaman PRI-only, lookup embedded resource, Click, dan command async di PrototypeHost. Jalur TryGetSubtree yang dipakai x:Uid tidak memicu callback tersebut, jadi implementasi ini tidak menjanjikan paket properti lokal otomatis. Candidate file biasa, resource lintas komponen, dictionary bersarang, banyak thread/plugin, serta host JIT/AOT masih perlu diverifikasi tersendiri. Aplikasi produksi kini memiliki routing PRI yang sama; compile, startup, dan runtime JIT/AOT masih perlu diuji.

## 7. Urutan pengujian

Pertama lewati programmatic → loose + event → loose + Binding, lalu jalankan compiled sebagai eksperimen terpisah. Periksa file paket aktual, pembuatan halaman, Click, x:Bind, penutupan, dan pembukaan ulang; kemudian uji tema, kontrol bersarang, kedua host hasil publish, dan banyak plugin. Selain item yang sudah lulus uji pengguna di atas, verifikasi kombinasi resource dan Binding lainnya mengikuti [Testing](PluginSDK2-Testing.md).
