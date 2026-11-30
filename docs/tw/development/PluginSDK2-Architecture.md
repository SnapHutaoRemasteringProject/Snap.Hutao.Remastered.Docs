# SDK 2.0 架構與開發模型

## 1. 什麼是外掛

Snap Hutao 外掛是載入至主機處理程序的 x64 原生 DLL。它不是獨立的 WinUI Application，也不是透過 reflection 載入的 C# 類別庫。C++ 與 C# Native AOT（Ahead-of-Time，預先編譯為機器碼）都能產生這種 DLL。主機只識別公開的 WinRT ABI（Application Binary Interface，呼叫慣例與介面配置），不識別外掛的 C++ 實作型別或 C# CLR 型別。外掛與主機共用 Windows 原生 WinUI 物件、UI 執行緒和處理程序權限，但獨立的 Native AOT 模組不會共用受管理執行階段狀態。

```mermaid
flowchart TD
    IDL["HutaoPlugin.idl: 核心生命週期契約"] --> MIDL["MIDL 編譯器"]
    MIDL --> WM["Contracts.winmd"]
    AUTH["C# 業務介面: contracts/Services"] --> AW["CsWinRT Authoring → Services.winmd"]
    WM --> CPP["C++/WinRT 投影"]
    AW --> CPP
    AW --> CS
    WM --> CS["CsWinRT C# 投影"]
    CS --> SDK["C# SDK facade"]
    CPP --> CP["C++ 外掛 Link"]
    SDK --> AP["C# 外掛 Native AOT Publish"]
    CP --> DLL["原生 x64 DLL"]
    AP --> DLL
    DLL --> PACK["PluginPack: DLL + 資源 + manifest"]
    PACK --> ZIP[".hutao"]
    ZIP --> HOST["Snap Hutao / PrototypeHost"]
    HOST --> ABI["HutaoPluginCreate → IHutaoPlugin"]
    CS --> HOST
```

上圖箭頭表示建置產物或使用關係，不代表主機會在執行階段啟動 MIDL、NuGet 或其他建置工具。

新增業務 API 採用 **C# First**：CsWinRT Authoring 由 C# 介面產生 Services.winmd，再與核心 Contracts.winmd 一起產生消費端投影。外掛透過 GetService 存取真正的主機服務。第一個服務用來尋找遊戲路徑。請參閱 [Authoring 架構、開發與共同驗證](PluginSDK2-Authoring.md)。目前不移轉核心 IDL。

## 2. SDK 發行與 Visual Studio 專案範本

C# 外掛程式碼需要編譯器能辨識 `HutaoPlugin`、`PluginContext`、`IPluginContext` 等型別。我們將 C# 投影和開發輔助程式以 NuGet 套件發行，外掛作者以 PackageReference 參照即可，不必編譯或參照 Snap Hutao 應用程式。Native AOT 會將外掛的受管理程式碼編譯進外掛自己的原生 DLL。安裝與執行 `.hutao` 套件不需要 NuGet 用戶端、SDK nupkg、主機原始碼或額外的受管理 SDK DLL。NuGet 是發行與相依性解析機制，不是外掛執行階段或 hot-reload 系統。

| 元件 | 內容 | 使用者 |
|---|---|---|
| Snap.Hutao.Plugin.Projection.nupkg | CsWinRT 產生的介面投影與 PluginAbi marshaling 輔助程式 | C# SDK；主機原始碼透過相同投影專案取得等效程式碼 |
| Snap.Hutao.Plugin.SDK.nupkg | C# SDK 與投影相依性、`tools/VisualStudio/` 範本、`tools/native/` 原生契約與標頭 | C# 專案參照此套件；C# 與 C++ 作者都可從中取得 VS 範本 |
| native/include + native/metadata | HutaoPlugin.hpp、C ABI 標頭、WinMD、IDL | C++ 外掛作者；C++ 不依賴上述兩個 C# 套件 |
| PluginPack.exe | ZIP 建立、檔案雜湊、manifest 與 PE 驗證 | 兩種語言的開發者 |
| PrototypeHost.exe | 執行、顯示與偵錯實際外掛 DLL | 兩種語言的開發者；選用 |
| .hutao | 原生 DLL、外掛資源與 manifest | 最終使用者 |

SDK facade 不會改變 WinRT ABI。例如 C# `Context.Settings.Register("Counter", 0, "Counter")` 會呼叫公開的 `IPluginSettings.RegisterInt32`，而實際實作由主機提供；NuGet 套件本身不會儲存主機設定。`PluginExport.Create<T>` 會將作者的一般 C# 類別包裝成實作 IHutaoPlugin 的 WinRT 物件。C++ 作者可直接實作 IHutaoPlugin，不需要 C# facade。

