---
title: "Cache gambar dan pemuatan"
description: "CachedImage memakai SHA-1 URL asli sebagai kunci cache yang dapat ditulis dan menyelesaikan sumber daya bundel menurut path relatif. Pencarian melalui cache, sumber daya terinstal, lalu jaringan."
order: 4
---

# Cache gambar dan pemuatan

CachedImage memakai SHA-1 URL asli sebagai kunci cache yang dapat ditulis dan menyelesaikan sumber daya bundel menurut path relatif. Pencarian melalui cache, sumber daya terinstal, lalu jaringan.

## Baca dan pulihkan

CachedImageResource mencatat berkas, waktu perubahan, dan panjang. Kegagalan decode mengidentifikasi versi berkas dan memicu satu pemulihan. Lock per hash mengoordinasikan unduhan, gambar turunan, dan impor ZIP. ImageCacheDownloadOperation menulis berkas sementara dan mengganti tujuan setelah salin dan tutup berhasil. Retry HTTP, redirect, dan pemulihan decode merupakan tahap berbeda.


## Hapus duplikat cache

Deduplikasi membandingkan path, panjang, SHA-256, lalu memvalidasi ulang berkas terinstal. Byte berbeda, sumber tidak dikenal, berkas tak terbaca, dan gambar turunan tema dipertahankan. Uji cache valid, rusak, sumber daya bundel, unduhan, dan pembatalan.


## Kode sumber

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs)

## Desain awal dan catatan validasi

- [`image-loading.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/image-loading.md)

## Lihat juga

- [Panduan pengelola](./index.md)
