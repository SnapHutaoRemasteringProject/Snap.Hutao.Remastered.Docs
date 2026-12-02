---
title: "Службы метаданных и двоичные пакеты"
description: "IMetadataService управляет keyed IMetadataProvider, инициализацией, выбором, резервированием, переключением и кешем. GitMetadataProvider читает JSON; ProtoMetadataProvider читает языковые пакеты с контрактами protobuf-net."
order: 6
---

# Службы метаданных и двоичные пакеты

IMetadataService управляет keyed IMetadataProvider, инициализацией, выбором, резервированием, переключением и кешем. GitMetadataProvider читает JSON; ProtoMetadataProvider читает языковые пакеты с контрактами protobuf-net.

## Загрузка и обновление

HTTP-путь: `{apiRoot}/static/metadata/GenshinMetadata.{locale}.hutaobin`, IV и зашифрованный AES-256-CBC protobuf со сжатием zlib. GenshinVersionSchedule определяет версию по времени. Совпадающая локальная версия загружается сразу с фоновой проверкой ETag; при различии сначала выполняется проверка. 304 переиспользует содержимое, 200 проверяет, декодирует, заменяет и очищает производный кеш.


## Контракты и тесты

Согласуйте номера полей protobuf-net с производителем. Ключи MetadataCache различают источник, язык и поколение, предотвращая устаревшие записи. Выпускайте wire-контракт синхронно с производителем; предложение согласования версий находится в истории. Тестируйте ошибки декодирования, поколения, категории и HTTP-обновление.

```powershell
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx --filter "FullyQualifiedName~Metadata"
```


## Исходный код

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs)

## Исходный проект и записи проверки

- [`proto-metadata.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/proto-metadata.md)

## См. также

- [Руководства сопровождающих](./index.md)
