---
title: "将图片快照加入安装包"
description: "应用可随安装包提供只读 `BundledImages` 目录。资源版本独立于应用版本，MSIX 和 Setup 继续使用同一应用身份。缓存、安装快照、网络构成三级查找。"
order: 3
---

# 将图片快照加入安装包

应用可随安装包提供只读 `BundledImages` 目录。资源版本独立于应用版本，MSIX 和 Setup 继续使用同一应用身份。缓存、安装快照、网络构成三级查找。

## 准备资源

归档使用 `raw/<category>/<filename>` 或直接 `<category>/<filename>` 结构。上传完整 7z 到固定 HTTPS 下载地址，并计算归档的 SHA-256。将下面三项同时配置到 GitHub Actions Variables。

```powershell
(Get-FileHash -LiteralPath 'C:\Archive\Downloads\7.1.7z' -Algorithm SHA256).Hash
```

| Variable | Value |
| --- | --- |
| `BUNDLED_IMAGES_URL` | HTTPS URL |
| `BUNDLED_IMAGES_VERSION` | `7.1` |
| `BUNDLED_IMAGES_SHA256` | SHA-256 |

## 本地构建

CI 准备资源时校验归档哈希、生成 manifest.json 并放入 MSIX 与可选 Setup-cache.exe。普通 Setup 保留原有轻量布局。更新资源时使用新 URL、版本及哈希，清理旧构建输出。

```powershell
./scripts/Prepare-BundledImages.ps1 -SourceDirectory 'C:\images\7.1\raw' -ResourceVersion 7.1
$env:BundledImagesSource = (Resolve-Path './artifacts/bundled-images').Path
dotnet tool restore
dotnet cake publish.cake
```


## 源代码

- [`scripts/Prepare-BundledImages.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Prepare-BundledImages.ps1)
- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## 原始设计及验证记录

- [`bundled-images.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.md)
- [`bundled-images.zh-CN.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.zh-CN.md)

## 另请参阅

- [维护者指南](./index.md)
