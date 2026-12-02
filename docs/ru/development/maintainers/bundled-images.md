---
title: "Включение снимков изображений"
description: "Установщик может содержать каталог `BundledImages` только для чтения. Версия ресурсов независима от версии приложения, идентификаторы сохраняются. Поиск: кеш, установленный снимок, сеть."
order: 3
---

# Включение снимков изображений

Установщик может содержать каталог `BundledImages` только для чтения. Версия ресурсов независима от версии приложения, идентификаторы сохраняются. Поиск: кеш, установленный снимок, сеть.

## Подготовка ресурсов

Архив имеет структуру `raw/<category>/<filename>` или `<category>/<filename>`. Загрузите полный 7z на постоянный HTTPS URL, вычислите SHA-256 и задайте три переменные GitHub Actions.

```powershell
(Get-FileHash -LiteralPath 'C:\Archive\Downloads\7.1.7z' -Algorithm SHA256).Hash
```

| Variable | Value |
| --- | --- |
| `BUNDLED_IMAGES_URL` | HTTPS URL |
| `BUNDLED_IMAGES_VERSION` | `7.1` |
| `BUNDLED_IMAGES_SHA256` | SHA-256 |

## Локальная сборка

CI проверяет хеш архива, формирует manifest.json и включает ресурсы в MSIX и необязательный Setup-cache.exe. Обычный Setup остаётся компактным. Для обновлений используйте новый URL, версию и хеш, очищайте старые выходные файлы.

```powershell
./scripts/Prepare-BundledImages.ps1 -SourceDirectory 'C:\images\7.1\raw' -ResourceVersion 7.1
$env:BundledImagesSource = (Resolve-Path './artifacts/bundled-images').Path
dotnet tool restore
dotnet cake publish.cake
```


## Исходный код

- [`scripts/Prepare-BundledImages.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Prepare-BundledImages.ps1)
- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## Исходный проект и записи проверки

- [`bundled-images.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.md)
- [`bundled-images.zh-CN.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/bundled-images.zh-CN.md)

## См. также

- [Руководства сопровождающих](./index.md)
