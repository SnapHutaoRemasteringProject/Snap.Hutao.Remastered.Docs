---
title: "Bundel snapshot gambar"
description: "Installer dapat menyertakan direktori `BundledImages` hanya baca. Versi sumber daya terpisah dari versi aplikasi; identitas tetap. Urutan pencarian: cache, snapshot terinstal, jaringan."
order: 3
---

# Bundel snapshot gambar

Installer dapat menyertakan direktori `BundledImages` hanya baca. Versi sumber daya terpisah dari versi aplikasi; identitas tetap. Urutan pencarian: cache, snapshot terinstal, jaringan.

## Siapkan sumber daya

Gunakan struktur arsip `raw/<category>/<filename>` atau `<category>/<filename>`. Unggah 7z lengkap ke URL HTTPS tetap, hitung SHA-256, dan konfigurasi tiga GitHub Actions Variables bersama.

```powershell
(Get-FileHash -LiteralPath 'C:\Archive\Downloads\7.1.7z' -Algorithm SHA256).Hash
```

| Variable | Value |
| --- | --- |
| `BUNDLED_IMAGES_URL` | HTTPS URL |
| `BUNDLED_IMAGES_VERSION` | `7.1` |
| `BUNDLED_IMAGES_SHA256` | SHA-256 |

## Build lokal

CI memvalidasi digest arsip, membuat manifest.json, dan memasukkan sumber daya ke MSIX serta Setup-cache.exe opsional. Setup standar tetap ringan. Gunakan URL, versi, dan digest baru untuk pembaruan; bersihkan output lama.

```powershell
./scripts/Prepare-BundledImages.ps1 -SourceDirectory 'C:\images\7.1\raw' -ResourceVersion 7.1
$env:BundledImagesSource = (Resolve-Path './artifacts/bundled-images').Path
dotnet tool restore
dotnet cake publish.cake
```


## Kode sumber

- [`scripts/Prepare-BundledImages.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Prepare-BundledImages.ps1)
- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## Desain awal dan catatan validasi

- [`bundled-images.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.md)
- [`bundled-images.zh-CN.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.zh-CN.md)

## Lihat juga

- [Panduan pengelola](./index.md)
