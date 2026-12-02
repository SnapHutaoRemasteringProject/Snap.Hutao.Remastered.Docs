---
title: "將圖片快照加入安裝套件"
description: "應用程式可隨安裝套件提供唯讀 `BundledImages`。資源版本獨立於應用程式版本，MSIX 與 Setup 延續應用程式識別。快取、安裝快照、網路構成三級查詢。"
order: 3
---

# 將圖片快照加入安裝套件

應用程式可隨安裝套件提供唯讀 `BundledImages`。資源版本獨立於應用程式版本，MSIX 與 Setup 延續應用程式識別。快取、安裝快照、網路構成三級查詢。

## 準備資源

封存使用 `raw/<category>/<filename>` 或 `<category>/<filename>` 結構。上傳完整 7z 至固定 HTTPS 位址並計算 SHA-256。於 GitHub Actions Variables 同時設定三項。

```powershell
(Get-FileHash -LiteralPath 'C:\Archive\Downloads\7.1.7z' -Algorithm SHA256).Hash
```

| Variable | Value |
| --- | --- |
| `BUNDLED_IMAGES_URL` | HTTPS URL |
| `BUNDLED_IMAGES_VERSION` | `7.1` |
| `BUNDLED_IMAGES_SHA256` | SHA-256 |

## 本機建置

CI 準備資源時驗證封存雜湊、產生 manifest.json 並放入 MSIX 與選用 Setup-cache.exe。一般 Setup 保持精簡配置。更新資源時使用新 URL、版本及雜湊並清理舊建置輸出。

```powershell
./scripts/Prepare-BundledImages.ps1 -SourceDirectory 'C:\images\7.1\raw' -ResourceVersion 7.1
$env:BundledImagesSource = (Resolve-Path './artifacts/bundled-images').Path
dotnet tool restore
dotnet cake publish.cake
```


## 原始碼

- [`scripts/Prepare-BundledImages.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Prepare-BundledImages.ps1)
- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## 原始設計及驗證記錄

- [`bundled-images.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.md)
- [`bundled-images.zh-CN.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.zh-CN.md)

## 另請參閱

- [維護者指南](./index.md)
