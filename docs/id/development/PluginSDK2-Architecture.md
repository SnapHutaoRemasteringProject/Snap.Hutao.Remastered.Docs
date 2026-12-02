---
title: "Arsitektur plugin"
description: "SDK 2.0 menggunakan Windows Runtime (WinRT) sebagai antarmuka biner aplikasi (ABI) antara host dan plugin. Plugin C# Native AOT dan C++/WinRT berbagi kontrak dan format paket."
dir:
  order: 11
---

# Arsitektur plugin

SDK 2.0 menggunakan Windows Runtime (WinRT) sebagai antarmuka biner aplikasi (ABI) antara host dan plugin. Plugin C# Native AOT dan C++/WinRT berbagi kontrak dan format paket.

## Gambaran umum

MIDL mengompilasi `HutaoPlugin.idl` menjadi `Contracts.winmd`; CsWinRT Authoring menghasilkan `Services.winmd`. WinMD mendeskripsikan antarmuka, parameter, dan tipe. CsWinRT menghasilkan proyeksi C#, C++/WinRT menghasilkan header atau modul. Native AOT mengompilasi C# menjadi DLL native. Host memuat DLL dengan `LoadLibraryExW` dan memanggil `HutaoPluginCreate` untuk memperoleh `IHutaoPlugin`.
```text
HutaoPlugin.idl → MIDL → Contracts.winmd
C# Authoring → Services.winmd
         ↓
CsWinRT / C++/WinRT → native DLL → PluginPack → .hutao
         ↓
Host → HutaoPluginCreate → IHutaoPlugin → IPluginContext
```

## Siklus hidup

| Anggota | Deskripsi |
| --- | --- |
| `OnLoad(context)` | Menerima konteks, mendaftarkan default dan kontribusi awal. |
| `OnInstall()` | Berjalan saat instalasi pertama hash paket; inisialisasi data secara idempoten. |
| `OnEnable()` | Mendaftarkan tampilan, navigasi, dan perintah; kontribusi terlihat setelah berhasil. |
| `OnDisable()` | Mencabut kontribusi, melepas event, membatalkan pekerjaan, dan melepas objek sesi. |
| `OnUninstall()` | Berjalan setelah OnDisable saat mencopot instans aktif; data pengguna dipertahankan secara default. |

Host memanggil metode siklus hidup pada single-threaded apartment (STA) UI. Setelah OnLoad berhasil, OnInstall dapat berjalan, disusul OnEnable. Penonaktifan mencabut kontribusi; DLL tetap dipetakan hingga proses keluar. Penghapusan paket nonaktif menghapus berkas. Saat navigasi, host memanggil factory tampilan dan OnClosing sebelum melepas pohon kontrol.

## Keterangan

Ambil `CaptureDispatcher()` (C++: `context.Dispatcher()`) di thread UI sebelum memulai pekerjaan latar belakang. Proses data biasa di worker dan jalankan callback UI dengan `InvokeAsync`. Untuk event asinkron WinUI C#, panggil `RunOnUiAsync` dari thread UI guna memasang synchronization context plugin. Host dan plugin Native AOT memiliki runtime terkelola serta synchronization context terpisah.

Plugin menjalankan kode native dengan hak proses host. Deklarasi kapabilitas mengotorisasi layanan SDK; digest memverifikasi integritas. Instal paket dari penerbit tepercaya. Baca sumber daya dari `PackageDirectory` dan simpan data persisten di `DataDirectory`.

## Kode sumber

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs)

## Lihat juga

- [Referensi API](./PluginSDK2-API.md)
- [Format paket plugin](./PluginSDK2-Packages.md)
- [Mendefinisikan layanan host](./PluginSDK2-Authoring.md)
