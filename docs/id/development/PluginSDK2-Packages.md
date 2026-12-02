---
title: "Format paket plugin"
description: "Paket `.hutao` adalah arsip ZIP. `manifest.json` di akar berisi identitas, versi, runtime, kapabilitas, dan digest SHA-256 berkas."
dir:
  order: 14
---

# Format paket plugin

Paket `.hutao` adalah arsip ZIP. `manifest.json` di akar berisi identitas, versi, runtime, kapabilitas, dan digest SHA-256 berkas.

## Contoh

Edit `manifest.template.json`. Pengemas membaca direktori staging, membuat entri `files` (path, sha256) untuk setiap berkas biasa, dan menulis `manifest.json` di akar paket. Berikut manifes templat C# XAML terkompilasi.
```json
{
  "schemaVersion": 2,
  "id": "Example.MyPlugin",
  "name": "My Plugin",
  "version": {
    "major": 1,
    "minor": 0,
    "patch": 0
  },
  "author": [
    "Example Author"
  ],
  "description": "Compiled WinUI XAML SDK2 template",
  "api": {
    "major": 1,
    "minMinor": 0
  },
  "minHostVersion": "1.0.0",
  "runtime": {
    "kind": "winrt-native",
    "architecture": "x64",
    "entry": "bin/x64/MyPlugin.dll"
  },
  "ui": {
    "mode": "compiled",
    "metadataProvider": "Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider"
  },
  "capabilities": [
    "navigation",
    "notifications"
  ]
}
```

## Persyaratan

| Anggota | Type / value | Deskripsi |
| --- | --- | --- |
| `schemaVersion` | `2` | Versi format manifes. |
| `id` | `1–128 ASCII; [A-Za-z0-9][A-Za-z0-9._-]*` | Identitas stabil, tidak peka huruf besar-kecil. Aturan path dan nama perangkat Windows juga berlaku. |
| `name` | `1–128` | Nama tampilan. |
| `version` | `major / minor / patch: Int32 ≥ 0` | Versi rilis plugin. |
| `author` | `1–16 × 1–128` | Array nama penulis. |
| `description` | `String ≤ 4096` | Deskripsi plugin. |
| `iconPath` | `relative path` | Berkas ikon opsional. |
| `api` | `major: 1, minMinor: 0` | Versi ABI host. |
| `minHostVersion` | `major.minor.patch` | Versi produk host minimum. |
| `runtime` | `winrt-native / x64 / bin/x64/*.dll` | Jenis runtime, arsitektur, dan DLL entri. |
| `ui.mode` | `none / programmatic / loose / compiled` | Mode pembangunan halaman. |
| `ui.metadataProvider` | `runtimeclass name` | Nama lengkap penyedia metadata WinRT untuk compiled. |
| `capabilities` | `String[]` | Set kapabilitas SDK yang diminta. |
| `gameLibraries` | `inject/*.dll (≤16)` | Pustaka ekstensi game yang dideklarasikan bersama game-libraries. |
| `files` | `{ path, sha256 }[]` | Inventaris berkas dari pengemas; SHA-256 terdiri dari 64 karakter heksadesimal huruf kecil. |

| Kapabilitas | WinRT | C# |
| --- | --- | --- |
| `settings` | `IPluginSettings` | `Context.Settings` |
| `notifications` | `IPluginNotifications` | `Context.Notify` |
| `navigation` | `IPluginContributions.RegisterView / RegisterNavigationItem` | `Context.RegisterView / RegisterNavigationItem` |
| `commands` | `IPluginContributions.RegisterCommand` | `Context.RegisterCommand` |
| `dialogs` | `IPluginDialogs` | `Context.ShowMessageAsync` |
| `xaml` | `IPluginUi` | `Context.LoadXaml / ParseXaml` |
| `game-path` | `IHutaoGamePathService` | `Context.GamePath` |
| `game-libraries` | `manifest.gameLibraries` | `manifest.gameLibraries` |

Gunakan path relatif dengan `/` dan DLL PE native x64 sebagai entri. Batas path 1024 karakter, segmen 255. ZIP 256 MiB, entri 256 MiB, total ekstraksi 512 MiB, 4096 entri, manifes 256 KiB, XAML 1 MiB, ikon 4 MiB. Untuk compiled letakkan PRI bernama sama di samping DLL.
```text
stage/
  bin/x64/MyPlugin.dll
  bin/x64/MyPlugin.pri
  assets/icon.png
```

```powershell
& C:\HutaoSdk\PluginPack\PluginPack.exe pack manifest.template.json stage MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify MyPlugin.hutao
```


## Keterangan

Saat menginstal paket aktif, host memvalidasi manifes, digest, dan ABI serta meminta konfirmasi kepercayaan. `.hutao` menyatakan niat aktif, `.hutaodisabled` nonaktif. Pembaruan menggunakan ID sama dan versi lebih tinggi, distaging, diterapkan setelah restart, lalu cadangan dihapus setelah aktivasi berhasil. Rollback memulihkan paket lama dalam keadaan nonaktif; konfirmasi kepercayaan dan aktifkan. Penghapusan secara default mempertahankan pengaturan dan `data/` di `Plugins/<id>`.

Plugin menjalankan kode native dengan hak proses host. Deklarasi kapabilitas mengotorisasi layanan SDK; digest memverifikasi integritas. Instal paket dari penerbit tepercaya. Baca sumber daya dari `PackageDirectory` dan simpan data persisten di `DataDirectory`.

## Kode sumber

- [`libraries/Snap.Hutao.Plugin.Packaging`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging)
- [`tools/PluginPack`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tools/PluginPack)

## Lihat juga

- [Membuat plugin pertama](./PluginSDK2-GettingStarted.md)
- [Referensi API](./PluginSDK2-API.md)
- [Migrasi dari SDK 1.x](./PluginSDK2-Migration.md)
