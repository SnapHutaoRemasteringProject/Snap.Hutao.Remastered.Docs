---
title: "Bundle image snapshots"
description: "The installer can include a read-only `BundledImages` directory. The resource version is independent of the application version; MSIX and Setup retain their application identity. Images resolve from cache, installed snapshot, then network."
order: 3
---

# Bundle image snapshots

The installer can include a read-only `BundledImages` directory. The resource version is independent of the application version; MSIX and Setup retain their application identity. Images resolve from cache, installed snapshot, then network.

## Prepare resources

Use `raw/<category>/<filename>` or `<category>/<filename>` inside the archive. Upload the complete 7z to an immutable HTTPS URL and calculate its SHA-256. Configure all three GitHub Actions Variables together.

```powershell
(Get-FileHash -LiteralPath 'C:\Archive\Downloads\7.1.7z' -Algorithm SHA256).Hash
```

| Variable | Value |
| --- | --- |
| `BUNDLED_IMAGES_URL` | HTTPS URL |
| `BUNDLED_IMAGES_VERSION` | `7.1` |
| `BUNDLED_IMAGES_SHA256` | SHA-256 |

## Local build

CI validates the archive digest, generates manifest.json, and includes resources in MSIX and optional Setup-cache.exe. Standard Setup retains its lightweight layout. Use a new URL, version, and digest for updates, and clean previous build outputs.

```powershell
./scripts/Prepare-BundledImages.ps1 -SourceDirectory 'C:\images\7.1\raw' -ResourceVersion 7.1
$env:BundledImagesSource = (Resolve-Path './artifacts/bundled-images').Path
dotnet tool restore
dotnet cake publish.cake
```


## Source

- [`scripts/Prepare-BundledImages.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Prepare-BundledImages.ps1)
- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## Original design and validation records

- [`bundled-images.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.md)
- [`bundled-images.zh-CN.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.zh-CN.md)

## See also

- [Maintainer guides](./index.md)
