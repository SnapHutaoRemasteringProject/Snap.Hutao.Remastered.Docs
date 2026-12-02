---
title: "メタデータ サービスとバイナリ バンドル"
description: "IMetadataService は keyed IMetadataProvider インスタンス、初期化、選択、フォールバック、切り替え、キャッシュ無効化を管理します。GitMetadataProvider は JSON、ProtoMetadataProvider は protobuf-net コントラクトで言語別バンドルを読み取ります。"
order: 6
---

# メタデータ サービスとバイナリ バンドル

IMetadataService は keyed IMetadataProvider インスタンス、初期化、選択、フォールバック、切り替え、キャッシュ無効化を管理します。GitMetadataProvider は JSON、ProtoMetadataProvider は protobuf-net コントラクトで言語別バンドルを読み取ります。

## ダウンロードと更新

HTTP パスは `{apiRoot}/static/metadata/GenshinMetadata.{locale}.hutaobin` で、IV と AES-256-CBC 暗号化 zlib 圧縮 protobuf を含みます。GenshinVersionSchedule は時刻からバージョンを計算します。一致するローカル版はすぐ読み込みバックグラウンドで ETag を確認し、異なる場合は確認後に読み込みます。304 は再利用、200 は検証・デコード・置換・派生キャッシュ無効化です。


## コントラクトとテスト

protobuf-net のフィールド番号を生成側コントラクトと一致させます。MetadataCache はソース、言語、世代でキーを区別し、古い書き込みを防ぎます。wire コントラクトを生成側と同時に発行します。バージョン交渉案は設計履歴を参照してください。デコード失敗、世代、カテゴリ、HTTP 更新をテストします。

```powershell
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx --filter "FullyQualifiedName~Metadata"
```


## ソース コード

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs)

## 元の設計と検証記録

- [`proto-metadata.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/proto-metadata.md)

## 関連項目

- [メンテナー ガイド](./index.md)
