---
title: "构建和测试插件"
description: "使用 PrototypeHost 验证插件的 ABI、页面和生命周期，再在正式应用中验证实际服务与 UI 集成。"
dir:
  order: 18
---

# 构建和测试插件

使用 PrototypeHost 验证插件的 ABI、页面和生命周期，再在正式应用中验证实际服务与 UI 集成。

## 步骤

在 SDK 根目录打开 `Snap.Hutao.Plugin.SDK.slnx`，选择 Debug | x64，生成解决方案。发布 Samples/TestPlugin.Aot 的 NativeAot 配置；然后执行以下打包命令。将 PrototypeHost 设为启动项目，F5，选择示例包并执行 Inspect and load。
```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

对 CSharpAot、CppCore、CppCompiled 三种插件分别执行以下用例；测试宿主使用 JitRelease 与 NativeAot 发布配置，正式应用分别测试普通 .NET 和 Native AOT 版本。

| 成员 | 描述 |
| --- | --- |
| Load / enable | 信任确认后显示导航和命令，日志记录成功。 |
| Views | 打开、关闭、重新打开；事件订阅按页面生命周期释放。 |
| Settings | 读、写、重置、观察变更，重启后读取持久化值。 |
| Commands / ABI | 执行命令、选择或取消对话框、验证通知与跨线程调度。 |
| Disable / uninstall | 贡献消失；重新启用恢复；卸载保留用户数据。 |
| Update / rollback | 同 ID 高版本暂存、重启应用、启用；测试失败回滚及哈希校验。 |
| Game path | 测试宿主返回 fixture；正式宿主返回实际路径或空字符串。 |


## 示例


```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```


## 源代码

- [`tests/PrototypeHost`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tests/PrototypeHost)
- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)

## 另请参阅

- [创建第一个插件](./PluginSDK2-GettingStarted.md)
- [插件包格式](./PluginSDK2-Packages.md)
- [排查插件问题](./PluginSDK2-EngineeringNotes.md)
