---
title: "Memecahkan masalah plugin"
description: "Diagnosis masalah build, pemuatan, threading, dan sumber daya. Mulai dari kesalahan spesifik pertama dan jalankan ulang pengujian setelah perbaikan."
dir:
  order: 19
---

# Memecahkan masalah plugin

Diagnosis masalah build, pemuatan, threading, dan sumber daya. Mulai dari kesalahan spesifik pertama dan jalankan ulang pengujian setelah perbaikan.

## Gambaran umum

### MSB3073 / MIDL

Periksa kesalahan Exec pertama, Windows SDK, cl.exe, WinMD yang dipulihkan, dan project.assets.json.

### NU1507

Konfigurasikan packageSourceMapping untuk sumber paket aktual.

### CsWinRT1028 / 1034

Gunakan partial pada tipe implementasi ABI dan DynamicWindowsRuntimeCast untuk cast WinRT dinamis.

### C3779

Sertakan atau impor proyeksi yang mendefinisikan anggota, misalnya ButtonBase di Controls.Primitives.

### 0x8001010E / RPC_E_WRONG_THREAD

Ambil `CaptureDispatcher()` (C++: `context.Dispatcher()`) di thread UI sebelum memulai pekerjaan latar belakang. Proses data biasa di worker dan jalankan callback UI dengan `InvokeAsync`. Untuk event asinkron WinUI C#, panggil `RunOnUiAsync` dari thread UI guna memasang synchronization context plugin. Host dan plugin Native AOT memiliki runtime terkelola serta synchronization context terpisah.

### DLL load / export

Gunakan publish C# Native AOT atau build C++ x64; cek PE native, ekspor HutaoPluginCreate, dan DLL dependensi.

### XAML / PRI

Periksa nama dasar DLL/PRI, nama metadataProvider, URI komponen, dan XBF EmbeddedData.

### Binding

Di C# AOT, `{Binding}` menggunakan ICustomPropertyProvider hasil generator untuk mengakses properti ViewModel. Deklarasikan ViewModel partial, tambahkan `[WinRT.GeneratedBindableCustomProperty]`, implementasikan INotifyPropertyChanged. x:Bind menghasilkan kode saat kompilasi. Gunakan PackageDirectory untuk path absolut aset dan URI komponen untuk sumber daya terkompilasi.

## Contoh


```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```


## Kode sumber

- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)

## Lihat juga

- [Referensi API](./PluginSDK2-API.md)
- [Mengembangkan halaman XAML](./PluginSDK2-Xaml.md)
- [Membangun dan menguji plugin](./PluginSDK2-Testing.md)
