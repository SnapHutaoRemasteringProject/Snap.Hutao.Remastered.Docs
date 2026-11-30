# SDK 2.0: Authoring Layanan Bisnis C# First (Native AOT Diutamakan)

## Arsitektur dan tujuan

Layanan di aplikasi Snap Hutao berjalan dalam DI container miliknya sendiri. Plugin hanya menggunakan proyeksi interface WinRT publik, bukan mereferensikan dan mengompilasi ulang implementasi bisnis aplikasi. **C# First** berarti ABI bisnis baru didefinisikan oleh interface C#, CsWinRT Authoring menghasilkan WinMD, lalu CsWinRT / C++/WinRT menghasilkan kode ABI untuk consumer. Ini bukan ekspor semua metode publik melalui reflection runtime, dan bukan pembagian objek CLR secara otomatis.

```mermaid
flowchart LR
  A["Interface C# contracts/Services"] --> B["CsWinRT Authoring"]
  B --> C["Services.winmd"]
  D["IDL inti yang sudah ada"] --> E["MIDL → Contracts.winmd"]
  C --> F["Projection C# terpadu"]
  E --> F
  C --> G["C++/WinRT"]
  E --> G
  F --> H["Aplikasi / plugin C# Native AOT"]
  G --> I["Plugin C++"]
  H --> J["GetService(IID) → layanan DI aplikasi yang sebenarnya"]
  I --> J
```

HutaoPluginCreate, 14 interface inti, dan IID yang ada tidak berubah. Kontrak bisnis baru tidak lagi ditulis manual dalam IDL. Proyek utama produksi tetap mengimplementasikan logika bisnis; proyek Authoring hanya mengompilasi kontrak publik. Batas build ini mencegah dependency cycle dan memastikan implementasi aplikasi tidak ikut masuk ke plugin.

## Mengapa CsWinRTComponent tidak diaktifkan untuk seluruh aplikasi?

CsWinRT 2.3.1 Authoring adalah generator komponen yang memindai API publik, bukan generator proxy yang otomatis memilih semua metode CLR bertanda arbitrer. `Service/Game/IGameService.cs` di aplikasi saat ini memiliki signature seperti `ValueTask<ValueResult<bool,string>>`, `Func<string,Task<ValueResult<bool,string?>>>`, `GameAccount`, dan `IAdvancedCollectionView<GameAccount>`. Tipe tersebut tidak dapat langsung digunakan pada WinRT ABI. Tipe XAML yang ada, generic publik, DI, dan kode hasil generate lain juga harus ditinjau. Suppression tidak dapat membuat tipe tersebut menjadi ABI yang valid.

Kontrak publik berada dalam proyek Authoring terpisah. Proyek ini menjalankan pipeline pembuatan komponen lengkap untuk menghasilkan WinMD, sedangkan aplikasi tetap mengimplementasikan layanannya. Batas ini memungkinkan Projection membaca kontrak terlebih dahulu, lalu dirujuk oleh aplikasi. Jika kontrak dibuat di dalam aplikasi, Projection akan bergantung pada aplikasi sekaligus aplikasi bergantung pada Projection, membentuk siklus project reference.

Saat menambahkan layanan, definisikan dahulu interface yang dapat direpresentasikan WinRT di `contracts/Services` dan tetapkan IID stabil (identifier interface), kemudian build ulang Projection dan implementasikan otorisasi serta dispatch di `PluginHostContext` aplikasi. Misalnya, metode async yang mengembalikan string memakai `IAsyncOperation<string>`; host mengadaptasi layanan async yang ada secara internal ke interface WinRT ini. Signature interface dan implementasi host dapat berkembang terpisah.

### Mereproduksi diagnostik Authoring pada seluruh aplikasi

Set `CsWinRTComponent` bawaan CsWinRT ke `true` lewat command line untuk mengulang eksperimen Authoring seluruh aplikasi. Proyek aplikasi mengaktifkan diagnostic logging dan memasukkan `Contracts.winmd` serta `Services.winmd` yang ada sebagai input supaya generator dapat menyelesaikan referensi interface. MSBuild biasanya meneruskan properti `-p` ke project reference; aplikasi memakai `GlobalPropertiesToRemove` agar opsi ini hanya berlaku pada dirinya. Proyek kontrak terpisah tetap membuat WinMD sesuai konfigurasi sendiri.

```powershell
$project = '.\src\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj'
dotnet build $project -c Debug -p:Platform=x64 -p:CsWinRTComponent=true -tl:off -bl:authoring.binlog
```

