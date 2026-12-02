---
title: "建置與發佈應用程式"
description: "Snap Hutao Remastered 的 Debug 與 Release 預設使用 ReadyToRun (R2R)。Native AOT 為獨立的發佈設定。應用程式目標為 x64；在 Windows 安裝 Visual Studio、Windows SDK、C++ 工具及 .NET 11 SDK。"
order: 1
---

# 建置與發佈應用程式

Snap Hutao Remastered 的 Debug 與 Release 預設使用 ReadyToRun (R2R)。Native AOT 為獨立的發佈設定。應用程式目標為 x64；在 Windows 安裝 Visual Studio、Windows SDK、C++ 工具及 .NET 11 SDK。

## 建置方案


```powershell
dotnet restore src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx
dotnet build src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx -c Debug -p:Platform=x64
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.Test -c Debug --logger trx
```


## 發佈 Native AOT

使用相同 AOT 參數還原和發佈，輸出至新目錄，以符合目前 EXE、PRI、XBF 及資源。原生發佈檢查同時驗證 PE、CLR 資料目錄、執行階段檔案與資源。

```powershell
$project = 'src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Snap.Hutao.Remastered.csproj'
$nativeOutput = Join-Path $PWD ('artifacts/aot/publish-' + (Get-Date -Format yyyyMMdd-HHmmss))
dotnet restore $project -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false
dotnet publish $project -c Debug -p:Platform=x64 -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false -p:SelfContained=true -p:JsonSerializerIsReflectionEnabledByDefault=false "-p:PublishDir=$nativeOutput/"
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput
```


## 隔離應用程式資料

非封裝啟動可使用絕對路徑環境變數 `SNAP_HUTAO_PROFILE_ROOT` 隔離設定、資料庫、快取、單一執行個體鎖及私人 IPC。遊戲及外部程序沿用系統設定。

```powershell
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput -Launch -ProfileRoot C:\HutaoTestProfile
```


## 原始碼

- [`scripts/Test-NativePublish.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Test-NativePublish.ps1)

## 原始設計及驗證記錄

- [`aot-readiness.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/aot-readiness.md)

## 另請參閱

- [維護者指南](./index.md)
