---
title: "Сборка и публикация приложения"
description: "Debug и Release по умолчанию используют ReadyToRun (R2R). Native AOT — явная конфигурация публикации. Приложение рассчитано на x64; установите Visual Studio, Windows SDK, инструменты C++ и .NET 11 SDK."
order: 1
---

# Сборка и публикация приложения

Debug и Release по умолчанию используют ReadyToRun (R2R). Native AOT — явная конфигурация публикации. Приложение рассчитано на x64; установите Visual Studio, Windows SDK, инструменты C++ и .NET 11 SDK.

## Сборка решения


```powershell
dotnet restore src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx
dotnet build src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx -c Debug -p:Platform=x64
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.Test -c Debug --logger trx
```


## Публикация Native AOT

Выполните восстановление и публикацию с одинаковыми AOT-параметрами в новый каталог. EXE, PRI, XBF и ресурсы относятся к одной сборке. Проверка охватывает PE, каталог CLR, файлы среды и ресурсы.

```powershell
$project = 'src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Snap.Hutao.Remastered.csproj'
$nativeOutput = Join-Path $PWD ('artifacts/aot/publish-' + (Get-Date -Format yyyyMMdd-HHmmss))
dotnet restore $project -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false
dotnet publish $project -c Debug -p:Platform=x64 -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false -p:SelfContained=true -p:JsonSerializerIsReflectionEnabledByDefault=false "-p:PublishDir=$nativeOutput/"
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput
```


## Изоляция данных

При запуске без пакета абсолютная переменная `SNAP_HUTAO_PROFILE_ROOT` изолирует настройки, базы, кеш, блокировки экземпляра и IPC. Игра и внешние процессы сохраняют системную конфигурацию.

```powershell
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput -Launch -ProfileRoot C:\HutaoTestProfile
```


## Исходный код

- [`scripts/Test-NativePublish.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Test-NativePublish.ps1)

## Исходный проект и записи проверки

- [`aot-readiness.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/aot-readiness.md)

## См. также

- [Руководства сопровождающих](./index.md)
