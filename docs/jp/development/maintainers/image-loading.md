---
title: "画像キャッシュと読み込み"
description: "CachedImage は元 URL の SHA-1 を書き込み可能キャッシュ キーに使用し、相対パスで同梱リソースを解決します。キャッシュ、インストール済みリソース、ネットワークの順です。"
order: 4
---

# 画像キャッシュと読み込み

CachedImage は元 URL の SHA-1 を書き込み可能キャッシュ キーに使用し、相対パスで同梱リソースを解決します。キャッシュ、インストール済みリソース、ネットワークの順です。

## 読み取りと復旧

CachedImageResource はファイル、更新時刻、長さを記録します。デコード失敗時に対象バージョンを識別し、1 回復旧します。ハッシュごとのロックはダウンロード、派生画像、ZIP インポートを調整します。ImageCacheDownloadOperation は一時ファイルへ書き込み、コピーとクローズ後に置き換えます。HTTP 再試行、リダイレクト、デコード復旧は別段階です。


## 重複キャッシュの削除

重複削除はパス、長さ、SHA-256 を比較してインストール ファイルを再検証します。異なるバイト、不明なソース、読み取りできないファイル、テーマ派生画像は保持されます。回帰テストはキャッシュ、破損、同梱リソース、ダウンロード、キャンセルを対象にします。


## ソース コード

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs)

## 元の設計と検証記録

- [`image-loading.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/image-loading.md)

## 関連項目

- [メンテナー ガイド](./index.md)
