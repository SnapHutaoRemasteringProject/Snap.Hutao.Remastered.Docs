---
title: "Build dan terbitkan aplikasi"
description: "Build Debug dan Release memakai ReadyToRun (R2R) secara default. Native AOT adalah konfigurasi publish eksplisit. Aplikasi menargetkan x64; instal Visual Studio, Windows SDK, alat C++, dan .NET 11 SDK di Windows."
order: 1
---

# Build dan terbitkan aplikasi

Build Debug dan Release memakai ReadyToRun (R2R) secara default. Native AOT adalah konfigurasi publish eksplisit. Aplikasi menargetkan x64; instal Visual Studio, Windows SDK, alat C++, dan .NET 11 SDK di Windows.

## Build solusi


```powershell
dotnet restore src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx
dotnet build src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx -c Debug -p:Platform=x64
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.Test -c Debug --logger trx
```


## Publish Native AOT

Restore dan publish dengan parameter AOT sama ke direktori baru. EXE, PRI, XBF, dan sumber daya berasal dari build yang sama. Validasi memeriksa PE, direktori CLR, berkas runtime, dan layout sumber daya.

```powershell
$project = 'src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Snap.Hutao.Remastered.csproj'
$nativeOutput = Join-Path $PWD ('artifacts/aot/publish-' + (Get-Date -Format yyyyMMdd-HHmmss))
dotnet restore $project -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false
dotnet publish $project -c Debug -p:Platform=x64 -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false -p:SelfContained=true -p:JsonSerializerIsReflectionEnabledByDefault=false "-p:PublishDir=$nativeOutput/"
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput
```


## Isolasi data aplikasi

Peluncuran unpackaged dapat menggunakan `SNAP_HUTAO_PROFILE_ROOT` absolut untuk mengisolasi pengaturan, database, cache, lock instans, dan IPC privat. Game serta proses eksternal tetap memakai konfigurasi sistem.

```powershell
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput -Launch -ProfileRoot C:\HutaoTestProfile
```


## Kode sumber

- [`scripts/Test-NativePublish.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Test-NativePublish.ps1)

## Desain awal dan catatan validasi

- [`aot-readiness.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/aot-readiness.md)

## Lihat juga

- [Panduan pengelola](./index.md)
