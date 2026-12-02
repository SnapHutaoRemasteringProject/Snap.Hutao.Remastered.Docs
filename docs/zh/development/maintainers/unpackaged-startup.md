---
title: "非打包应用的登录启动"
description: "非打包版通过 Windows 计划任务实现登录启动。`UnpackagedStartupTask` 生成 XML，使用系统目录中的 schtasks.exe 创建或更新任务；MSIX 版沿用原生接口。"
order: 7
---

# 非打包应用的登录启动

非打包版通过 Windows 计划任务实现登录启动。`UnpackagedStartupTask` 生成 XML，使用系统目录中的 schtasks.exe 创建或更新任务；MSIX 版沿用原生接口。

## 任务定义

任务名称为 `\Hutao\Autorun for <username>`。触发器及执行主体绑定当前用户 SID，登录类型为 InteractiveToken。执行当前 EXE，工作目录为其所在目录。LeastPrivilege 和 HighestAvailable 对应普通与提升权限。注册或更新需管理员权限，成功后持久化设置；失败恢复界面状态。通过 `UnpackagedStartupTaskTest` 验证 XML、参数、路径及清理行为。


## 原始设计及验证记录

- [`unpackaged-startup.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/unpackaged-startup.md)

## 另请参阅

- [维护者指南](./index.md)
