---
title: "维护数据库架构与预编译查询"
description: "应用在创建 EF 上下文池之前调用 `DatabaseSchema.Upgrade`，使用预生成 SQL 升级 SQLite。Schema 工具生成 SQL、迁移登记与指纹；Model 工具生成 EF 模型、访问器和查询拦截器。"
order: 5
---

# 维护数据库架构与预编译查询

应用在创建 EF 上下文池之前调用 `DatabaseSchema.Upgrade`，使用预生成 SQL 升级 SQLite。Schema 工具生成 SQL、迁移登记与指纹；Model 工具生成 EF 模型、访问器和查询拦截器。

## 生成与验证

在修改迁移、实体、查询或 EF 版本后，从仓库根目录生成产物。Schema 的空设计上下文用于读取现有迁移；新增生产迁移使用包含生产模型和完整历史快照的设计时环境。保留已经发布的迁移 ID。

```powershell
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- .
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --check
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --verify
./scripts/Generate-DatabaseAot.ps1
./scripts/Generate-DatabaseAot.ps1 -Check -Native
```


## 运行时升级

升级器使用非池化连接取得立即写事务，读取 `__EFMigrationsHistory`，验证历史为已知序列的完整前缀。逐条校验嵌入 SQL 的 SHA-256，执行并登记，提交前运行 foreign_key_check。失败时回滚整个事务；未知历史保持原样。模型和查询的编译产物由官方 EF 设计服务生成，版本与中央包管理同步。


## 源代码

- [`scripts/Generate-DatabaseAot.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Generate-DatabaseAot.ps1)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model)

## 原始设计及验证记录

- [`database-aot.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/database-aot.md)

## 另请参阅

- [维护者指南](./index.md)
