---
title: "Pelihara skema database dan query prakompilasi"
description: "Aplikasi memanggil DatabaseSchema.Upgrade sebelum membuat pool konteks EF dan memperbarui SQLite dengan SQL hasil generator. Schema menghasilkan SQL, registrasi migrasi, fingerprint; Model menghasilkan model EF, accessor, interceptor query."
order: 5
---

# Pelihara skema database dan query prakompilasi

Aplikasi memanggil DatabaseSchema.Upgrade sebelum membuat pool konteks EF dan memperbarui SQLite dengan SQL hasil generator. Schema menghasilkan SQL, registrasi migrasi, fingerprint; Model menghasilkan model EF, accessor, interceptor query.

## Generate dan verifikasi

Generate ulang setelah perubahan migrasi, entitas, query, atau versi EF. Konteks desain kosong Schema membaca migrasi lama; buat migrasi produksi dengan lingkungan desain berisi model produksi dan snapshot riwayat lengkap. Pertahankan ID migrasi yang telah diterbitkan.

```powershell
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- .
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --check
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --verify
./scripts/Generate-DatabaseAot.ps1
./scripts/Generate-DatabaseAot.ps1 -Check -Native
```


## Upgrade runtime

Upgrader memperoleh transaksi tulis immediate pada koneksi non-pool, membaca __EFMigrationsHistory, memeriksa prefix lengkap urutan dikenal. Validasi digest SQL, eksekusi dan registrasi, jalankan foreign_key_check sebelum commit. Kegagalan rollback transaksi; riwayat tak dikenal dipertahankan. Layanan desain EF menghasilkan artefak model dan query dengan versi sesuai pengelolaan paket pusat.


## Kode sumber

- [`scripts/Generate-DatabaseAot.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Generate-DatabaseAot.ps1)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model)

## Desain awal dan catatan validasi

- [`database-aot.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/database-aot.md)

## Lihat juga

- [Panduan pengelola](./index.md)
