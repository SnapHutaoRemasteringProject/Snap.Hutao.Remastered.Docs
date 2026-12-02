---
title: "创建第一个插件"
description: "使用 Visual Studio 项目模板创建一个插件，将其发布为 x64 原生 DLL，生成 `.hutao` 包并在 Snap Hutao Remastered 中打开插件页面。"
dir:
  order: 10
---

# 创建第一个插件

使用 Visual Studio 项目模板创建一个插件，将其发布为 x64 原生 DLL，生成 `.hutao` 包并在 Snap Hutao Remastered 中打开插件页面。

## 先决条件

安装 Visual Studio 2026、使用 C++ 的桌面开发工作负载、.NET 11 SDK、Windows SDK 及 PowerShell 7。C++ 命名模块模板使用 VS 18.7、v145 工具集和 C++/WinRT 3.0。依赖版本与 SDK 分发中的模板一致。

## 步骤

从主仓库根目录运行以下命令生成本地 SDK。`2.0.0-preview.1` 是用于示例的本地包版本；使用实际分发版本替换它。将输出 `src/Snap.Hutao.Plugin.SDK/artifacts/sdk/2.0.0-preview.1` 解压或复制到 `C:\HutaoSdk`。
```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

1. 打开 `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg`（ZIP），从 `tools/VisualStudio/` 提取模板 ZIP。
2. 将 `Snap.Hutao.Plugin.CSharp.zip`、`Snap.Hutao.Plugin.Cpp.zip` 或 `Snap.Hutao.Plugin.CppModules.zip` 复制到 Visual Studio 的用户项目模板目录。
3. 重启 Visual Studio，在创建新项目时搜索 **Snap Hutao Plugin**，选择 C# Native AOT、C++/WinRT Headers 或 C++/WinRT Modules。
4. 在 `manifest.template.json` 中填写稳定的插件 `id`、名称、作者和版本。

### C#

添加本地 NuGet 源，供 `Snap.Hutao.Plugin.SDK` 与 `Snap.Hutao.Plugin.Projection` 还原。模板的 NativeAot 发布配置生成原生共享库。以下命令在模板项目目录运行。
```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

### C++

将 `HutaoNativeSdkRoot` 设置为 `C:\HutaoSdk\native`（包含 `include`、`metadata`）。在 Visual Studio 中选择 Release | x64 并生成项目，然后运行打包脚本。头文件和模块模板使用相同的 WinMD 契约。
```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

在 `artifacts/` 中找到 `.hutao`，通过插件管理页安装并确认信任。启用插件，选择主菜单中的 My Plugin，点击页面按钮并观察通知。修改 DLL 后重新发布或生成、打包并重启宿主进程，再加载新包。

## 示例


```csharp
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;
using Microsoft.UI.Xaml;
using Snap.Hutao.Plugin.Contracts;
using Snap.Hutao.Plugin.SDK;

namespace Example.MyPlugin;

public static unsafe class Exports
{
    [UnmanagedCallersOnly(EntryPoint = "HutaoPluginCreate", CallConvs = [typeof(CallConvCdecl)])]
    public static int Create(uint abiMajor, nint* result) => PluginExport.Create<MyPlugin>(abiMajor, result);
}

public sealed class MyPlugin : HutaoPlugin
{
    public override void OnLoad(PluginContext context) => context.Log(NotificationKind.Information, "Loaded");

    public override void OnEnable()
    {
        Context.RegisterView("main", CreateView);
        Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
    }

    private PluginView CreateView()
    {
        PluginPage page = new();
        void Click(object sender, RoutedEventArgs args) => Context.Notify(NotificationKind.Success, "Hello from plugin");
        page.ActionButton.Click += Click;
        return new(page, () => page.ActionButton.Click -= Click);
    }
}
```


## 源代码

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## 另请参阅

- [插件架构](./PluginSDK2-Architecture.md)
- [添加插件功能](./PluginSDK2-Cookbook.md)
- [插件包格式](./PluginSDK2-Packages.md)
- [构建和测试插件](./PluginSDK2-Testing.md)
