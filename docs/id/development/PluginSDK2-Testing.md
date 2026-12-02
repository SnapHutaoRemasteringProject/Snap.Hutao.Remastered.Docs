---
title: "Membangun dan menguji plugin"
description: "Gunakan PrototypeHost untuk memverifikasi ABI, halaman, dan siklus hidup, lalu uji layanan nyata dan integrasi UI di Snap Hutao Remastered."
dir:
  order: 18
---

# Membangun dan menguji plugin

Gunakan PrototypeHost untuk memverifikasi ABI, halaman, dan siklus hidup, lalu uji layanan nyata dan integrasi UI di Snap Hutao Remastered.

## Langkah

Buka `Snap.Hutao.Plugin.SDK.slnx` di akar SDK, pilih Debug | x64 dan build solusi. Terbitkan Samples/TestPlugin.Aot memakai profil NativeAot, lalu jalankan pengemasan. Jadikan PrototypeHost proyek startup, tekan F5, pilih paket sampel dan Inspect and load.
```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

Jalankan kasus berikut untuk CSharpAot, CppCore, dan CppCompiled. Terbitkan PrototypeHost dengan JitRelease dan NativeAot; uji build aplikasi .NET biasa dan Native AOT.

| Anggota | Deskripsi |
| --- | --- |
| Load / enable | Navigasi dan perintah muncul setelah konfirmasi; keberhasilan tercatat. |
| Views | Buka, tutup, buka ulang; langganan event dilepas bersama tampilan. |
| Settings | Baca, tulis, reset, amati perubahan, dan baca nilai persisten setelah restart. |
| Commands / ABI | Jalankan perintah, terima atau batalkan dialog, verifikasi notifikasi dan dispatch. |
| Disable / uninstall | Kontribusi hilang, kembali saat aktif ulang; penghapusan mempertahankan data. |
| Update / rollback | Stage versi lebih tinggi dengan ID sama, restart, terapkan, aktifkan; uji rollback dan digest. |
| Game path | PrototypeHost mengembalikan fixture; aplikasi mengembalikan path nyata atau string kosong. |


## Contoh


```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```


## Kode sumber

- [`tests/PrototypeHost`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tests/PrototypeHost)
- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)

## Lihat juga

- [Membuat plugin pertama](./PluginSDK2-GettingStarted.md)
- [Format paket plugin](./PluginSDK2-Packages.md)
- [Memecahkan masalah plugin](./PluginSDK2-EngineeringNotes.md)
