---
title: "Referensi API"
description: "Referensi ini menjelaskan antarmuka publik `Snap.Hutao.Plugin.Contracts`, pembungkus SDK C#, dan layanan host. Deklarasi ditentukan dalam IDL dan kode sumber SDK."
order: 13
---

# Referensi API

Referensi ini menjelaskan antarmuka publik `Snap.Hutao.Plugin.Contracts`, pembungkus SDK C#, dan layanan host. Deklarasi ditentukan dalam IDL dan kode sumber SDK.

## Gambaran umum

| Anggota | Deskripsi |
| --- | --- |
| [IPluginAction](#ipluginaction) | Menjalankan aksi sinkron pada dispatcher UI. |
| [IPluginCommand](#iplugincommand) | Menjalankan perintah terdaftar. |
| [IPluginView](#ipluginview) | Menyediakan UIElement dan callback penutupan. |
| [IPluginViewFactory](#ipluginviewfactory) | Membuat tampilan berdasarkan ID. |
| [IPluginRegistration](#ipluginregistration) | Mencabut pendaftaran atau langganan. |
| [IPluginSettingObserver](#ipluginsettingobserver) | Menerima perubahan pengaturan tersimpan. |
| [IPluginSettings](#ipluginsettings) | Mendaftarkan, membaca, menulis, mereset, dan mengamati pengaturan. |
| [IPluginNotifications](#ipluginnotifications) | Menampilkan notifikasi host. |
| [IPluginDispatcher](#iplugindispatcher) | Memeriksa akses thread dan menjadwalkan aksi. |
| [IPluginDialogs](#iplugindialogs) | Menampilkan dialog pesan dan mengembalikan pilihan. |
| [IPluginContributions](#iplugincontributions) | Mendaftarkan perintah, navigasi, dan factory tampilan. |
| [IPluginUi](#ipluginui) | Memuat atau parse XAML lepas. |
| [IPluginContext](#iplugincontext) | Menyediakan metadata plugin, direktori, dan layanan host. |
| [IHutaoPlugin](#ihutaoplugin) | Mendefinisikan siklus hidup instans plugin. |

## HutaoPluginCreate

Entri menerima ABI major dan pointer output. Saat berhasil mengembalikan HRESULT S_OK serta IInspectable dengan satu referensi milik host; host mencari IHutaoPlugin dan melepas referensi. C++ memakai hutao::plugin::create&lt;T&gt;, C# memakai PluginExport.Create&lt;T&gt;; kegagalan dikonversi ke HRESULT.

```cpp
HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, IInspectable** plugin);
```


## IPluginAction

Menjalankan aksi sinkron pada dispatcher UI.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d451`

```cpp
interface IPluginAction
{
    void Invoke();
}
```

Invoke berjalan sinkron di thread dispatcher. InvokeAsync selesai setelah callback kembali; gunakan implementasi agile untuk callback lintas apartment.

## IPluginCommand

Menjalankan perintah terdaftar.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d452`

```cpp
interface IPluginCommand
{
    Windows.Foundation.IAsyncAction ExecuteAsync(String commandId);
}
```

commandId adalah ID lokal terdaftar; ExecuteAsync mengembalikan IAsyncAction seluruh perintah. Host menunggu dan melacak operasi saat penutupan.

## IPluginView

Menyediakan UIElement dan callback penutupan.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d453`

```cpp
interface IPluginView
{
    Microsoft.UI.Xaml.UIElement Element { get; };
    void OnClosing();
}
```

Element mengembalikan UIElement dengan visual tree sendiri. OnClosing berjalan sebelum pelepasan; lepas event, observer, dan batalkan pekerjaan halaman.

## IPluginViewFactory

Membuat tampilan berdasarkan ID.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d454`

```cpp
interface IPluginViewFactory
{
    IPluginView CreateView(String viewId);
}
```

## IPluginRegistration

Mencabut pendaftaran atau langganan.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d455`

```cpp
interface IPluginRegistration
{
    void Revoke();
}
```

Revoke mencabut registrasi pada UI STA secara idempoten. Padanan C# adalah IDisposable.Dispose.

## IPluginSettingObserver

Menerima perubahan pengaturan tersimpan.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d456`

```cpp
interface IPluginSettingObserver
{
    void OnChanged(String name);
}
```

## IPluginSettings

Mendaftarkan, membaca, menulis, mereset, dan mengamati pengaturan.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d457`

```cpp
interface IPluginSettings
{
    void RegisterInt32(String name, Int32 defaultValue, String description);
    void RegisterBoolean(String name, Boolean defaultValue, String description);
    void RegisterString(String name, String defaultValue, String description);
    Int32 GetInt32(String name);
    Boolean GetBoolean(String name);
    String GetString(String name);
    Windows.Foundation.IAsyncAction SetInt32Async(String name, Int32 newValue);
    Windows.Foundation.IAsyncAction SetBooleanAsync(String name, Boolean newValue);
    Windows.Foundation.IAsyncAction SetStringAsync(String name, String newValue);
    Windows.Foundation.IAsyncAction ResetAsync(String name);
    IPluginRegistration Subscribe(IPluginSettingObserver observer);
}
```

Untuk Register, name adalah kunci lokal, defaultValue nilai default, description tampil pada pengaturan. Get mengembalikan cache; SetAsync menyimpan dan memberi notifikasi saat aktif; ResetAsync memulihkan default; Subscribe mengembalikan handle pencabutan.

## IPluginNotifications

Menampilkan notifikasi host.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d458`

```cpp
interface IPluginNotifications
{
    void Show(NotificationKind kind, String message);
}
```

kind memilih level; message adalah teks. Memerlukan notifications; pesan selama aktivasi ditahan hingga berhasil.

## IPluginDispatcher

Memeriksa akses thread dan menjadwalkan aksi.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d459`

```cpp
interface IPluginDispatcher
{
    Boolean HasThreadAccess { get; };
    Windows.Foundation.IAsyncAction InvokeAsync(IPluginAction action);
}
```

HasThreadAccess menunjukkan akses UI thread saat ini. Ambil dispatcher pada UI lalu panggil InvokeAsync(action) dari worker; selesai berarti aksi telah berjalan.

## IPluginDialogs

Menampilkan dialog pesan dan mengembalikan pilihan.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45a`

```cpp
interface IPluginDialogs
{
    Windows.Foundation.IAsyncOperation<DialogResult> ShowMessageAsync(String title, String message, String primaryText, String secondaryText);
}
```

title dan message menentukan isi; primaryText dan secondaryText menentukan tombol. Hasil Primary, Secondary, atau None. Memerlukan dialogs, sesi UI aktif, XamlRoot; satu dialog SDK per plugin pada satu waktu.

## IPluginContributions

Mendaftarkan perintah, navigasi, dan factory tampilan.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45b`

```cpp
interface IPluginContributions
{
    IPluginRegistration RegisterCommand(String commandId, String title, IPluginCommand command);
    IPluginRegistration RegisterNavigationItem(String itemId, String title, String iconGlyph, String viewId);
    IPluginRegistration RegisterView(String viewId, IPluginViewFactory factory);
}
```

Daftar saat OnLoad atau OnEnable. viewId merujuk factory plugin yang sama; itemId dan commandId unik pada set masing-masing. ID lokal tidak peka kapital, 1–64 karakter, diawali alfanumerik ASCII; karakter berikut huruf, angka, titik, underscore, dan tanda hubung. Judul 1–128 karakter; iconGlyph satu Unicode scalar atau string kosong.

## IPluginUi

Memuat atau parse XAML lepas.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45c`

```cpp
interface IPluginUi
{
    Microsoft.UI.Xaml.UIElement LoadXaml(String relativePath);
    Microsoft.UI.Xaml.UIElement ParseXaml(String markup);
}
```

Memerlukan xaml dan mode loose. LoadXaml membaca path relatif `.xaml` dalam manifes; ParseXaml memproses markup hingga 1 MiB. Mengembalikan UIElement untuk hosting.

## IPluginContext

Menyediakan metadata plugin, direktori, dan layanan host.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45d`

```cpp
interface IPluginContext
{
    String PluginId { get; };
    String PluginName { get; };
    String PluginVersion { get; };
    String PackageDirectory { get; };
    String DataDirectory { get; };
    UInt32 AbiMajor { get; };
    UInt32 ApiMinor { get; };
    IPluginSettings Settings { get; };
    IPluginNotifications Notifications { get; };
    IPluginDispatcher Dispatcher { get; };
    IPluginDialogs Dialogs { get; };
    IPluginContributions Contributions { get; };
    IPluginUi Ui { get; };
    void Log(NotificationKind severity, String message);
    Object GetService(Guid serviceId);
}
```

AbiMajor dan ApiMinor mengembalikan 1 dan 0. GetService(serviceId) mencari IID publik dan mengembalikan implementasi atau null; panggilan memeriksa kapabilitas, thread, dan sesi. Log menulis diagnostik terlepas dari notifications.

## IHutaoPlugin

Mendefinisikan siklus hidup instans plugin.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45e`

```cpp
interface IHutaoPlugin
{
    void OnLoad(IPluginContext context);
    void OnInstall();
    void OnEnable();
    void OnDisable();
    void OnUninstall();
}
```

## NotificationKind / DialogResult

```cpp
enum NotificationKind { Information = 0, Success = 1, Warning = 2, Error = 3 };
enum DialogResult { None = 0, Primary = 1, Secondary = 2 };
```

## IHutaoGamePathService
IHutaoGamePathService.LocateAsync memerlukan game-path dan sesi UI aktif. Mengembalikan path yang ditemukan; string kosong berarti belum ditemukan. Panggilan dapat memperbarui konfigurasi path host. C# memakai Context.GamePath, C++ mencari berdasarkan IID dan melakukan cast. Layanan yang tidak tersedia mengembalikan null. PrototypeHost memberi path fixture; aplikasi memakai layanan nyata.
```csharp
using System.Runtime.InteropServices;
using Windows.Foundation;

namespace Snap.Hutao.Plugin.Services
{
    // Public ABI. The host supplies a service instance; this is not an activatable class.
    [Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
    public interface IHutaoGamePathService
    {
        // Empty string means the host service cannot locate the game.
        // The operation may synchronize the host's detected game path.
        IAsyncOperation<string> LocateAsync();
    }
}
```

## PluginContext (C#)

| Anggota | WinRT |
| --- | --- |
| `PluginId / PluginName / PluginVersion / PackageDirectory / DataDirectory / ApiMinor` | `IPluginContext` |
| `Settings / PluginSetting<T>` | `IPluginSettings` |
| `Log(kind, message)` | `IPluginContext.Log` |
| `Notify(kind, message)` | `IPluginNotifications.Show` |
| `ShowMessageAsync(title, message, primaryText, secondaryText)` | `IPluginDialogs.ShowMessageAsync` |
| `RegisterView / RegisterNavigationItem / RegisterCommand` | `IPluginContributions` |
| `LoadXaml / ParseXaml` | `IPluginUi` |
| `CaptureDispatcher / InvokeAsync / RunOnUiAsync / HasThreadAccess` | `IPluginDispatcher` |
| `GamePath` | `IPluginContext.GetService` |


## Keterangan

Pengaturan mendukung Int32, Boolean, dan String. Daftarkan saat OnLoad; tulis dan reset pada sesi aktif. Nilai disimpan di `Plugins/<id>/<name>.json`; nama tidak peka huruf besar-kecil dan tipe yang cocok memakai nilai lama. Batas per plugin: 128 pengaturan, 32 observer, 16 tampilan, 16 navigasi, dan 64 perintah.

Host memanggil metode siklus hidup pada single-threaded apartment (STA) UI. Setelah OnLoad berhasil, OnInstall dapat berjalan, disusul OnEnable. Penonaktifan mencabut kontribusi; DLL tetap dipetakan hingga proses keluar. Penghapusan paket nonaktif menghapus berkas. Saat navigasi, host memanggil factory tampilan dan OnClosing sebelum melepas pohon kontrol.

Ambil `CaptureDispatcher()` (C++: `context.Dispatcher()`) di thread UI sebelum memulai pekerjaan latar belakang. Proses data biasa di worker dan jalankan callback UI dengan `InvokeAsync`. Untuk event asinkron WinUI C#, panggil `RunOnUiAsync` dari thread UI guna memasang synchronization context plugin. Host dan plugin Native AOT memiliki runtime terkelola serta synchronization context terpisah.

Plugin menjalankan kode native dengan hak proses host. Deklarasi kapabilitas mengotorisasi layanan SDK; digest memverifikasi integritas. Instal paket dari penerbit tepercaya. Baca sumber daya dari `PackageDirectory` dan simpan data persisten di `DataDirectory`.

## Kode sumber

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs)
- [`contracts/Services/IHutaoGamePathService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs)

## Lihat juga

- [Arsitektur plugin](./PluginSDK2-Architecture.md)
- [Menambahkan fitur plugin](./PluginSDK2-Cookbook.md)
- [Format paket plugin](./PluginSDK2-Packages.md)
- [Mendefinisikan layanan host](./PluginSDK2-Authoring.md)
