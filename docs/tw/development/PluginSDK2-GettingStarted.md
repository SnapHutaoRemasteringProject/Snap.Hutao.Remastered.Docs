---
title: "建立第一個外掛程式"
description: "使用 Visual Studio 專案範本建立外掛程式，將其發佈為 x64 原生 DLL，產生 `.hutao` 套件並在 Snap Hutao Remastered 中開啟外掛程式頁面。"
dir:
  order: 10
---

# 建立第一個外掛程式

使用 Visual Studio 專案範本建立外掛程式，將其發佈為 x64 原生 DLL，產生 `.hutao` 套件並在 Snap Hutao Remastered 中開啟外掛程式頁面。

## 先決條件

安裝 Visual Studio 2026、使用 C++ 的桌面開發工作負載、.NET 11 SDK、Windows SDK 及 PowerShell 7。C++ 具名模組範本使用 VS 18.7、v145 工具組及 C++/WinRT 3.0。相依版本與 SDK 發佈中的範本一致。

## 步驟

從主存放庫根目錄執行下列命令產生本機 SDK。`2.0.0-preview.1` 是本機套件範例版本；請使用實際發佈版本。將輸出複製到 `C:\HutaoSdk`。
```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

1. 開啟 `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg`（ZIP），從 `tools/VisualStudio/` 擷取範本 ZIP。
2. 將 `Snap.Hutao.Plugin.CSharp.zip`、`Snap.Hutao.Plugin.Cpp.zip` 或 `Snap.Hutao.Plugin.CppModules.zip` 複製到 Visual Studio 使用者專案範本目錄。
3. 重新啟動 Visual Studio，搜尋 **Snap Hutao Plugin**，選擇 C# Native AOT、C++/WinRT Headers 或 C++/WinRT Modules。
4. 在 `manifest.template.json` 填寫穩定的 `id`、名稱、作者及版本。

### C#

新增本機 NuGet 來源以還原 `Snap.Hutao.Plugin.SDK` 和 `Snap.Hutao.Plugin.Projection`。範本的 NativeAot 發佈設定產生原生共用程式庫。於範本專案目錄執行。
```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

### C++

將 `HutaoNativeSdkRoot` 設為 `C:\HutaoSdk\native`（包含 `include`、`metadata`）。在 Visual Studio 選擇 Release | x64 並建置，再執行封裝指令碼。標頭與模組範本使用相同 WinMD 合約。
```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

在 `artifacts/` 找到 `.hutao`，透過外掛程式管理頁安裝並確認信任。啟用外掛程式，在主功能表選擇 My Plugin，按頁面按鈕並查看通知。修改 DLL 後重新建置或發佈、封裝並重新啟動主機。

## 範例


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


## 原始碼

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## 另請參閱

- [外掛程式架構](./PluginSDK2-Architecture.md)
- [新增外掛程式功能](./PluginSDK2-Cookbook.md)
- [外掛程式套件格式](./PluginSDK2-Packages.md)
- [建置和測試外掛程式](./PluginSDK2-Testing.md)
