---
title: "插件架构"
description: "SDK 2.0 使用 Windows Runtime (WinRT) 作为宿主与插件的应用程序二进制接口 (ABI)。C# Native AOT 与 C++/WinRT 插件共享契约和包格式。"
dir:
  order: 11
---

# 插件架构

SDK 2.0 使用 Windows Runtime (WinRT) 作为宿主与插件的应用程序二进制接口 (ABI)。C# Native AOT 与 C++/WinRT 插件共享契约和包格式。

## 概述

核心接口由 MIDL 将 `HutaoPlugin.idl` 编译为 `Contracts.winmd`；业务接口由 CsWinRT Authoring 生成 `Services.winmd`。WinMD 是 Windows Runtime 元数据，描述接口、参数与类型。C# 使用 CsWinRT 生成投影，C++ 使用 C++/WinRT 生成头文件或模块。C# Native AOT 将代码提前编译为原生 DLL。宿主通过 `LoadLibraryExW` 加载 DLL，并调用 `HutaoPluginCreate` 获取 `IHutaoPlugin`。
```text
HutaoPlugin.idl → MIDL → Contracts.winmd
C# Authoring → Services.winmd
         ↓
CsWinRT / C++/WinRT → native DLL → PluginPack → .hutao
         ↓
Host → HutaoPluginCreate → IHutaoPlugin → IPluginContext
```

## 生命周期

| 成员 | 描述 |
| --- | --- |
| `OnLoad(context)` | 获取上下文、注册默认设置及初始贡献。 |
| `OnInstall()` | 新包哈希首次安装时执行；使用幂等操作初始化私有数据。 |
| `OnEnable()` | 注册视图、导航和命令；成功后公开贡献。 |
| `OnDisable()` | 撤销贡献、解除事件订阅、取消插件工作并释放会话对象。 |
| `OnUninstall()` | 卸载活动实例时，在 OnDisable 后清理插件业务数据；默认保留用户数据。 |

生命周期由宿主的 UI STA（单线程单元）调用。`OnLoad` 成功后可执行 `OnInstall`，随后调用 `OnEnable`。禁用时宿主撤销贡献；DLL 映射保留到进程退出。卸载已禁用包时直接移除包文件。视图工厂按导航请求创建 UI，离开视图时宿主调用 `OnClosing`，然后移除控件树。

## 说明

在 UI 线程获取 `CaptureDispatcher()`（C++ 为 `context.Dispatcher()`），将调度器保存到后台任务。后台处理普通数据，通过 `InvokeAsync` 在 UI 上运行回调。C# WinUI 异步事件使用 `RunOnUiAsync` 建立插件运行时的同步上下文；该方法要求从 UI 线程进入。宿主和 Native AOT 插件各自拥有托管运行时，同步上下文也各自独立。

插件以宿主进程权限执行原生代码。能力声明用于 SDK 服务的授权检查；文件哈希用于完整性验证。安装来自可信发布者的包。使用 `PackageDirectory` 读取随包分发的资源，使用 `DataDirectory` 保存插件私有持久化文件。

## 源代码

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs)

## 另请参阅

- [API 参考](./PluginSDK2-API.md)
- [插件包格式](./PluginSDK2-Packages.md)
- [定义宿主服务](./PluginSDK2-Authoring.md)
