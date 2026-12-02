---
title: "元数据服务与二进制资源包"
description: "`IMetadataService` 管理 keyed `IMetadataProvider` 实例，负责初始化、选源、回退、切换与缓存失效。GitMetadataProvider 读取 JSON；ProtoMetadataProvider 使用 protobuf-net 契约读取每种语言的二进制资源包。"
order: 6
---

# 元数据服务与二进制资源包

`IMetadataService` 管理 keyed `IMetadataProvider` 实例，负责初始化、选源、回退、切换与缓存失效。GitMetadataProvider 读取 JSON；ProtoMetadataProvider 使用 protobuf-net 契约读取每种语言的二进制资源包。

## 下载与刷新

HTTP 路径为 `{apiRoot}/static/metadata/GenshinMetadata.{locale}.hutaobin`，格式为 IV、AES-256-CBC 加密的 zlib 压缩 protobuf。`GenshinVersionSchedule` 根据时间计算当前游戏版本。版本匹配时立即读取本地包，并在后台通过 ETag 检查；版本不匹配时先执行检查再加载。304 复用本地内容；200 验证、解码并替换，清理派生缓存。


## 契约与测试

维护 protobuf-net 字段编号与生产者契约一致。`MetadataCache` 使用来源、语言及代际区分键，防止旧任务写入新代缓存。服务端与客户端同步发布 wire 契约；完整版本协商方案参见历史设计记录。运行元数据相关测试，覆盖解码错误、缓存代际、类别覆盖与 HTTP 更新。

```powershell
dotnet test src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx --filter "FullyQualifiedName~Metadata"
```


## 源代码

- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Proto/README.md)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/MetadataService.cs)
- [`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Metadata/Provider/Proto/ProtoMetadataProvider.cs)

## 原始设计及验证记录

- [`proto-metadata.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/proto-metadata.md)

## 另请参阅

- [维护者指南](./index.md)
