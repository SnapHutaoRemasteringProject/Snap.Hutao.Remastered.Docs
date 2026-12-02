---
title: "發佈管道與應用程式更新"
description: "正式版、Alpha 與 Canary 使用各自的 MSIX 套件識別與管道。Windows 依套件識別、發行者、簽章和版本安裝及升級。"
order: 2
---

# 發佈管道與應用程式更新

正式版、Alpha 與 Canary 使用各自的 MSIX 套件識別與管道。Windows 依套件識別、發行者、簽章和版本安裝及升級。

## 安裝產物

正式版使用 `E8B6E2B3-D2A0-4435-A81D-2A16AAF405C8`、Publisher `CN=SnapHutaoRemasteringProject`。發佈憑證與 Publisher 相符。使用 App Installer 關聯更新來源；獨立 MSIX 可經應用程式 Windows 部署 API 更新；舊 EXE 使用 Setup 更新。

- [Publish App Installer](https://package.snaphutaorp.org/Publish/Snap.Hutao.Remastered.Publish.x64.appinstaller)
- `Snap.Hutao.Remastered-<version>.msix`
- `Snap.Hutao.Remastered-<version>-Setup.exe`
- `Snap.Hutao.Remastered-<version>-Setup-cache.exe`

## 發佈工作流程

Publish 與 Alpha 上傳至各自的 R2 管道。先上傳並驗證版本目錄內已簽署 MSIX、憑證及相依項，再取代固定 `.appinstaller`，驗證後清理舊版本。Canary 產生 CI 產物。Native AOT PDB 獨立上傳 Sentry 並保存 Actions 符號產物。測試涵蓋 App Installer、獨立 MSIX、EXE 更新及資料保留。


## 原始碼

- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## 原始設計及驗證記錄

- [`appinstaller-release.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/appinstaller-release.md)

## 另請參閱

- [維護者指南](./index.md)
