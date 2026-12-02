---
title: "画像スナップショットを同梱する"
description: "インストーラーは読み取り専用 `BundledImages` を含められます。リソース バージョンはアプリ バージョンと独立し、アプリ ID は維持されます。キャッシュ、インストール済みスナップショット、ネットワークの順で取得します。"
order: 3
---

# 画像スナップショットを同梱する

インストーラーは読み取り専用 `BundledImages` を含められます。リソース バージョンはアプリ バージョンと独立し、アプリ ID は維持されます。キャッシュ、インストール済みスナップショット、ネットワークの順で取得します。

## リソースの準備

アーカイブは `raw/<category>/<filename>` または `<category>/<filename>` とします。完全な 7z を固定 HTTPS URL にアップロードして SHA-256 を計算し、GitHub Actions Variables に 3 項目を設定します。

```powershell
(Get-FileHash -LiteralPath 'C:\Archive\Downloads\7.1.7z' -Algorithm SHA256).Hash
```

| Variable | Value |
| --- | --- |
| `BUNDLED_IMAGES_URL` | HTTPS URL |
| `BUNDLED_IMAGES_VERSION` | `7.1` |
| `BUNDLED_IMAGES_SHA256` | SHA-256 |

## ローカル ビルド

CI はアーカイブ ダイジェストを検証し、manifest.json を生成して MSIX とオプションの Setup-cache.exe に含めます。通常 Setup は軽量構成です。更新では新 URL、バージョン、ダイジェストを使用し、旧ビルド出力を整理します。

```powershell
./scripts/Prepare-BundledImages.ps1 -SourceDirectory 'C:\images\7.1\raw' -ResourceVersion 7.1
$env:BundledImagesSource = (Resolve-Path './artifacts/bundled-images').Path
dotnet tool restore
dotnet cake publish.cake
```


## ソース コード

- [`scripts/Prepare-BundledImages.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Prepare-BundledImages.ps1)
- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## 元の設計と検証記録

- [`bundled-images.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.md)
- [`bundled-images.zh-CN.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.zh-CN.md)

## 関連項目

- [メンテナー ガイド](./index.md)
