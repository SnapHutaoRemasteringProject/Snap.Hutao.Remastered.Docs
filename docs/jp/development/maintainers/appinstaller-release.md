---
title: "リリース チャネルとアプリ更新"
description: "Publish、Alpha、Canary は個別の MSIX ID とチャネルを使用します。Windows は ID、発行元、署名、バージョンに従ってインストールと更新を行います。"
order: 2
---

# リリース チャネルとアプリ更新

Publish、Alpha、Canary は個別の MSIX ID とチャネルを使用します。Windows は ID、発行元、署名、バージョンに従ってインストールと更新を行います。

## インストール成果物

Publish の ID は `E8B6E2B3-D2A0-4435-A81D-2A16AAF405C8`、Publisher は `CN=SnapHutaoRemasteringProject` です。署名証明書を Publisher と一致させます。App Installer は更新元を関連付け、単体 MSIX は Windows 配置 API、従来の EXE は Setup で更新します。

- [Publish App Installer](https://package.snaphutaorp.org/Publish/Snap.Hutao.Remastered.Publish.x64.appinstaller)
- `Snap.Hutao.Remastered-<version>.msix`
- `Snap.Hutao.Remastered-<version>-Setup.exe`
- `Snap.Hutao.Remastered-<version>-Setup-cache.exe`

## 発行ワークフロー

Publish と Alpha は個別の R2 チャネルにアップロードします。バージョン ディレクトリ内の署名済み MSIX、証明書、依存関係を検証し、固定 `.appinstaller` を置き換え、検証後に旧版を整理します。Canary は CI 成果物を生成します。Native AOT PDB は Sentry と Actions シンボル成果物に保存します。各インストール方式とデータ保持をテストします。


## ソース コード

- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## 元の設計と検証記録

- [`appinstaller-release.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/appinstaller-release.md)

## 関連項目

- [メンテナー ガイド](./index.md)
