---
title: "Схема базы и предварительно скомпилированные запросы"
description: "Приложение вызывает DatabaseSchema.Upgrade до создания пула EF и обновляет SQLite сгенерированным SQL. Schema создаёт SQL, реестр миграций и отпечатки; Model — модели EF, аксессоры и перехватчики запросов."
order: 5
---

# Схема базы и предварительно скомпилированные запросы

Приложение вызывает DatabaseSchema.Upgrade до создания пула EF и обновляет SQLite сгенерированным SQL. Schema создаёт SQL, реестр миграций и отпечатки; Model — модели EF, аксессоры и перехватчики запросов.

## Генерация и проверка

Перегенерируйте после изменения миграций, сущностей, запросов или EF. Пустой контекст Schema читает существующие миграции; новые производственные миграции создавайте в среде с моделью и полным снимком истории. Сохраняйте опубликованные ID.

```powershell
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- .
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --check
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --verify
./scripts/Generate-DatabaseAot.ps1
./scripts/Generate-DatabaseAot.ps1 -Check -Native
```


## Обновление при запуске

Обновление получает немедленную транзакцию записи на непулированном соединении, проверяет __EFMigrationsHistory как полный префикс известной последовательности. Проверяет хеш каждого SQL, выполняет и регистрирует миграции, запускает foreign_key_check до фиксации. Ошибки откатывают транзакцию; неизвестная история сохраняется. Артефакты генерируют службы проектирования EF с централизованными версиями.


## Исходный код

- [`scripts/Generate-DatabaseAot.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Generate-DatabaseAot.ps1)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model)

## Исходный проект и записи проверки

- [`database-aot.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/database-aot.md)

## См. также

- [Руководства сопровождающих](./index.md)
