---
title: "图片缓存与加载流程"
description: "CachedImage 使用原始 URL 的 SHA-1 作为可写缓存键；安装资源快照通过相对资源路径解析。缓存命中、安装资源命中与网络请求依次执行。"
order: 4
---

# 图片缓存与加载流程

CachedImage 使用原始 URL 的 SHA-1 作为可写缓存键；安装资源快照通过相对资源路径解析。缓存命中、安装资源命中与网络请求依次执行。

## 读取与恢复

`CachedImageResource` 记录文件、修改时间与长度。解码失败时按该文件观察值识别失败版本并执行一次恢复；每个哈希的进程内锁协调下载、派生图与 ZIP 导入。网络下载通过 `ImageCacheDownloadOperation` 写同目录临时文件，复制成功并关闭流后原子替换。HTTP 重试、重定向与解码恢复属于不同阶段。


## 清理重复缓存

清理操作比较资源路径、长度和 SHA-256，并再次验证安装文件。字节不同、来源未知、无法读取及主题派生文件保留。回归测试覆盖有效缓存、损坏缓存、安装快照、网络下载及取消操作。


## 源代码

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageResourceBundle.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Core/Caching/ImageCacheDownloadOperation.cs)

## 原始设计及验证记录

- [`image-loading.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/image-loading.md)

## 另请参阅

- [维护者指南](./index.md)
