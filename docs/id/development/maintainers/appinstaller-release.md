---
title: "Kanal rilis dan pembaruan aplikasi"
description: "Publish, Alpha, dan Canary memakai identitas MSIX serta kanal terpisah. Windows menginstal dan memperbarui paket berdasarkan identitas, penerbit, tanda tangan, dan versi."
order: 2
---

# Kanal rilis dan pembaruan aplikasi

Publish, Alpha, dan Canary memakai identitas MSIX serta kanal terpisah. Windows menginstal dan memperbarui paket berdasarkan identitas, penerbit, tanda tangan, dan versi.

## Artefak instalasi

Publish memakai `E8B6E2B3-D2A0-4435-A81D-2A16AAF405C8` dan Publisher `CN=SnapHutaoRemasteringProject`. Cocokkan sertifikat dengan Publisher. App Installer mengaitkan sumber pembaruan; MSIX mandiri dapat diperbarui melalui API deployment Windows; instalasi EXE lama memakai Setup.

- [Publish App Installer](https://package.snaphutaorp.org/Publish/Snap.Hutao.Remastered.Publish.x64.appinstaller)
- `Snap.Hutao.Remastered-<version>.msix`
- `Snap.Hutao.Remastered-<version>-Setup.exe`
- `Snap.Hutao.Remastered-<version>-Setup-cache.exe`

## Alur penerbitan

Publish dan Alpha mengunggah ke kanal R2 terpisah. Unggah dan validasi MSIX bertanda tangan, sertifikat, dan dependensi, ganti `.appinstaller` tetap, lalu bersihkan versi lama. Canary membuat artefak CI. PDB Native AOT diunggah ke Sentry dan disimpan sebagai artefak simbol Actions. Uji App Installer, MSIX mandiri, pembaruan EXE, serta retensi data.


## Kode sumber

- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## Desain awal dan catatan validasi

- [`appinstaller-release.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/appinstaller-release.md)

## Lihat juga

- [Panduan pengelola](./index.md)
