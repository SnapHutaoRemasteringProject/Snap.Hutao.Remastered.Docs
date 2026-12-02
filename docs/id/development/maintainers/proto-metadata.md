---
title: "Layanan metadata dan bundel biner"
description: "IMetadataService mengelola instans keyed IMetadataProvider, inisialisasi, pemilihan, fallback, switching, dan invalidasi cache. GitMetadataProvider membaca JSON; ProtoMetadataProvider membaca bundel biner per bahasa dengan kontrak protobuf-net."
order: 6
---

# Layanan metadata dan bundel biner

IMetadataService mengelola instans keyed IMetadataProvider, inisialisasi, pemilihan, fallback, switching, dan invalidasi cache. GitMetadataProvider membaca JSON; ProtoMetadataProvider membaca bundel biner per bahasa dengan kontrak protobuf-net.

## Unduh dan refresh

Path HTTP adalah `{apiRoot}/static/metadata/GenshinMetadata.{locale}.hutaobin`, berisi IV dan protobuf terkompresi zlib terenkripsi AES-256-CBC. GenshinVersionSchedule menentukan versi dari waktu. Versi lokal cocok dimuat segera dengan pemeriksaan ETag latar belakang; versi berbeda menunggu pemeriksaan. 304 memakai ulang konten, 200 memvalidasi, mendekode, mengganti, dan menginvalidasi cache turunan.


## Kontrak dan pengujian

Selaraskan nomor field protobuf-net dengan kontrak produsen. Kunci MetadataCache membedakan sumber, bahasa, dan generasi agar penulisan usang terhindar. Rilis wire contract serempak dengan produsen; proposal negosiasi versi ada di desain historis. Uji kegagalan decode, generasi cache, cakupan kategori, dan refresh HTTP.

```powershell
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx --filter "FullyQualifiedName~Metadata"
```


## Kode sumber

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs)

## Desain awal dan catatan validasi

- [`proto-metadata.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/proto-metadata.md)

## Lihat juga

- [Panduan pengelola](./index.md)
