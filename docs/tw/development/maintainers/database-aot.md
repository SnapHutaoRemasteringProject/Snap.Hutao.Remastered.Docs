---
title: "維護資料庫結構與預先編譯查詢"
description: "應用程式在建立 EF 內容集區前呼叫 `DatabaseSchema.Upgrade`，使用預先產生 SQL 升級 SQLite。Schema 工具產生 SQL、移轉登錄及指紋；Model 工具產生 EF 模型、存取子與查詢攔截器。"
order: 5
---

# 維護資料庫結構與預先編譯查詢

應用程式在建立 EF 內容集區前呼叫 `DatabaseSchema.Upgrade`，使用預先產生 SQL 升級 SQLite。Schema 工具產生 SQL、移轉登錄及指紋；Model 工具產生 EF 模型、存取子與查詢攔截器。

## 產生與驗證

修改移轉、實體、查詢或 EF 版本後，從根目錄產生產物。Schema 空設計內容用於讀取既有移轉；新增生產移轉使用包含生產模型與完整歷史快照的設計階段環境。保留已發佈的移轉 ID。

```powershell
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- .
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --check
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --verify
./scripts/Generate-DatabaseAot.ps1
./scripts/Generate-DatabaseAot.ps1 -Check -Native
```


## 執行階段升級

升級器使用非集區連線取得立即寫入交易，讀取 `__EFMigrationsHistory`，驗證歷史為已知序列完整前綴。逐一驗證 SQL SHA-256、執行並登錄，認可前執行 foreign_key_check。失敗復原整個交易；未知歷史保持原狀。模型及查詢產物由 EF 設計服務產生，版本與中央套件管理同步。


## 原始碼

- [`scripts/Generate-DatabaseAot.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Generate-DatabaseAot.ps1)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model)

## 原始設計及驗證記錄

- [`database-aot.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/database-aot.md)

## 另請參閱

- [維護者指南](./index.md)
