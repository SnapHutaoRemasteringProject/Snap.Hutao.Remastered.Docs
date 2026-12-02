---
title: "圖片快取與載入流程"
description: "CachedImage 使用原始 URL 的 SHA-1 作為可寫快取索引鍵；安裝資源快照透過相對路徑解析。依序查詢快取、安裝資源及網路。"
order: 4
---

# 圖片快取與載入流程

CachedImage 使用原始 URL 的 SHA-1 作為可寫快取索引鍵；安裝資源快照透過相對路徑解析。依序查詢快取、安裝資源及網路。

## 讀取與復原

`CachedImageResource` 記錄檔案、修改時間與長度。解碼失敗時辨識失敗版本並執行一次復原；每個雜湊的程序內鎖協調下載、衍生圖與 ZIP 匯入。`ImageCacheDownloadOperation` 寫暫存檔，複製成功及關閉串流後取代。HTTP 重試、重新導向與解碼復原各屬不同階段。


## 清理重複快取

清理比較路徑、長度與 SHA-256 並再次驗證安裝檔案。位元組相異、來源未知、無法讀取及佈景主題衍生檔案保留。回歸測試涵蓋有效快取、損壞快取、快照、下載及取消。


## 原始碼

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs)

## 原始設計及驗證記錄

- [`image-loading.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/image-loading.md)

## 另請參閱

- [維護者指南](./index.md)
