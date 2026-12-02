---
title: "Каналы выпуска и обновление приложения"
description: "Publish, Alpha и Canary используют отдельные идентификаторы MSIX и каналы. Windows устанавливает и обновляет пакеты по идентификатору, издателю, подписи и версии."
order: 2
---

# Каналы выпуска и обновление приложения

Publish, Alpha и Canary используют отдельные идентификаторы MSIX и каналы. Windows устанавливает и обновляет пакеты по идентификатору, издателю, подписи и версии.

## Артефакты установки

Publish использует `E8B6E2B3-D2A0-4435-A81D-2A16AAF405C8` и Publisher `CN=SnapHutaoRemasteringProject`. Сертификат соответствует Publisher. App Installer привязывает источник обновлений; отдельный MSIX обновляется через API развёртывания Windows, старый EXE — через Setup.

- [Publish App Installer](https://package.snaphutaorp.org/Publish/Snap.Hutao.Remastered.Publish.x64.appinstaller)
- `Snap.Hutao.Remastered-<version>.msix`
- `Snap.Hutao.Remastered-<version>-Setup.exe`
- `Snap.Hutao.Remastered-<version>-Setup-cache.exe`

## Процесс публикации

Publish и Alpha загружаются в отдельные каналы R2. Загрузите и проверьте подписанный MSIX, сертификат и зависимости, замените постоянный `.appinstaller`, затем очистите старые версии. Canary создаёт артефакты CI. PDB Native AOT загружаются в Sentry и сохраняются в Actions. Проверьте App Installer, отдельный MSIX, обновление EXE и сохранность данных.


## Исходный код

- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## Исходный проект и записи проверки

- [`appinstaller-release.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/appinstaller-release.md)

## См. также

- [Руководства сопровождающих](./index.md)
