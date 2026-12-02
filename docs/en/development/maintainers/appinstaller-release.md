---
title: "Release channels and application updates"
description: "Publish, Alpha, and Canary use separate MSIX identities and channels. Windows installs and upgrades packages using identity, publisher, signature, and version."
order: 2
---

# Release channels and application updates

Publish, Alpha, and Canary use separate MSIX identities and channels. Windows installs and upgrades packages using identity, publisher, signature, and version.

## Installation artifacts

Publish uses `E8B6E2B3-D2A0-4435-A81D-2A16AAF405C8` and Publisher `CN=SnapHutaoRemasteringProject`. Match the signing certificate to Publisher. App Installer associates an update source; standalone MSIX can update through Windows deployment APIs; legacy EXE installations use Setup updates.

- [Publish App Installer](https://package.snaphutaorp.org/Publish/Snap.Hutao.Remastered.Publish.x64.appinstaller)
- `Snap.Hutao.Remastered-<version>.msix`
- `Snap.Hutao.Remastered-<version>-Setup.exe`
- `Snap.Hutao.Remastered-<version>-Setup-cache.exe`

## Publishing workflow

Publish and Alpha upload to separate R2 channels. Upload and validate signed MSIX, certificate, and dependencies in the version directory, replace the stable `.appinstaller`, then clean old versions after verification. Canary produces CI artifacts. Native AOT PDB files are uploaded to Sentry and retained as Actions symbol artifacts. Test App Installer, standalone MSIX, legacy EXE upgrades, and data retention.


## Source

- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## Original design and validation records

- [`appinstaller-release.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/appinstaller-release.md)

## See also

- [Maintainer guides](./index.md)
