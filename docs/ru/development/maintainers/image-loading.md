---
title: "Кеш изображений и загрузка"
description: "CachedImage использует SHA-1 исходного URL как ключ кеша, ресурсы пакета разрешаются по относительному пути. Поиск идёт через кеш, установленные ресурсы и сеть."
order: 4
---

# Кеш изображений и загрузка

CachedImage использует SHA-1 исходного URL как ключ кеша, ресурсы пакета разрешаются по относительному пути. Поиск идёт через кеш, установленные ресурсы и сеть.

## Чтение и восстановление

CachedImageResource хранит файл, время изменения и длину. Ошибка декодирования определяет версию файла и запускает однократное восстановление. Блокировки по хешу координируют загрузку, производные изображения и ZIP. ImageCacheDownloadOperation пишет во временный файл и заменяет целевой после копирования и закрытия. Повторы HTTP, перенаправления и восстановление декодирования — отдельные этапы.


## Удаление дубликатов кеша

Удаление дубликатов сравнивает путь, длину и SHA-256, повторно проверяет установленный файл. Различные байты, неизвестные источники, нечитаемые файлы и производные темы сохраняются. Тестируйте кеш, повреждение, ресурсы пакета, загрузку и отмену.


## Исходный код

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs)

## Исходный проект и записи проверки

- [`image-loading.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/image-loading.md)

## См. также

- [Руководства сопровождающих](./index.md)