開發方式有三種：Repository 內的範例使用 ProjectReference；外部專案建議使用本機或公開 NuGet feed；也可以手動參照兩個投影/SDK managed DLL，並自行管理所有相容相依性與 AOT analyzer，但不建議採用。保留兩個可封裝專案有其價值，但發行到 NuGet.org 並非 ABI 或外掛安裝可運作的先決條件。目前 Build-Sdk.ps1 只會產生本機發行目錄，尚未公開發行，也未在 Repository 外驗證。同名舊版 v1 NuGet 1.0.0 是 build-only 套件，主要透過 MSBuild targets 自動封裝，不可與 v2 混用。

### 在 Visual Studio 建立外掛專案

使用 `Build-Sdk.ps1` 產生發行目錄後，開啟 `nuget/` 下的 `Snap.Hutao.Plugin.SDK.<version>.nupkg`。`tools/VisualStudio/` 目錄包含三個專案範本 ZIP：

| 範本 ZIP | 建立的專案 |
|---|---|
| `Snap.Hutao.Plugin.CSharp.zip` | C# Native AOT，參照相符版本的 SDK NuGet，使用 compiled XAML 與同名元件 PRI |
| `Snap.Hutao.Plugin.Cpp.zip` | 傳統 C++/WinRT，透過 `#include` 使用產生的標頭 |
| `Snap.Hutao.Plugin.CppModules.zip` | C++/WinRT 3.0 named module，透過 `import` 使用產生的模組 |

將需要的 ZIP 原樣複製到 Visual Studio 使用者專案範本目錄，重新啟動 VS，然後在 Create a new project 搜尋 **Snap Hutao Plugin**。此流程不需要 VSIX（Visual Studio 擴充套件）。兩個 C++ 範本共用相同的 WinMD 介面契約，產生的專案透過 `CppWinRTBuildModule` 選擇投影模式。完整建置、匯入與封裝步驟請參閱[使用 SDK 建立第一個外掛](PluginSDK2-GettingStarted.md)。

## 3. 執行階段呼叫流程

```mermaid
sequenceDiagram
    participant U as 使用者
    participant H as 主機
    participant D as 原生外掛 DLL
    participant A as 主機 IPluginContext
    U->>H: 安裝/啟用 .hutao，確認 SHA256
    H->>H: Verify / ExtractApproved
    H->>D: LoadLibraryExW + GetExport
    H->>D: HutaoPluginCreate(1, result)
    D-->>H: IInspectable（一個擁有的參照）
    H->>D: QueryInterface(IHutaoPlugin)
    H->>D: OnLoad(context)
    D->>A: Register setting / Log
    H->>D: OnInstall（首次）
    H->>D: OnEnable
    D->>A: RegisterView / RegisterNavigationItem / RegisterCommand
    H->>H: 驗證 contribution 並提交 Active
    U->>H: 點擊外掛導覽項目
    H->>D: IPluginViewFactory.CreateView
    D-->>H: IPluginView.Element
    H->>H: PluginHostPage.ContentControl 承載 view
    U->>H: 停用或解除安裝
    H->>D: OnClosing / OnDisable（解除安裝時呼叫 OnUninstall）
    H->>H: 撤銷 contribution；DLL 留在處理程序中
```

- IInspectable 是 WinRT 物件的基礎介面。QueryInterface 透過 IID（介面 GUID）取得介面，不使用執行階段 reflection。HRESULT 是跨 ABI 的結果碼；語言投影會將失敗轉成例外。C# CCW（COM Callable Wrapper）和 RCW（Runtime Callable Wrapper）分別將受管理實作公開給 COM，以及將原生物件投影到受管理端。參照遵循 ABI 的 AddRef/Release 規則；不要直接跨界傳遞 CLR 物件位址或 C++ 實作指標。
- IPluginContext、Settings、Contributions 等由主機建立。外掛透過介面呼叫真正的主機服務。主機使用自己的導覽、通知和設定系統，不會對第三方公開內部 IServiceProvider。
- UI STA 是 Single-Threaded Apartment。控制項操作和生命週期回呼都在主機 UI 執行緒執行。背景工作透過預先擷取的 IPluginDispatcher 回到 UI。即使位於同一 OS 執行緒，兩個 .NET 執行階段也不會共用 SynchronizationContext.Current。
- 停用外掛不會卸載 DLL。Native AOT DLL 無法安全地 FreeLibrary。C++ 也採相同常駐策略，避免仍存活的 COM vtable、callback、XAML 型別和物件參照指向已解除映射的程式碼。要替換重建後的 DLL，請重新啟動主機。

## 4. 原始碼職責與相依方向

以下路徑相對於 `src/`：

