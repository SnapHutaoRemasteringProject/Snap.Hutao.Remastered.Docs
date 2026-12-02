---
title: "データベース スキーマと事前コンパイル クエリ"
description: "アプリは EF コンテキスト プール作成前に DatabaseSchema.Upgrade を呼び出し、生成済み SQL で SQLite を更新します。Schema は SQL、移行登録、フィンガープリント、Model は EF モデル、アクセサー、クエリ インターセプターを生成します。"
order: 5
---

# データベース スキーマと事前コンパイル クエリ

アプリは EF コンテキスト プール作成前に DatabaseSchema.Upgrade を呼び出し、生成済み SQL で SQLite を更新します。Schema は SQL、移行登録、フィンガープリント、Model は EF モデル、アクセサー、クエリ インターセプターを生成します。

## 生成と検証

移行、エンティティ、クエリ、EF バージョン変更後に生成します。Schema の空設計コンテキストは既存移行の読み取り用です。新規移行は本番モデルと履歴スナップショットを含む設計環境で作成します。公開済み移行 ID を保持します。

```powershell
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- .
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --check
dotnet run --project src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema -c Debug -- . --verify
./scripts/Generate-DatabaseAot.ps1
./scripts/Generate-DatabaseAot.ps1 -Check -Native
```


## 実行時アップグレード

アップグレーダーは非プール接続で即時書き込みトランザクションを取得し、__EFMigrationsHistory が既知の順序の完全な接頭辞か検証します。SQL のダイジェストを検証して実行・登録し、コミット前に foreign_key_check を実行します。失敗時はロールバックし、不明履歴は保持します。EF 設計サービスでモデルとクエリを生成し、中央パッケージ管理に合わせます。


## ソース コード

- [`scripts/Generate-DatabaseAot.ps1`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/scripts/Generate-DatabaseAot.ps1)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Schema)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Database.Model)

## 元の設計と検証記録

- [`database-aot.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/database-aot.md)

## 関連項目

- [メンテナー ガイド](./index.md)
