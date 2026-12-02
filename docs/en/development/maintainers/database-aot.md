---
title: "Maintain database schema and precompiled queries"
description: "The application calls DatabaseSchema.Upgrade before creating the EF context pool and upgrades SQLite with generated SQL. Schema produces SQL, migration registrations, and fingerprints; Model generates EF models, accessors, and query interceptors."
order: 5
---

# Maintain database schema and precompiled queries

The application calls DatabaseSchema.Upgrade before creating the EF context pool and upgrades SQLite with generated SQL. Schema produces SQL, migration registrations, and fingerprints; Model generates EF models, accessors, and query interceptors.

## Generate and verify

Regenerate after changes to migrations, entities, queries, or EF versions. The empty Schema design context reads existing migrations; create production migrations with a design environment containing the production model and full history snapshot. Preserve published migration IDs.

```powershell
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- .
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --check
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --verify
./scripts/Generate-DatabaseAot.ps1
./scripts/Generate-DatabaseAot.ps1 -Check -Native
```


## Runtime upgrade

The upgrader obtains an immediate write transaction on a non-pooled connection, reads __EFMigrationsHistory, and checks for a complete prefix of the known sequence. It validates each SQL digest, executes and registers migrations, and runs foreign_key_check before commit. Failures roll back the transaction; unknown histories remain unchanged. EF design services generate model and query artifacts with versions aligned to central package management.


## Source

- [`scripts/Generate-DatabaseAot.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Generate-DatabaseAot.ps1)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model)

## Original design and validation records

- [`database-aot.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/database-aot.md)

## See also

- [Maintainer guides](./index.md)
