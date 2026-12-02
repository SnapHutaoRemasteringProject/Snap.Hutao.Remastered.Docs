---
title: "中繼資料服務與二進位資源套件"
description: "`IMetadataService` 管理 keyed `IMetadataProvider` 執行個體，負責初始化、選源、回退、切換與快取失效。GitMetadataProvider 讀取 JSON；ProtoMetadataProvider 使用 protobuf-net 合約讀取各語言二進位資源套件。"
order: 6
---

# 中繼資料服務與二進位資源套件

`IMetadataService` 管理 keyed `IMetadataProvider` 執行個體，負責初始化、選源、回退、切換與快取失效。GitMetadataProvider 讀取 JSON；ProtoMetadataProvider 使用 protobuf-net 合約讀取各語言二進位資源套件。

## 下載與重新整理

HTTP 路徑為 `{apiRoot}/static/metadata/GenshinMetadata.{locale}.hutaobin`，格式為 IV 與 AES-256-CBC 加密的 zlib 壓縮 protobuf。`GenshinVersionSchedule` 依時間計算遊戲版本。版本相符時讀取本機套件並於背景 ETag 檢查；版本相異時先檢查再載入。304 重用本機內容；200 驗證、解碼並取代，清理衍生快取。


## 合約與測試

維護 protobuf-net 欄位編號與生產者合約一致。`MetadataCache` 以來源、語言及世代區分索引鍵，防止舊工作寫入新快取。伺服器與用戶端同步發佈 wire 合約；版本交涉參閱歷史設計。執行中繼資料測試，涵蓋解碼錯誤、快取世代、類別及 HTTP 更新。

```powershell
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx --filter "FullyQualifiedName~Metadata"
```


## 原始碼

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs)

## 原始設計及驗證記錄

- [`proto-metadata.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/proto-metadata.md)

## 另請參閱

- [維護者指南](./index.md)
