---
title: "排查插件问题"
description: "本页按构建、加载、线程和资源问题提供诊断方法。从第一个具体错误开始检查，并在修复后重新运行相应用例。"
dir:
  order: 19
---

# 排查插件问题

本页按构建、加载、线程和资源问题提供诊断方法。从第一个具体错误开始检查，并在修复后重新运行相应用例。

## 概述

### MSB3073 / MIDL

查看 Exec 的首个错误；检查 Windows SDK、cl.exe、还原的 WinMD 及 `project.assets.json`。

### NU1507

按实际包源配置 packageSourceMapping。

### CsWinRT1028 / 1034

跨 ABI 实现类型使用 partial；动态 WinRT 转换使用 DynamicWindowsRuntimeCast。

### C3779

包含或导入定义所需成员的 WinRT 投影（如 Controls.Primitives 中的 ButtonBase）。

### 0x8001010E / RPC_E_WRONG_THREAD

在 UI 线程获取 `CaptureDispatcher()`（C++ 为 `context.Dispatcher()`），将调度器保存到后台任务。后台处理普通数据，通过 `InvokeAsync` 在 UI 上运行回调。C# WinUI 异步事件使用 `RunOnUiAsync` 建立插件运行时的同步上下文；该方法要求从 UI 线程进入。宿主和 Native AOT 插件各自拥有托管运行时，同步上下文也各自独立。

### DLL load / export

使用 C# Native AOT Publish 或 C++ x64 Build；检查 native PE、HutaoPluginCreate 导出和依赖 DLL。

### XAML / PRI

核对 DLL 与 PRI 基名、metadataProvider 全名、组件 URI 和 XBF EmbeddedData。

### Binding

C# AOT 的 `{Binding}` 使用生成的 `ICustomPropertyProvider` 访问 ViewModel 属性。将 ViewModel 声明为 partial，添加 `[WinRT.GeneratedBindableCustomProperty]`，并实现 `INotifyPropertyChanged` 发送属性变更通知。`x:Bind` 在编译时生成访问代码。使用 `PackageDirectory` 构造资源绝对路径；编译型组件资源使用正确的组件 URI。

## 示例


```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```


## 源代码

- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)

## 另请参阅

- [API 参考](./PluginSDK2-API.md)
- [开发 XAML 页面](./PluginSDK2-Xaml.md)
- [构建和测试插件](./PluginSDK2-Testing.md)
