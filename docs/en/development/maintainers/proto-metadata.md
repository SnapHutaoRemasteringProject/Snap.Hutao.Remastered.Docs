---
title: "Metadata services and binary bundles"
description: "IMetadataService manages keyed IMetadataProvider instances, initialization, selection, fallback, switching, and cache invalidation. GitMetadataProvider reads JSON; ProtoMetadataProvider reads language-specific binary bundles using protobuf-net contracts."
order: 6
---

# Metadata services and binary bundles

IMetadataService manages keyed IMetadataProvider instances, initialization, selection, fallback, switching, and cache invalidation. GitMetadataProvider reads JSON; ProtoMetadataProvider reads language-specific binary bundles using protobuf-net contracts.

## Download and refresh

The HTTP path is `{apiRoot}/static/metadata/GenshinMetadata.{locale}.hutaobin`, containing an IV and AES-256-CBC encrypted zlib-compressed protobuf. GenshinVersionSchedule determines the current game version from time. Matching local versions load immediately with a background ETag check; differing versions wait for the check before loading. 304 reuses local content; 200 validates, decodes, replaces, and invalidates derived caches.


## Contracts and tests

Keep protobuf-net field numbers aligned with the producer contract. MetadataCache keys distinguish source, language, and generation to prevent stale writes. Ship the wire contract in lockstep with the producer; the original design records the version negotiation proposal. Test decode failures, cache generations, category coverage, and HTTP refresh.

```powershell
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx --filter "FullyQualifiedName~Metadata"
```


## Source

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs)

## Original design and validation records

- [`proto-metadata.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/proto-metadata.md)

## See also

- [Maintainer guides](./index.md)
