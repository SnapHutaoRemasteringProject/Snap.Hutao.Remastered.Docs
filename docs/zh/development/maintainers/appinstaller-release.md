---
title: "发布渠道与应用更新"
description: "正式版、Alpha 和 Canary 使用各自的 MSIX 包身份与频道。Windows 根据包身份、发布者、签名和版本完成安装与升级。正式版 App Installer 地址为下方链接。"
order: 2
---

# 发布渠道与应用更新

正式版、Alpha 和 Canary 使用各自的 MSIX 包身份与频道。Windows 根据包身份、发布者、签名和版本完成安装与升级。正式版 App Installer 地址为下方链接。

## 安装产物

正式版使用 `E8B6E2B3-D2A0-4435-A81D-2A16AAF405C8`、Publisher `CN=SnapHutaoRemasteringProject`。发布签名证书与 Publisher 匹配。使用 App Installer 关联更新源；独立 MSIX 可通过应用内 Windows 部署 API 更新；旧 EXE 安装版使用 Setup 更新。

- [Publish App Installer](https://package.snaphutaorp.org/Publish/Snap.Hutao.Remastered.Publish.x64.appinstaller)
- `Snap.Hutao.Remastered-<version>.msix`
- `Snap.Hutao.Remastered-<version>-Setup.exe`
- `Snap.Hutao.Remastered-<version>-Setup-cache.exe`

## 发布工作流

Publish 与 Alpha 上传到各自的 R2 频道。先上传并校验版本目录内的已签名 MSIX、证书和依赖，再替换固定的 `.appinstaller`，完成验证后清理同频道的旧版本。Canary 生成 CI 工件。Native AOT PDB 单独上传 Sentry 并保留 Actions 符号工件。发布测试覆盖 App Installer 安装、独立 MSIX 安装、EXE 更新与用户数据保留。


## 源代码

- [`publish.cake`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/publish.cake)

## 原始设计及验证记录

- [`appinstaller-release.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/appinstaller-release.md)

## 另请参阅

- [维护者指南](./index.md)
