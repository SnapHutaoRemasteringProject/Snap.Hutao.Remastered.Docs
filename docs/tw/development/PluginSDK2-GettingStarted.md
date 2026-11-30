# Snap Hutao Plugin SDK 2.0：快速入門

本指南適用於 SDK 2.0 source 與本機 preview distribution：x64 Windows、.NET 11、Windows App SDK 2.6.6-experimental、CsWinRT 2.3.1、C++/WinRT 3.0.260818.1、Windows SDK 10.0.28000.0。請依 repository 的 Directory.Packages.props 使用實際版本。不要單獨升級 WinAppSDK，也不要為了避開 ABI 問題切換架構。`2.0.0-preview.1` 是本機建置範例，不代表 package 已公開發行。

若需要呼叫 Hutao 真正的業務服務，而不只是建立自己的 UI，請閱讀[C# First Authoring 與業務服務呼叫](PluginSDK2-Authoring.md)。新的 IHutaoGamePathService 同時提供於 C# SDK 和 C++ WinMD。

## 0. 最短路徑：讓第一個外掛顯示 navigation item

只需要 SDK distribution，不需要整個應用程式。以下假設已解壓到 `C:\HutaoSdk`；若尚未產生，請依第 2 節從 repository 建立。

### 從 Visual Studio 的 Create a new project 建立外掛

1. 將 `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` 當作 ZIP 開啟，從 `tools/VisualStudio/` 解出需要的範本 ZIP。`Snap.Hutao.Plugin.CSharp.zip` 是 C# Native AOT；`Snap.Hutao.Plugin.Cpp.zip` 是傳統 C++/WinRT header 版；`Snap.Hutao.Plugin.CppModules.zip` 是 C++/WinRT 3.0 named module 版。將 ZIP 原樣複製到 Visual Studio 使用者專案範本目錄。預設為 `Documents/Visual Studio <version>/Templates/ProjectTemplates`。
2. 重新啟動 Visual Studio，並在 Create a new project 搜尋 **Snap Hutao Plugin**。專案名稱會用於 DLL 檔名和 manifest 預設 ID。ID 只接受 ASCII 英文字母、數字、句點、底線及連字號。發行前請修改 `manifest.template.json` 中的範例 ID 和 author。
3. C# 範本參照相同版本的 SDK。設定 SDK 與 Projection 兩個套件的 package source，並使用內附 `NativeAot` profile 發行。C++ 範本需將 `HutaoNativeSdkRoot` 設為同一 NuGet package 解出的 `tools/native`，或完整 distribution 裡的 `native`。此目錄必須含 `include` 和 `metadata`。兩個 C++ 範本都需要 C++ desktop development workload 與專案指定的 Windows SDK。Named module 版使用 VS 2026 18.7、v145 toolset、C++/WinRT 3.0 產生並匯入 `winrt.*` modules。Header 版透過 `#include` 使用相同版本的 WinRT projection。
4. 在專案目錄執行 `Pack-Plugin.ps1`，並以 `-SdkDirectory` 指向含有 `PluginPack/PluginPack.exe` 的完整 SDK distribution。

Visual Studio 會掃描使用者範本目錄，不需要 VSIX（Visual Studio 擴充套件）。NuGet 專案相依性會在建立專案後才還原，因此範本 ZIP 必須手動複製。

### 複製 source 範本

**C#:** 將 `templates/CSharpPlugin` 複製到 `C:\MyPlugin`。在 Visual Studio 開啟 Tools → NuGet Package Manager → Package Manager Settings → Package Sources，新增 `C:\HutaoSdk\nuget`（保留 Windows App SDK 所需來源）。開啟 MyPlugin.csproj，對專案按右鍵 → Publish → NativeAot → Publish。輸出為 `publish/MyPlugin.dll` 和 `publish/MyPlugin.pri`。接著在專案目錄執行：

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

**C++:** 將 `templates/CppPlugin` 複製到 `C:\MyNativePlugin`。在 MyNativePlugin.vcxproj 將 HutaoNativeSdkRoot 設為 `C:\HutaoSdk\native`，選擇 Release | x64，再建置專案。接著執行：

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

這些 packaging scripts 使用既有建置產物，不會呼叫 dotnet publish 或 MSBuild。預期套件為 `artifacts/MyPlugin.hutao` 與 `artifacts/MyNativePlugin.hutao`。在 PrototypeHost 輸入 package path → Inspect and load → trust → 點擊 view button。正式應用程式會在安裝後建立真正的 navigation item。Script 會保留選用的 `resources/` 目錄。C# Page 在建置時編譯，並與 DLL 一起部署同名 PRI。修改原生 DLL 後必須重新啟動整個 host。C# 必須使用 Native AOT Publish；一般 Build 只用於編譯檢查。舊版外掛請參閱[遷移](PluginSDK2-Migration.md)，UI 請參閱[XAML 指南](PluginSDK2-Xaml.md)。

範例 source 位於 `samples/`，共用契約位於 `contracts/`，SDK 專案位於 `libraries/`。

## 1. 先了解建置與執行界線

Host 是已啟動的 WinUI 3 `Snap Hutao Remastered.exe`。Plugin 是 Windows 原生 DLL。Host 使用 LoadLibraryExW 對 DLL 做 mapping，並呼叫 Cdecl `HutaoPluginCreate` export 取得 IHutaoPlugin WinRT interface。C# plugin 必須使用 Native AOT（預先編譯為機器碼）；一般 `dotnet build` 產生的 managed DLL 不是可安裝的 plugin entry point。C++ 由 MSVC linker 直接產生原生 DLL。兩種語言都不需要將 host assembly 作為 compile reference。

SDK 不是 host：SDK 提供 contract 和 helper implementation；PrototypeHost 是輕量獨立測試應用程式；PluginPack 負責封裝與驗證；production host 負責 trust、持久化 package、enable/disable、update、UI 與 settings。

```text
C# plugin source → SDK NuGet + CsWinRT projection → XAML compile + Native AOT publish → native DLL + component PRI
C++ plugin source → Contracts.winmd + C++/WinRT → Link → native DLL
native DLL + manifest + resources → PluginPack → .hutao
.hutao → host 驗證/解壓/載入 → IHutaoPlugin → 真正的 WinRT UI 與 host services
```

NuGet 為 C# 開發者散佈 compile-time SDK/projection dependency。它不是 runtime loader，最終使用者不必安裝 NuGet package。Repository 內可用 ProjectReference 取代 NuGet；外部專案建議使用本機 feed 或未來公開的 feed。C++ 使用相同 WinMD，不使用 C# SDK NuGet。相依方向、ABI 呼叫流程、專案職責請參閱[架構](PluginSDK2-Architecture.md)。建置/執行疑難排解請參閱[工程筆記](PluginSDK2-EngineeringNotes.md)。

## 2. Toolchain 與取得 SDK

在 Windows 安裝 Visual Studio 2026、Desktop development with C++、C++ WinUI development components、Windows SDK 10.0.28000.0、.NET 11 SDK、PowerShell 7。C# Native AOT 發行也需要 C++ linker tools。開啟 Developer PowerShell for VS，以確保 MSVC tools 可用。

### 從應用程式 repository 建置 SDK distribution

在 repository root 的 Developer PowerShell 執行。若同一版本的輸出已存在，請改用其他 preview version，以免不同建置混在一起。

```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

Script 分別對 Projection 和 SDK 執行 `dotnet pack`，傳入相同的 `-Version`。Projection 建置使用 WinRT contracts 所需的 C# projection。SDK package 參照這個 Projection 版本，在 `build/Snap.Hutao.Plugin.SDK.targets` 提供 compiled C# plugin 的 MSBuild rules，在 `tools/VisualStudio/` 放入三個 VS 範本，並在 `tools/native/` 帶入 C++ 所需 WinMD/header。接著 publish `PluginPack.exe` 並複製文件與 source 範本。

從 `src/Snap.Hutao.Plugin.SDK` 查看，輸出結構如下：

```text
artifacts/sdk/2.0.0-preview.1/
  nuget/
    Snap.Hutao.Plugin.SDK.2.0.0-preview.1.nupkg
    Snap.Hutao.Plugin.Projection.2.0.0-preview.1.nupkg
  native/include/HutaoPlugin.hpp
  native/include/HutaoPluginAbi.h
  native/metadata/Snap.Hutao.Plugin.Contracts.winmd
  native/metadata/Snap.Hutao.Plugin.Services.winmd
  native/metadata/HutaoPlugin.idl
  Snap.Hutao.Plugin.Native.2.0.0-preview.1.zip
  PluginPack/PluginPack.exe
  PrototypeHost/                     # 指定 -IncludePrototypeHost 時產生
  templates/                         # 給外部 repository 的專案範本
  docs/                              # 套件內文件
```

`Build-Sdk.ps1` 只寫入本機 distribution directory。外掛作者從 `nuget/` 還原兩個開發相依套件，編譯後用 PluginPack 建立使用者安裝的 `.hutao`。C++ 直接使用 WinMD（Windows metadata），由 C++/WinRT 產生 headers 或 modules。

### 將 distribution directory 加入 package source

若 distribution 已存在，直接使用即可，不必 clone repository。在 Visual Studio 開啟 Tools → NuGet Package Manager → Package Manager Settings → Package Sources，新增 `C:\HutaoSdk\nuget`，名稱例如 HutaoPluginSDK。命令列等效方式：

```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
```

保留 nuget.org 及取得 preview Windows App SDK package 所需的來源。採用 Central Package Management 的專案應在自己的 Directory.Packages.props 宣告版本，並依實際 feed 設定 packageSourceMapping；可重現的建置不要使用浮動版本。

## 3. 從零建立 C# plugin

從 VS 範本開始，或複製 `templates/CSharpPlugin`。在 `PluginPage.xaml` 修改 button 文字，但保留 `x:Class` 和 `x:Name`。WinUI compiler 使用前者將 Page 連接到 `PluginPage.xaml.cs` 的 partial class；使用後者讓 C# 可存取 button。接著在 `Plugin.cs` 找到以下兩行：

```csharp
Context.RegisterView("main", CreateView);
Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
```

第一行將 page factory 註冊為 `main`；第二行告訴主機，使用者點擊 navigation item 時要呼叫哪個 page factory。Factory 中的 `new PluginPage()` 會執行 InitializeComponent 並載入編譯後頁面。頁面關閉時，使用 PluginView cleanup callback 解除 event subscription。完整程式碼與建置流程請參閱[C# compiled-page 教學](PluginSDK2-Xaml.md#c-compiled-page)。

在 Developer PowerShell 執行，或於 VS 選擇專案內的 `NativeAot` publish profile：

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

若從 VS 範本建立，請將 `MyPlugin.csproj` 換成實際專案檔名。確認 `publish/` 同時有同名 `.dll` 與 `.pri`。Native AOT 將 DLL 發行為機器碼；PRI（Package Resource Index）儲存 XAML 編譯產生的 XBF。使用 `dumpbin /exports .\publish\MyPlugin.dll` 檢查 `HutaoPluginCreate` 和 `DllGetActivationFactory`。在 PrototypeHost 載入 `artifacts/MyPlugin.hutao`，選取頁面並按按鈕，應看到 plugin notification。

## 4. 從零建立 C++/WinRT plugin

使用 distribution 的 `templates/CppPlugin`，或在 VS 建立 x64 C++ DLL project；programmatic UI 不需要 WinUI Application。Toolchain 設定可參考 `samples/CppCore/TestPlugin.Native.Core.vcxproj`。複製的 source template 預設使用 headers；要用 named modules，請直接在 VS 專案範本選擇 module 版。若移動範本，將 MSBuild property HutaoNativeSdkRoot 指向 SDK distribution 的 `native` 目錄。

重要設定包括 CppWinRT NuGet package、Windows App SDK NuGet package、Windows SDK、windowsapp.lib、contract WinMD 的 Reference/HintPath、SDK include path。C++/WinRT projection generator 從 WinMD 產生 `winrt/Snap.Hutao.Plugin.Contracts.h`。傳統 header mode 不需要 XamlGeneratedWorkaround.h；該檔僅用於 repository 將 compile-time XAML 與 C++20 modules 結合的實驗專案。

兩個 VS C++ 範本共用 `MyNativePlugin.vcxproj` source。封裝時輸出為不同專案：header 範本的 `CppWinRTBuildModule=false`，module 範本為 `true`。

| 選項 | MSBuild 行為 | `MyPlugin.cpp` 入口 |
|---|---|---|
| Headers | C++/WinRT 產生 headers | `#include <winrt/Microsoft.UI.Xaml.Controls.h>` |
| Named modules | C++/WinRT 產生並編譯 module interfaces，啟用 STL modules 與 `WINRT_IMPORT_MODULE` macro | `import winrt.Microsoft.UI.Xaml.Controls;` |

兩種 projection 使用相同 WinMD 與 plugin ABI（二進位介面）。Module 範本需要 VS 2026 18.7 和 v145。從 source 複製後若切換模式，請先清除專案 `obj` 中間輸出再重新建置，避免沿用舊模式產生的檔案。

最小 export：

```cpp
#include <windows.h>
#include <winrt/Windows.Foundation.h>
#include <winrt/Microsoft.UI.Xaml.h>
#include <winrt/Microsoft.UI.Xaml.Controls.h>
#include <winrt/Snap.Hutao.Plugin.Contracts.h>
#include "HutaoPlugin.hpp"

using namespace winrt;
using namespace Snap::Hutao::Plugin::Contracts;

struct MyPlugin : implements<MyPlugin, IHutaoPlugin>
{
    void OnLoad(IPluginContext const& context)
    {
        context.Log(NotificationKind::Information, L"Loaded");
    }

    void OnInstall() {}
    void OnEnable() {}
    void OnDisable() {}
    void OnUninstall() {}
};

extern "C" __declspec(dllexport) HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, ::IInspectable** result)
{
    return hutao::plugin::create<MyPlugin>(abiMajor, result);
}
```

完整的 programmatic Button 與 IPluginViewFactory 範例在 `templates/CppPlugin/MyPlugin.cpp`。若 plugin 只有 lifecycle，將 manifest 的 `ui.mode` 設為 none，並移除未使用的 navigation/xaml capabilities。

在 VS 將 MyNativePlugin.vcxproj 的 HutaoNativeSdkRoot 設為 `C:\HutaoSdk\native`，選擇 Release | x64，右鍵 Build。產物為 `bin/Release/MyNativePlugin.dll`。必要時從 Developer PowerShell 執行 `dumpbin /exports` 檢查 entry point。

C++ module 開發者可參考 `samples/CppCore/ModuleCommand.cpp` 與 WinRTModules.h。不要直接編輯產生的 `.g.h` / `.g.cpp`，generator 會覆寫。Release DLL 必須滿足目標電腦上的 VC runtime 相依性。Debug CRT DLL 僅供本機偵錯，不可放入 release package。

## 5. 建立 manifest 與 .hutao 套件

使用[套件格式參考](PluginSDK2-Packages.md)的 schemaVersion 2。C# 範本已包含宣告 `ui.mode: compiled` 與 page metadata provider 的 manifest。請選擇專屬且唯一的 ID，不可與其他 plugin 重複。ID 不是 DLL 檔名；entry path 由 `runtime.entry` 決定。

日常請使用第 0 節的 `Pack-Plugin.ps1`。以下手動步驟僅供自訂 package layout 使用；若 script 已足夠，不需重複操作：

```powershell
New-Item -ItemType Directory -Force .\stage\bin\x64 | Out-Null
Copy-Item .\publish\MyPlugin.dll, .\publish\MyPlugin.pri .\stage\bin\x64
& C:\HutaoSdk\PluginPack\PluginPack.exe pack .\manifest.template.json .\stage .\MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify .\MyPlugin.hutao
```

C++ 請將 entry 換成 `bin\Release\MyNativePlugin.dll`，並確保 staging 相對路徑與 manifest 一致。只複製 plugin 自己的相依性與資源。不要複製主機、整套 Windows App SDK DLL 或 Native AOT 的一般 managed Build 輸出。

Packager 會產生 root manifest 的 files SHA256 清單、驗證 ZIP path 和原生 PE DLL。Pack 後不要手動修改 package；任何位元組變更都必須重新封裝並重新確認 trust。範本的 Pack-Plugin.ps1 已包裝上述操作，不需要自行撰寫 packaging script。V2 不會在一般 C# Build 後自動封裝，因為該輸出並非 Native AOT Publish 產物。

## 6. 偵錯、快速迭代與安裝

PrototypeHost 是一般 WinUI 3 app。可從 SDK distribution 啟動，或在 repository 中設為 startup project。它不依賴 Snap Hutao 的 database、登入、game services 或 window 結構；它連結正式主機的 session、loader、ABI context、settings store 原始碼。PrototypeHost 接受測試套件及明確信任的開發 DLL；正式應用程式只接受 `.hutao` / `.hutaodisabled` package。若可能，請測試封裝完成的 `.hutao`，避免資源或相依性缺漏。

```powershell
& C:\HutaoSdk\PrototypeHost\PrototypeHost.exe (Resolve-Path .\MyPlugin.hutao).Path
```

命令列只提供 path，不會略過確認。按 Inspect and load、確認 ID/version/hash，從 dropdown 選 view 後測試。自己的 plugin 可在 Plugin command dropdown 選任一已註冊 command 並按 Run command；Repository TestPlugin 的 Exercise ABI 只是其中一個 regression command。正式 plugin manager 也能執行已註冊 command。將 VS debugger 附加到處理程序：C++ 選 Native；C# Native AOT 使用相符的 publish PDB 並選 Native。一般 C# managed debugger 無法把 AOT DLL 當一般 IL module 偵錯。PDB 請另外保存，通常不放進使用者 package。

更新 DLL：完全關閉 PrototypeHost → 重新 build/publish → 清理並重建 staging → 重新封裝 → 啟動新處理程序。Disable/re-enable 只測試同一個已 mapping module 的 lifecycle，不是 reload。Loose XAML 可編輯後重新封裝，再重啟驗證。VS XAML Hot Reload 僅適用於支援的偵錯專案及 compiled resource；不保證任意第三方 Native AOT DLL 可 hot-replace。

正式應用程式流程：開啟外掛管理 → 安裝 `.hutao` → 檢查 trust dialog → enable → 點擊新增 navigation。設定管理頁讀取 plugin 註冊的設定，command button 執行已註冊命令。安裝 `.hutaodisabled` 只儲存 package，不執行程式碼。Compiled-XAML package 可以安裝並啟用（component DLL + 同名 PRI）。C# compiled template/sample 已接入此流程，但 publish、安裝與開啟頁面仍須 Windows 實測。

## 7. 下一步

- UI、設定、threading、callback：[API 參考](PluginSDK2-API.md)。
- 版本、package、安全與更新：[套件格式參考](PluginSDK2-Packages.md)。
- Maintainer 測試流程：[驗證與遷移](PluginSDK2-Testing.md)。
