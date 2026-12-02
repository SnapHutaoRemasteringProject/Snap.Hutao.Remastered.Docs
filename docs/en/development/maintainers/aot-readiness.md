---
title: "Build and publish the application"
description: "Debug and Release builds use ReadyToRun (R2R) by default. Native AOT is an explicit publish configuration. The application targets x64; install Visual Studio, Windows SDK, C++ tools, and .NET 11 SDK on Windows."
order: 1
---

# Build and publish the application

Debug and Release builds use ReadyToRun (R2R) by default. Native AOT is an explicit publish configuration. The application targets x64; install Visual Studio, Windows SDK, C++ tools, and .NET 11 SDK on Windows.

## Build the solution


```powershell
dotnet restore src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx
dotnet build src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx -c Debug -p:Platform=x64
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.Test -c Debug --logger trx
```


## Publish Native AOT

Restore and publish with the same AOT parameters into a fresh directory. This keeps the EXE, PRI, XBF, and resources from the same build. The validation checks PE, CLR data directories, runtime files, and the resource layout.

```powershell
$project = 'src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Snap.Hutao.Remastered.csproj'
$nativeOutput = Join-Path $PWD ('artifacts/aot/publish-' + (Get-Date -Format yyyyMMdd-HHmmss))
dotnet restore $project -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false
dotnet publish $project -c Debug -p:Platform=x64 -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false -p:SelfContained=true -p:JsonSerializerIsReflectionEnabledByDefault=false "-p:PublishDir=$nativeOutput/"
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput
```


## Isolate application data

Unpackaged launches can use the absolute `SNAP_HUTAO_PROFILE_ROOT` environment variable to isolate settings, databases, caches, instance locks, and private IPC. The game and external processes retain their system configuration.

```powershell
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput -Launch -ProfileRoot C:\HutaoTestProfile
```


## Source

- [`scripts/Test-NativePublish.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Test-NativePublish.ps1)

## Original design and validation records

- [`aot-readiness.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/aot-readiness.md)

## See also

- [Maintainer guides](./index.md)
