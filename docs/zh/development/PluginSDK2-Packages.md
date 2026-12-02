---
title: "插件包格式"
description: "`.hutao` 是 ZIP 格式的插件包。根目录包含 `manifest.json`，清单记录插件标识、版本、运行时、能力和文件的 SHA-256 摘要。"
dir:
  order: 14
---

# 插件包格式

`.hutao` 是 ZIP 格式的插件包。根目录包含 `manifest.json`，清单记录插件标识、版本、运行时、能力和文件的 SHA-256 摘要。

## 示例

编辑模板清单 `manifest.template.json`。打包器读取暂存目录，为每个普通文件生成 `files`（path、sha256），并写入最终包根目录的 `manifest.json`。下面是 C# 编译型 XAML 模板的完整清单示例。
```json
{
  "schemaVersion": 2,
  "id": "Example.MyPlugin",
  "name": "My Plugin",
  "version": {
    "major": 1,
    "minor": 0,
    "patch": 0
  },
  "author": [
    "Example Author"
  ],
  "description": "Compiled WinUI XAML SDK2 template",
  "api": {
    "major": 1,
    "minMinor": 0
  },
  "minHostVersion": "1.0.0",
  "runtime": {
    "kind": "winrt-native",
    "architecture": "x64",
    "entry": "bin/x64/MyPlugin.dll"
  },
  "ui": {
    "mode": "compiled",
    "metadataProvider": "Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider"
  },
  "capabilities": [
    "navigation",
    "notifications"
  ]
}
```

## 要求

| 成员 | Type / value | 描述 |
| --- | --- | --- |
| `schemaVersion` | `2` | 清单格式版本。 |
| `id` | `1–128 ASCII; [A-Za-z0-9][A-Za-z0-9._-]*` | 稳定且唯一的插件标识，大小写不敏感。路径和 Windows 设备名规则同样适用。 |
| `name` | `1–128` | 显示名称。 |
| `version` | `major / minor / patch: Int32 ≥ 0` | 插件发布版本。 |
| `author` | `1–16 × 1–128` | 作者名称数组。 |
| `description` | `String ≤ 4096` | 插件说明。 |
| `iconPath` | `relative path` | 可选图标文件。 |
| `api` | `major: 1, minMinor: 0` | 宿主 ABI 版本。 |
| `minHostVersion` | `major.minor.patch` | 最低宿主产品版本。 |
| `runtime` | `winrt-native / x64 / bin/x64/*.dll` | 运行时种类、架构和入口 DLL。 |
| `ui.mode` | `none / programmatic / loose / compiled` | 页面构建模式。 |
| `ui.metadataProvider` | `runtimeclass name` | compiled 模式所需的 WinRT 元数据提供程序全名。 |
| `capabilities` | `String[]` | 请求的 SDK 能力集合。 |
| `gameLibraries` | `inject/*.dll (≤16)` | 声明的游戏附加库，搭配 game-libraries 能力。 |
| `files` | `{ path, sha256 }[]` | 打包器生成的文件清单，SHA-256 为 64 位小写十六进制字符。 |

| 功能 | WinRT | C# |
| --- | --- | --- |
| `settings` | `IPluginSettings` | `Context.Settings` |
| `notifications` | `IPluginNotifications` | `Context.Notify` |
| `navigation` | `IPluginContributions.RegisterView / RegisterNavigationItem` | `Context.RegisterView / RegisterNavigationItem` |
| `commands` | `IPluginContributions.RegisterCommand` | `Context.RegisterCommand` |
| `dialogs` | `IPluginDialogs` | `Context.ShowMessageAsync` |
| `xaml` | `IPluginUi` | `Context.LoadXaml / ParseXaml` |
| `game-path` | `IHutaoGamePathService` | `Context.GamePath` |
| `game-libraries` | `manifest.gameLibraries` | `manifest.gameLibraries` |

暂存目录使用 `/` 分隔的相对路径；入口为 x64 原生 PE DLL。路径最长 1024 字符，单段最长 255 字符。ZIP 最大 256 MiB，单条目最大 256 MiB，解压总量最大 512 MiB，条目最多 4096 个；manifest 最大 256 KiB，XAML 最大 1 MiB，图标最大 4 MiB。compiled 模式将同名 PRI 放在入口 DLL 旁。
```text
stage/
  bin/x64/MyPlugin.dll
  bin/x64/MyPlugin.pri
  assets/icon.png
```

```powershell
& C:\HutaoSdk\PluginPack\PluginPack.exe pack manifest.template.json stage MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify MyPlugin.hutao
```


## 说明

安装启用包时，宿主验证清单、哈希与 ABI 并请求用户信任。`.hutao` 表示启用意图，`.hutaodisabled` 表示禁用意图。更新使用相同 ID 和更高版本，先暂存新包；重启后应用更新，重新启用成功后清理备份。回滚恢复旧包为禁用状态，再确认信任并启用。卸载默认保留 `Plugins/<id>` 中的设置及 `data/`。

插件以宿主进程权限执行原生代码。能力声明用于 SDK 服务的授权检查；文件哈希用于完整性验证。安装来自可信发布者的包。使用 `PackageDirectory` 读取随包分发的资源，使用 `DataDirectory` 保存插件私有持久化文件。

## 源代码

- [`libraries/Snap.Hutao.Plugin.Packaging`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging)
- [`tools/PluginPack`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tools/PluginPack)

## 另请参阅

- [创建第一个插件](./PluginSDK2-GettingStarted.md)
- [API 参考](./PluginSDK2-API.md)
- [从 SDK 1.x 迁移](./PluginSDK2-Migration.md)