Cari diagnostik CsWinRT di `authoring.binlog`. CsWinRT 2.3.1 menghentikan Authoring ketika deklarasi publik tidak memenuhi aturan WinRT; generator tidak menghasilkan WinMD parsial yang hanya memuat interface valid. Untuk tipe seperti `ValueTask<ValueResult<...>>`, definisikan interface layanan yang kompatibel dengan WinRT dahulu, lalu adaptasi tipe hasil lama di dalam host. `CsWinRTIncludes` di sisi consumer hanya membatasi namespace yang proyeksinya dibuat; properti tersebut tidak mengubah deklarasi publik yang dipindai generator komponen. Proyek Authoring terpisah juga pernah mengalami masalah mode WinMD-only: `ExportsType.g.cs` dibuat tetapi `WinRT.Module` yang dibutuhkannya tidak ada; lihat mekanisme build di bawah. Migrasi aplikasi dinyatakan berhasil bila interface publik lolos pemindaian, WinMD hasil generate dapat digunakan consumer, dan build biasa serta Native AOT sama-sama lolos verifikasi Windows. Lihat [implementasi generator CsWinRT 2.3.1](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L151-L189) dan [SourceGeneration #1](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/issues/1).

## Layanan nyata pertama: IHutaoGamePathService

Source: `src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs`.

```csharp
[Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
public interface IHutaoGamePathService
{
    IAsyncOperation<string> LocateAsync();
}
```

- IID bersifat tetap; jangan mengubah urutan metode interface yang sudah ada. Untuk ekstensi inkompatibel di masa depan, gunakan interface dan IID baru.
- `LocateAsync` memakai `IGameService.GetGamePathAsync()` yang sudah ada di aplikasi (secara internal memanggil `IGamePathService.SilentLocateGamePathAsync()`). Mengembalikan path jika ditemukan dan string kosong jika tidak; exception tetap dipropagasikan melalui HRESULT/objek async WinRT. Layanan dapat menyinkronkan path game yang ditemukan ke konfigurasi aplikasi, sehingga ini bukan query read-only murni.
- Paket harus mendeklarasikan capability `"game-path"`. Host memeriksa capability saat memberi objek dan pada setiap pemanggilan. Panggilan juga mensyaratkan fase Active dan UI STA. Pekerjaan async tercakup dalam session DrainAsync. Plugin tidak dapat melewati pemeriksaan setelah shutdown dengan menyimpan interface di cache. Ini bukan sandbox keamanan OS.
- PrototypeHost tidak mereferensikan layanan game aplikasi. PrototypeHost menyediakan path fixture sintetis yang eksplisit melalui interface async yang sama; verifikasi DI produksi harus dijalankan di aplikasi utama.

Plugin C#:

```csharp
Context.RegisterCommand("locate", "Locate game", async () =>
{
    var service = Context.GamePath;
    if (service is null) return; // Tidak diizinkan, host lama, atau layanan tidak tersedia
    string path = await service.LocateAsync();
    // Path non-kosong berarti lokasi berhasil.
});
```

C++/WinRT (mode header):

```cpp
#include <winrt/Snap.Hutao.Plugin.Services.h>

using namespace winrt::Snap::Hutao::Plugin::Services;

auto service = context.GetService(winrt::guid_of<IHutaoGamePathService>()).try_as<IHutaoGamePathService>();
if (service)
{
    auto path = co_await service.LocateAsync();
}
```

Mode module memakai `import winrt.Snap.Hutao.Plugin.Services;`, lihat samples/CppCore. Jangan memanggil layanan ini langsung dari worker; gunakan dispatcher yang sudah ada untuk kembali ke UI. Facade C# mengonversi interface konkret, bukan memakai reflection untuk menemukan tipe layanan sembarang. Tidak diperlukan aktivasi runtimeclass baru atau DllGetActivationFactory untuk membuat layanan game.

## Mekanisme build dan AOT

Proyek Authoring menyetel `CsWinRTComponent=true` dan memakai pipeline pembuatan komponen lengkap; `CsWinRTGenerateWinMDOnly` tidak diaktifkan. Pada CsWinRT 2.3.1, mengaktifkan keduanya menghasilkan `ExportsType.g.cs` tetapi melewatkan `WinRT.Module` yang dibutuhkan, sehingga terjadi CS0234. Nonaktifkan `CsWinRTGenerateProjection` dan `CsWinRTAotExportsEnabled`. Walaupun kode komponen dihasilkan, consumer hanya memakai WinMD-nya; assembly Authoring tidak di-link atau diaktifkan. Lihat [Engineering Notes](PluginSDK2-EngineeringNotes.md). Referensi source: [Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs), [Helper.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Helper.cs), dan [Authoring.targets](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/nuget/Microsoft.Windows.CsWinRT.Authoring.targets).

Projection mereferensikan proyek Authoring dengan `ReferenceOutputAssembly=false`; `Services.winmd` hasil generate diletakkan di `artifacts/metadata` dan menjadi CsWinRTInputs bersama `Contracts.winmd`. Kedua namespace masuk ke CsWinRTIncludes. Aplikasi dan plugin C# hanya memakai Projection; C++ Core dan template C++ eksternal mereferensikan kedua WinMD. Build-Sdk.ps1 mendistribusikan Services.winmd bersama native SDK. DLL proyeksi NuGet C# memuat interface baru tanpa dependensi runtime ke DLL Authoring.

Saat menghasilkan `Contracts.winmd`, MIDL (alat untuk mengompilasi definisi interface) terlebih dahulu memakai versi Windows SDK dari `TargetPlatformVersion` proyek, saat ini 10.0.26100.0. Jika versi tersebut tidak lengkap, build memilih versi lebih baru yang terpasang dan lengkap. Tool MIDL, `Windows.winmd`, dan header selalu berasal dari SDK yang sama. Output build mencatat versi yang dipilih.

PluginHostContext aplikasi adalah tipe partial yang terlihat oleh source generator dan langsung mengimplementasikan interface hasil generate. Optimizer AOT CsWinRT 2.x dapat menganalisis CCW-nya (wrapper yang mengekspos objek terkelola ke COM) dan ABI `IAsyncOperation<string>` tertutup. Jika memakai OptIn alih-alih Auto, tambahkan metadata yang diperlukan seperti GeneratedWinRTExposedType pada deklarasi source sesuai diagnostik; jangan menambahkan atribut hanya ke output generator Roslyn lain. Tidak ada pemindaian reflection runtime, vtable buatan tangan, ataupun runtime .NET tambahan. Publish Native AOT tetap harus memeriksa warning analyzer serta lifetime reference async/COM.

## Cara aplikasi memakai SourceGeneration

[SourceGeneration PR #2](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/pull/2) sudah digabung. Aplikasi mengambil [versi 1.3.19](https://www.nuget.org/packages/Snap.Hutao.Remastered.SourceGeneration/1.3.19) dari source NuGet biasa; versinya berada di `Directory.Packages.props` pada root repository. Source generator Roslyn ini membuat dependency property, kode terkait binding, dan diagnostik untuk tipe C#. Kompilasi kontrak Windows Runtime menjadi WinMD dilakukan CsWinRT di proyek Authoring terpisah.

Jika kompilasi melaporkan `SHSGAOT`, cari deklarasi tipe asal dari diagnostik. Dua source generator Roslyn membaca deklarasi input yang sama; jangan berasumsi satu generator melihat properti yang baru dibuat generator lain pada kompilasi yang sama. Metadata opt-in WinRT AOT harus ditaruh di source input sesuai diagnostik. [Panduan verifikasi source generator](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/blob/main/docs/developer-validation.md) menjelaskan cara menjalankan tes, memeriksa file hasil generate, dan memastikan versi yang benar-benar dipakai aplikasi.

## Verifikasi lokal (belum dijalankan di Windows)

1. Dari root SDK, jalankan perintah di bawah. Pastikan ada dua file WinMD, source hasil generate Projection, dan IID IHutaoGamePathService yang tetap.
```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64 -tl:off
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64 -tl:off
Get-ChildItem .\artifacts\metadata\*.winmd
```
2. Rebuild solution SDK di VS Release x64, publish CSharpAot NativeAot, lalu jalankan `Pack-Samples.ps1 -Configuration Release`.
3. Jalankan PrototypeHost JIT dan Native AOT, muat paket CppCore dan CSharpAot, lalu jalankan perintah Exercise C# First service. Path fixture seharusnya non-kosong, log sukses muncul, dan akses UI thread setelah await benar.
4. Di dua konfigurasi aplikasi produksi, instal paket yang sama dan jalankan perintah. Pasang breakpoint di `PluginService.LocateGamePathAsync` dan `IGameService.GetGamePathAsync` untuk memastikan layanan DI yang ada benar-benar dipanggil. String kosong saat path belum dikonfigurasi/tidak ditemukan juga hasil bisnis yang normal.
5. Hapus game-path dari manifest dan pack ulang; GetService semestinya null. Setelah QI memperoleh interface, panggilan tetap harus ditolak. Uji pemanggilan saat shutdown dan dari worker, HRESULT asli, panggilan berulang, serta disable/re-enable.
6. Periksa paket SDK dan template eksternal; DLL implementasi Authoring tidak boleh menjadi dependensi runtime. Pastikan WinMD/IID sama antar build dan bahasa. Catat setiap hasil sebagai Pass/Fail/NotRun; tes generator yang lolos tidak membuktikan ABI Windows sudah lolos.

Saat ini baru layanan bisnis C# First nyata pertama beserta jalur pemakaiannya yang diimplementasikan dan di-commit. Kemampuan bisnis Hutao lainnya belum dimigrasikan; IDL inti lama dipertahankan. Build Windows, publish AOT, keempat kombinasi, layanan produksi, kasus negatif, dan distribusi eksternal semuanya NotRun.
