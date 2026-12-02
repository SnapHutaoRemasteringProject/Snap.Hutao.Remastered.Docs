---
title: "アプリをビルドして発行する"
description: "Debug と Release は既定で ReadyToRun (R2R) を使用します。Native AOT は明示的な発行構成です。アプリは x64 を対象とします。Windows に Visual Studio、Windows SDK、C++ ツール、.NET 11 SDK をインストールします。"
order: 1
---

# アプリをビルドして発行する

Debug と Release は既定で ReadyToRun (R2R) を使用します。Native AOT は明示的な発行構成です。アプリは x64 を対象とします。Windows に Visual Studio、Windows SDK、C++ ツール、.NET 11 SDK をインストールします。

## ソリューションのビルド


```powershell
dotnet restore src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx
dotnet build src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx -c Debug -p:Platform=x64
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.Test -c Debug --logger trx
```


## Native AOT の発行

同じ AOT パラメーターで復元と発行を行い、新しいディレクトリに出力します。EXE、PRI、XBF、リソースが同じビルドに対応します。検証は PE、CLR データ ディレクトリ、ランタイム ファイル、リソース構成を確認します。

```powershell
$project = 'src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Snap.Hutao.Remastered.csproj'
$nativeOutput = Join-Path $PWD ('artifacts/aot/publish-' + (Get-Date -Format yyyyMMdd-HHmmss))
dotnet restore $project -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false
dotnet publish $project -c Debug -p:Platform=x64 -r win-x64 -p:PublishAot=true -p:PublishReadyToRun=false -p:SelfContained=true -p:JsonSerializerIsReflectionEnabledByDefault=false "-p:PublishDir=$nativeOutput/"
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput
```


## アプリ データの分離

非パッケージ起動では絶対パスの `SNAP_HUTAO_PROFILE_ROOT` で設定、データベース、キャッシュ、インスタンス ロック、プライベート IPC を分離できます。ゲームと外部プロセスはシステム設定を使用します。

```powershell
./scripts/Test-NativePublish.ps1 -PublishDirectory $nativeOutput -Launch -ProfileRoot C:\HutaoTestProfile
```


## ソース コード

- [`scripts/Test-NativePublish.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Test-NativePublish.ps1)

## 元の設計と検証記録

- [`aot-readiness.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/aot-readiness.md)

## 関連項目

- [メンテナー ガイド](./index.md)
