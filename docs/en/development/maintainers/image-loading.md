---
title: "Image cache and loading pipeline"
description: "CachedImage uses the SHA-1 of the original URL as its writable cache key and resolves bundled resources by relative resource path. Lookup proceeds through cache, installed resources, and network."
order: 4
---

# Image cache and loading pipeline

CachedImage uses the SHA-1 of the original URL as its writable cache key and resolves bundled resources by relative resource path. Lookup proceeds through cache, installed resources, and network.

## Read and recover

CachedImageResource records file, modification time, and length. A decoding failure identifies the failed file version and triggers one recovery. Per-hash locks coordinate downloads, derived images, and ZIP imports. ImageCacheDownloadOperation writes a temporary file and replaces the destination after successful copying and closing. HTTP retries, redirects, and decode recovery are separate stages.


## Remove duplicate cache files

Deduplication compares resource path, length, and SHA-256 and revalidates the installed file. Different bytes, unknown sources, unreadable files, and theme-derived images are retained. Regression tests cover cache hits, corrupt cache, bundled resources, downloads, and cancellation.


## Source

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs)

## Original design and validation records

- [`image-loading.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/image-loading.md)

## See also

- [Maintainer guides](./index.md)