| 路徑 | 職責 |
|---|---|
| Snap.Hutao.Plugin.SDK/contracts | 核心 HutaoPlugin.idl 與 HutaoPluginAbi.h |
| Snap.Hutao.Plugin.SDK/contracts/Services | C# First 業務契約；產生 Services.winmd |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection | GenerateHutaoContracts → CsWinRTGenerateProjection；PluginAbi |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK | C# facade 與 adapter；不參照主機 |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK.Native | C++ entry point 輔助標頭 |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging | 獨立 package 驗證函式庫；不載入 DLL |
| Snap.Hutao.Plugin.SDK/tools/PluginPack | 使用 Packaging 的命令列工具 |
| Snap.Hutao.Plugin.SDK/tests/PrototypeHost | 標準 WinUI App.xaml、MainWindow、MainPage；連結核心主機原始碼 |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin | Production host：NativePluginLoader、PluginResidency、PluginSession、PluginHostContext、PluginPriResources、SettingStore、PluginService、PluginPackageStore |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/UI/Xaml/View/Page | PluginPage、PluginSettingPage、PluginHostPage；管理、編輯設定、承載 view |

PrototypeHost 重用 loader、residency、session、context、settings store 的原始碼，但不執行 production PluginService 的安裝/更新交易，也不執行主應用程式的導覽邏輯。它是獨立偵錯和 ABI regression 工具，不是 production host 的替代品。範本位於 `templates/CSharpPlugin` 與 `templates/CppPlugin`；`samples/CSharpAot`、`samples/CppCore`、`samples/CppCompiled` 是可獨立執行的 regression 範例，不是第三方外掛的必要相依性。

## 5. 我應該如何開發？

日常使用 VS Build / Publish（C# NativeAot profile），再執行 `Pack-Samples.ps1`（Repository 範例）或 `Pack-Plugin.ps1`（外部範本）建立 `.hutao`。MIDL 由專案自動產生。Build-Sdk.ps1 僅供 SDK 發行者使用；Test-Packaging.ps1 僅供維護者 regression，不要求外掛作者執行。

SDK 原始碼根目錄依職責分成 `contracts`（IDL/ABI）、`libraries`（可重用函式庫）、`samples`（獨立執行範例）、`templates`（外部專案起點）、`tools`（命令列工具）、`tests`（測試主機）、`build`（建置指令碼）。CppCore 和 CppCompiled 是不同 DLL；載入 XBF 不再由 ID 選擇。

既有 game extension library 透過已核准 package 的 `gameLibraries` 宣告交給既有 Island 啟動服務，不會透過外掛 ABI 暴露 process control 操作。舊版程式碼比較請參閱[Migration](PluginSDK2-Migration.md)，XAML 資源邊界和完整範例請參閱[XAML](PluginSDK2-Xaml.md)。

| 目標 | 實際作法 |
|---|---|
| 撰寫 C# 外掛 | 使用 C# Native AOT 範本，設定 SDK NuGet source，發行 x64 原生 DLL |
| 撰寫 C++ 外掛 | 使用 header 或 module 範本，指向 SDK WinMD 與原生標頭，建置 x64 DLL |
| 建立 UI | 以程式碼建立控制項，或將 compiled XAML XBF 嵌入同名元件 PRI。C# 可從範本頁面開始 |
| 測試外掛 | 準備 staging → PluginPack pack → PrototypeHost Inspect and load → 選擇 view/command |
| 修改外掛程式碼 | 關閉測試主機，重新建置/封裝並重啟；Disable/re-enable 只測 lifecycle |
| 發行給使用者 | 發佈 `.hutao`；使用者在 production plugin manager 確認來源/hash 後核准再啟用 |
| 擴充主機 API | 先設計並審查 ABI/IID、capability、threading、ownership、版本與 tests；不要直接參照內部業務型別 |

C++ compiled Page 使用 component DLL 與 embedded PRI。PrototypeHost 初始化、Click 和 async ABI 有成功的使用者測試回報。Production app 已整合相同 PluginPriResources；enable/startup/update 不再拒絕 compiled package。新的 production build/runtime 尚未驗證。App 保留 XAML compiler 對現有 control library 的自動 provider discovery，並明確實作 IXamlMetadataProvider，在 generated provider 後查詢 plugin provider。C# 範本/範例透過同名元件 PRI 與 metadata provider 載入 compiled XAML。既有 V2 loose package 繼續使用原 ABI。命令請見[Getting Started](PluginSDK2-GettingStarted.md)，介面請見[API](PluginSDK2-API.md)，套件規則請見[Packages](PluginSDK2-Packages.md)，歷史技術問題請見[Engineering Notes](PluginSDK2-EngineeringNotes.md)，驗證證據請見[Testing](PluginSDK2-Testing.md)。
