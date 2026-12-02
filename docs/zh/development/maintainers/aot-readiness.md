---
title: "构建与发布应用"
description: "Snap Hutao Remastered 的 Debug 与 Release 默认使用 ReadyToRun (R2R)。Native AOT 是独立的显式发布配置。应用目标架构为 x64；在 Windows 上安装 Visual Studio、Windows SDK、C++ 工具及 .NET 11 SDK。"
order: 1
---

# 构建与发布应用

Snap Hutao Remastered 的 Debug 与 Release 默认使用 ReadyToRun (R2R)。Native AOT 是独立的显式发布配置。应用目标架构为 x64；在 Windows 上安装 Visual Studio、Windows SDK、C++ 工具及 .NET 11 SDK。

## 生成解决方案


```powershell
dotnet restore src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx
dotnet build src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx -c Debug -p:Platform=x64
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.Test -c Debug --logger trx
```


## 发布 Native AOT

使用相同的 AOT 参数还原和发布，输出到新目录，以匹配当前 EXE、PRI、XBF 与资源。原生发布检查同时验证 PE、CLR 数据目录、运行时文件与资源布局。

```powershell
$project = 'src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Snap.Hutao.Remastered.csproj'
$nativeOutput = Join-Path $PWD ('artifacts/aot/publish-' + (Get-Date -Format yyyyMMdd-HHmmss))
dotnet restore $project -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false
dotnet publish $project -c Debug -p:Platform=x64 -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false -p:SelfContained=true -p:JsonSerializerIsReflectionEnabledByDefault=false "-p:PublishDir=$nativeOutput/"
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput
```


## 隔离应用数据

非打包启动可使用绝对路径环境变量 `SNAP_HUTAO_PROFILE_ROOT` 隔离设置、数据库、缓存、单实例锁及私有 IPC。游戏和外部进程继续使用各自的系统配置。

```powershell
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput -Launch -ProfileRoot C:\HutaoTestProfile
```


## 源代码

- [`scripts/Test-NativePublish.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Test-NativePublish.ps1)

## 原始设计及验证记录

- [`aot-readiness.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/aot-readiness.md)

## 另请参阅

- [维护者指南](./index.md)
