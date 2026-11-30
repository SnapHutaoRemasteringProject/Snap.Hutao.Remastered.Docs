# SDK 2.0 工程筆記（Engineering Notes）

本文記錄 2026-11-26 至 27 日 aot/plugin branch 開發期間的錯誤、修正方式、重現流程與尚未驗證風險。請先閱讀[架構](PluginSDK2-Architecture.md)與[快速入門](PluginSDK2-GettingStarted.md)。這裡保留歷史失敗方案，**不是目前建議設定**。測試狀態只適用於所列 commit/環境：Pass 表示有實際回報、Fail 表示實際失敗、NotRun 表示尚無後續實測。部分原始 log 未完整保存在 repository，因此只記錄能確認的錯誤，不虛構 HRESULT、輸出或測試結果。舊版本通過不等於目前 HEAD 已驗收。

## 1. Toolchain、MIDL 與 projection 產生

### E01：WinMD reference 不完整或版本混用

早期 script 要求手動提供 WinAppSDK WinMD；只提供 WinUI metadata 目錄，不能保證其參照的所有型別都已定義。WinMD 是 Windows Runtime metadata，不是 CsWinRT 產生的 managed DLL。Microsoft.UI.Xaml.winmd 內的型別也參照 Composition、Dispatching、Input、InteractiveExperiences 等元件；MIDL、cppwinrt、cswinrt 必須使用同一組已還原相依性。

修正歷程：[9f9d842](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/9f9d842728904fd32b13de568a1ac5b638881028) 接受 file 或 directory；[3b143fe](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/3b143fe921f0c8ac3f949346aba8ec505eeff88f) 將產生流程掛到 VS/MSBuild；[0d8a64d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/0d8a64d3d2679cb7661c273a698c151cfc0b4a9e) 處理版本化目錄與 WebView2 WinMD。

目前實作：Projection.csproj 的 GenerateHutaoContracts 相依 ResolvePackageAssets，並在 CsWinRTGenerateProjection 前呼叫 `build/Generate-Contracts.ps1`。Script 從此專案的 `obj/project.assets.json` 之 libraries、packageFolders 讀取實際還原版本，不遍歷整個 NuGet cache。對同一元件的同名 WinMD，選擇不超過 TargetPlatformVersion 的最高版本 metadata；沒有時使用未版本項目。拒絕同名重複檔案，將 reference 複製到 `artifacts/references`。MIDL 使用 Windows SDK UnionMetadata/Windows.winmd 與這些 reference 產生唯一的 Contracts.winmd。C++ solution build dependency 保證先建置 projection project。不要並行執行會寫入同一 artifacts 目錄的獨立 solution build。

驗證：實際 Debug x64 build log 顯示已列舉 dependency、MIDL 處理 IDL、產生 C#/C++ projection；舊設定 build 成功。早期缺型別錯誤原文未保存，不可把推測當成具體錯誤。目前 branch 重建 NotRun。

### E02：MSBuild 找不到 MIDL 使用的 C preprocessor

MIDL 會呼叫 C/C++ preprocessor `cl.exe` 處理 IDL。C# MSBuild Exec 的 PATH 不一定包含 VS C++ tools，因此一般 VS 或 dotnet publish build 不能假設已在 Native Tools shell 中執行。

[0d8a64d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/0d8a64d3d2679cb7661c273a698c151cfc0b4a9e) 新增 Find-MsvcCompiler：優先檢查 VSInstallDir/VSINSTALLDIR，適用時檢查 VCToolsInstallDir，再依序使用 vswhere 和 PATH；讀取 Microsoft.VCToolsVersion.default.txt，不寫死 VS edition 或 MSVC 小版本。找到後只為 script process 補上 `cl.exe` 目錄。VSInstallDir 尾端加 `.`，避免結尾反斜線影響右引號前的參數解析。

實際 log 找到 VS 18、MSVC 14.52.37025 Hostx64/x64/cl.exe、Windows SDK 10.0.28000.0。專案 TargetPlatformVersion 10.0.26100.0 和工具使用的 SDK version 是不同概念。之後 MIDL 成功，目前 script 尚未重新執行。

### E03：PowerShell metadata parser 損壞

[b8c9ea0](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/b8c9ea0cdfd5ded9ac64538b03d2c207fa306aed) 修正早期 Build-Prototype.ps1 中被截斷的 regex 及重複/損壞的 resolver 區段。這類錯誤在 script parsing/execution 層，不代表 MIDL ABI definition 錯誤。檢查自動文字取代時，特別注意 PowerShell `$Matches`、regex 和引號。修改後先 parse script，再實際執行。目前 script 是 `build/Generate-Contracts.ps1`；舊名稱只供歷史查找。

### E04：MSB3073 / Get-FileHash 導致 Publish 失敗

實際錯誤：Projection.csproj 的 Exec 呼叫 `powershell.exe -NoProfile ... Generate-Contracts.ps1`，exit 1，MSBuild 顯示 MSB3073。停用 terminal logger 後看到 MIDL 已處理 metadata，接著 Windows PowerShell 回報 Get-FileHash 不是可辨識的 cmdlet。

根因不是 Native AOT compile failure，也不是 NU1507，而是該環境無法使用非必要的診斷 hash command；ErrorActionPreference=Stop 令整個 generation target 失敗。修正 [cc13755](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/cc13755c3696a16e6425aefafc08de6d05a3432c) 移除契約產生結尾的 hash 列印，沒有取消 PluginPackage 完整性驗證。後續使用者回報 Projection、SDK、TestPlugin.Aot Release Publish 成功，但仍有 CsWinRT1028/1034、NU1507 warning。該歷史 publish Pass；目前 publish NotRun。

在 SDK root 重現/診斷：

```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```

MSB3073 是外部 command failure 的包裝錯誤，先找之前第一個具體 exception。不要盲目修改 TFM、SDK package version 或停用 target。Build-Sdk.ps1 distribution 結尾仍在 PowerShell 7 輸出檔案 SHA256；這和契約產生的 Windows PowerShell 5.1 路徑不同，必須分開驗證。

### E05：NU1507 與 CsWinRT1028

NU1507 是 Central Package Management 多來源 warning，建議設定 packageSourceMapping；它不是本次 Publish 失敗根因。依實際來源建立 mapping，不要為了消除 warning 改用不相容的 WinAppSDK。

CsWinRT1028 表示跨 WinRT ABI 的實作型別應標記 partial，讓 AOT optimizer 可產生 wrapper metadata。歷史 warning 涉及實作 IDisposable 的 PluginContext、RegistrationHandle 等 wrapper；之後 source 已標記 partial。不是每個一般 CLR 物件都必須成為 WinRT object，請檢查實際 ABI path，不要全面設定 NoWarn。目前 warning 清單需以新 build 確認。

## 2. C++/WinRT：headers、modules 與 generated code

### E06：C3779、C2039/C2059、C3536

實際 Debug build error：C3779 表示 Button::Click 的 auto return type 在定義可見前使用；C2039/C2059 表示 TestPlugin implementation type 沒有對應的 `as` member／template 語法解析失敗；C3536 表示前述 expression compile failure 的連帶結果，action 未初始化。

C++/WinRT 中 Button 繼承 ButtonBase，Click consumer implementation 來自 Controls.Primitives projection。只 include Controls 不一定讓 method definition 可見。傳統 header mode 要加 `<winrt/Microsoft.UI.Xaml.Controls.Primitives.h>`；module mode 要 import 對應 module。Win32 GetCurrentTime macro 也可能和 Timeline projection method 衝突，projection 前應 undef。

對 `struct TestPlugin : implements<...>`，`this` 是 implementation object pointer，不是 projection interface。先用 `auto self = get_strong();` 取得持有 reference 的 com_ptr，再用 `self.as<IPluginViewFactory>()` / `self.as<IPluginCommand>()` / `lifetime.as<IPluginAction>()` 執行 QI。不要將 implementation::T* reinterpret_cast 成 interface。Coroutine suspend 期間保留 get_strong()，避免 object 過早解構。

修正：[402d640](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/402d640221db13282e75f4d004a0aa2d3d360a7d)。之後實際 Debug build 通過；新 CoreView 的 Release build NotRun。

### E07：C2872 TestPlugin 歧義與 C++23 modules

從一般 DLL 改成 WinUI runtime component 範本後，IDL/XAML projection 產生 `winrt::TestPlugin` namespace。全域 `struct TestPlugin` 和 `using namespace winrt` 匯入的同名 namespace 衝突，引發 C2872；module 本身沒有更改 class 名稱。

修正 [e46c420](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e46c420a67ca8c0440ab317fcad46b85a5cf63dd)：implementation 改名 TestPluginImpl，export template 使用此型別；Page 使用完整 namespace `winrt::TestPlugin::Native::implementation::PluginPage`。

專案啟用 CppWinRTBuildModule、BuildStlModules、C++23，並停用傳統 PCH。XamlWorkaround.h 建立 Win32/COM 文字 header 與 projection module 的邊界；XamlGeneratedWorkaround.h 為 XAML compiler 仍輸出 textual include 的 translation unit 提供相容界線。MSBuild 的 InjectModuleImportsIntoXamlGenerated 在 ComputeXamlGeneratedCompileInputs 後，對 XamlTypeInfo.g、XamlTypeInfo.Impl.g、XamlMetaDataProvider、XamlLibMetadataProvider.g 設定 ForcedIncludeFiles，避免同一 translation unit 同時使用 textual 與 module projection。不要手動編輯 generated `.g.cpp`。

HutaoPlugin.hpp 依 WINRT_IMPORT_MODULE 選擇 import 或 include。`instance.template as<IInspectable>()` 中 instance 型別相依於 T；`template` 是 C++ 消歧義 keyword，告訴 compiler `as` 是 member template，不是小於符號。

實際使用者 log：Debug x64 solution 顯示 6 succeeded、0 failed、2 up-to-date；generated XAML translation unit 與 DLL link 成功。該次 compile 為 Pass，不代表 runtime 或目前 Release 通過。參考：[OpenNet XamlWorkaround.h](https://github.com/hoshiizumiya/OpenNet/blob/master/OpenNet/XamlWorkaround.h)、[CppWinRTModulesWinUI3Example](https://github.com/YexuanXiao/CppWinRTModulesWinUI3Example/commit/43a095f8e512252aeb7559577194b482624ea8ac)。一般第三方 C++ 範本仍使用 headers，不要求 modules。

## 3. 原生 DLL、ABI 與生命週期

### E08：Build 產物不是 Native AOT DLL

C# TestPlugin.Aot 一般 Build 產生 managed input。即使專案設定 PublishAot=true，也不代表 native publish 已完成。必須使用 NativeLib=Shared、win-x64、`dotnet publish`，檢查 PE 為 native、沒有 CorHeader 並匯出 HutaoPluginCreate。C++ Link 則直接產生 native DLL。

Pack-Samples.ps1 分開 managed publish directory 和 native C++ configuration directory，明確建立 staging，只封裝 plugin DLL 與必要資源。PluginPack 驗證 PE Machine、DLL flag、CorHeader，但不證明 export、相依性或 runtime 相容性。可在 Developer PowerShell 執行：

```powershell
dumpbin /headers .\artifacts\aot-plugin\TestPlugin.Aot.dll
dumpbin /exports .\artifacts\aot-plugin\TestPlugin.Aot.dll
dumpbin /dependents .\artifacts\aot-plugin\TestPlugin.Aot.dll
```

過往有成功 publish/封裝回報；目前建立三種套件及 negative fixtures 為 NotRun。

### E09：C ABI、COM 參照與 Native AOT 常駐

Entry 統一為 Cdecl `HutaoPluginCreate(uint32_t abiMajor, IInspectable** result)`，回傳 HRESULT。先令 result=null，不相容的 ABI major 應拒絕。WinRT 介面本身使用規定的 vtable 呼叫慣例，不可把 export 的 Cdecl 套用到所有 COM method。NativePluginLoader 取得 export，PluginAbi.Import 查詢 IHutaoPlugin IID，並釋放原本 owned reference。C# PluginExport 初始化本模組 ComWrappers 並包裝 PluginAdapter。C++ detach_abi 將一個 owned reference 交給呼叫端。不要複製 managed object 位址，也不要讓主機與外掛各自產生不同 IID。

NativePluginLoader 快取 HMODULE 且不呼叫 FreeLibrary。PluginResidency 依 ID/path/version/hash 限制及隔離 session。邏輯 Disable 會撤銷 registration、關閉 view、等待受追蹤的 async operation，但不等於實體 unload。這不是可選最佳化：AOT DLL 不支援 unload，WinUI 也可能快取 metadata 與 object。Reference-count 壓力、失敗路徑、多外掛 residency 的實際測試 NotRun。參閱 [.NET Native AOT libraries](https://learn.microsoft.com/dotnet/core/deploying/native-aot/libraries)。

## 4. Compiled XAML：Page 建構成功不代表資源能載入

### E10：外部 UserControl/Page 的 ms-appx resource path

使用者引用 [microsoft-ui-xaml#6299](https://github.com/microsoft/microsoft-ui-xaml/issues/6299)：從 app package/directory 外載入 UserControl 時，InitializeComponent 會拋出 XamlParseException，Cannot locate resource，URI 為 `ms-appx:///Plugin/PluginUserControl.xaml`。我們先改成 Page（[49c73db](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/49c73db0d1663fbe059a4cd6a37768643a7c8f67)），但實際外掛仍回報 `ms-appx:///TestPlugin.Native/PluginPage.xaml` 找不到資源。

根因是資源解析界線，不是單純 Page/UserControl 繼承差異：XAML compiler 產生的 InitializeComponent 使用相對於主機 package 的 URI；plugin DLL 解壓在外部 workspace。LoadLibrary 不會把該目錄變成主機應用程式的資源根目錄。XBF 是編譯後的二進位 XAML，PRI 是資源索引；WinMD/metadata provider 提供型別資訊，但不會自動讓資源 URI 找到正確 XBF。

### E11：make_self 會自動呼叫 InitializeComponent；延遲載入必須明確實作

呼叫流程：`make_self<implementation::PluginPage>()` 建構後會檢查是否有可存取的無參數 InitializeComponent，若有就呼叫。此時 plugin context 尚未傳入 Page。只使用 default constructor 無法阻止自動呼叫。第一個修正 [153d43f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/153d43f5ac8a82636820009520bfed1c7934dbc7) 以 private using 隱藏 base loader；之後 [aefd31d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/aefd31d147c3fbef9129ee9c0e1dbb34bf0d46e5) 改為明確的空 InitializeComponent hook，並在 breakpoint 前後記錄 log。

```cpp
void PluginPage::InitializeComponent()
{
    // 此時尚無 plugin context，不執行 generated host-relative resource load。
}
```

建構後 InitializePluginView(context) 使用已驗證的 PackageDirectory，轉換 path separator、逐段進行 URI escape，產生 `ms-appx:///C:/.../views/PluginPage.xaml`（實際部署為 XBF），設定 `_contentLoaded`，再呼叫 `Application::LoadComponent(*this, uri, ComponentResourceLocation::Application)`。保留 generated Connect/GetBindingConnector，才能讓 x:Bind、命名元素與 Click code-behind 正常工作。Load 失敗後不可重用半初始化物件。

舊 Debug harness 有 Page 載入與顯示成功回報；先前 relative URI 已確認失敗。完整原始 log 未保留，不可宣稱所有 x:Bind/theme/template、多 instance、URI、MSIX 情況都通過。重現時檢查 InitializeComponent deferred、make_self returned、LoadComponent URI、LoadComponent returned successfully，接著實際點擊按鈕。目前標準範本與 Release/AOT 為 NotRun。

### E12：XAML metadata provider 與控制項資源初始化

NativePluginLoader.GetMetadataProvider 從已 mapping 的 DLL 透過 DllGetActivationFactory 取得 runtimeclass factory、ActivateInstance，再 QI IXamlMetadataProvider；並分別釋放暫存的原始參照。Metadata provider 負責解析 XAML 型別與成員，必須和資源路徑問題區分。

舊 code-based PrototypeApp 自己實作 IXamlMetadataProvider，一開始只列舉 plugin provider，缺少一般 WinUI controls provider 和 XamlControlsResources 初始化。[2d05b8f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/2d05b8ff2b0d2668ccfd4e39fba239660cd89ffb) 補上 platform metadata 與控制項資源；後續標準範本取代這套手寫啟動流程（見 E15）。

目前 App.xaml.cs 使用 generated AddOtherProvider 註冊外部 provider，僅屬實驗。Provider 必須常駐，拒絕同名不同 path。Generated API 是否可用、generated schema cache、多元件資源行為都需要 Windows 實測。不使用 private global resource hook，也不注入主機安裝目錄。正式主程式拒絕 compiled mode。

## 5. C# Native AOT：動態投影、Binding、非同步

### E13：CsWinRT1034 / runtime type cast

XamlReader.Load 回傳 Object/projection object，FindName 回傳的實際 runtimeclass 不一定出現在 AOT 靜態分析所見的具體型別使用處。歷史 Publish 出現 CsWinRT1034，runtime view 建立時也遇過 cast 問題。JIT 可動態解析更多型別；不能由 JIT 成功推論 AOT 也會成功。

[153d43f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/153d43f5ac8a82636820009520bfed1c7934dbc7) 在主機 ParseXaml 標註 DynamicWindowsRuntimeCast(typeof(UIElement)，並在外掛 CreateViewCore 標註 StackPanel/Button/TextBlock/TextBox 等實際 cast target；使用 `as` 與具體 exception message 區分哪個 element 失敗。此 attribute 告訴 CsWinRT generator 需要哪些 runtime cast 型別，不是任意 CLR cast 的替代，也無法解決缺少 XAML 檔案。

舊 Debug 有 C# UI 載入回報，目前四種組合 NotRun。新的 SampleViewModel 使用 GeneratedBindableCustomProperty、partial、INotifyPropertyChanged；SampleCommand 實作 ICommand。BindingPage.hxaml 透過真正的 Binding、TwoWay、UpdateSourceTrigger 測試獨立 runtime 間的 CCW。這是驗證案例，不代表通用 AOT Binding 支援已確認。Event view 與 Binding view 必須分開測試。

### E14：Expected UI STA —— 進入 UI thread 不代表 await 後仍在 UI thread

實際現象：C# AOT Exercise ABI 在非同步流程中觸發 Expected UI STA。主機 DispatcherQueue 由 Windows 原生執行緒持有；主機 .NET 和 plugin Native AOT 的 SynchronizationContext.Current 則是各自 runtime 的受管理狀態。主機設定了 context，不代表外掛進入同一 OS UI thread 時，外掛的 Current 也已設定。

只在初次 ABI callback 設定 DispatcherQueueSynchronizationContext，仍不足以保證連續 await：Post 排入 callback 後，native dispatcher 重新進入外掛時，必須重新建立 plugin 端 Current；否則下一個 await 可能擷取 null，並由 ThreadPool continuation 存取 context。

[6b7d0d7](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/6b7d0d7ab147f482c199814c550c8aa6e32c45e3) 在 HutaoPlugin.cs 的 UiCall 實作 PluginUiSynchronizationContext。每個 Post 透過 queue.TryEnqueue，並在 callback 內執行 RunWithContext(this, ...)，最後在 finally 還原原 context；Send 拒絕跨執行緒同步 dispatch。SDK adapter 包裝 lifecycle、view factory、command、action 等；外部 WinUI event 使用 PluginContext.RunOnUiAsync。此方法要求呼叫端已在 UI，不是 worker 切回 UI 的 API；worker 應使用先前 CaptureDispatcher 取得的 PluginDispatcher。

最小 regression 想法：

```csharp
PluginDispatcher dispatcher = Context.CaptureDispatcher();
await Task.Yield();
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("first yield");
await Task.Yield();
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("second yield");
await counter.SetValueAsync(counter.Value + 1);
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("setting continuation");
```

另外測試 Task.Run 內 HasThreadAccess=false、dispatcher.InvokeAsync callback=true、返回原 command 的 await 後仍為 true，最後 dialog 正常完成。不要刪除 CheckThread、強制 ConfigureAwait(false)、在 UI 同步 Wait/Result，或將整個 command 放入 Task.Run。修正後完整 Windows async regression NotRun；錯誤尚未證明解決。

## 6. PrototypeHost：Debug 能啟動不代表 Publish 能啟動

### E15：JIT/AOT publish 啟動 FailFast、PRI 與標準 XAML startup 流程

舊手寫 Program.cs 直接呼叫 Application.Start，手動建立 Application/Window，未使用標準 App.xaml 產生的初始化。Debug harness 可執行，但兩個獨立 publish host 之後都回報啟動 FailFast。例外型別包含 XAML stowed exception/fail-fast（0xC000027B / 0xC0000602）。這些代碼是最後的包裝/離開訊號，不能單獨證明根因一定是 resources.pri。

[53e19ef](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/53e19efdc50d0dceedd90f16714aa7a58f31b151) 啟用 EnableMsixTooling 以使用 PRI publish 流程（仍為 unpackaged），並將 OnLaunched 原始 exception 記錄到 `%LOCALAPPDATA%/Snap.Hutao.Plugin.SDK.Tests/startup-error.txt`。之後使用者加入標準範本 [dde7938](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/dde7938dd4c410ce945cde48768240b0db5df499)；[e90a4ad](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e90a4ad83d7ab67f31f672dc22c017d1c2417cc6) 將舊邏輯搬到 App.xaml/MainWindow/MainPage，移除重複 entry point、範本意外覆蓋的 .NET 10/ARM64/floating package version；後續補上 ResolveReferences、GenerateProjectPriFile、publish 複製與驗證。

目前 PrototypeHost 使用 WindowsPackageType=None、WindowsAppSDKSelfContained=true，讓 WinUI 自行產生 startup code。Plugin DLL 不會再次初始化 Windows App Runtime。請檢查兩個實際 publish 目錄中的 resources.pri、EXE 型別、WinUI dependencies、XAML resources 與 startup log；以 WinDbg 檢查 stowed exception 內部 HRESULT/訊息，不要只看 RaiseFailFastException stack。若在 App.OnLaunched 前失敗，startup-error.txt 可能不會產生。

重現：依[測試](PluginSDK2-Testing.md)分別 publish JitRelease 和 NativeAot，啟動空主機，再載入 package。舊 Publish Fail；新範本 JIT/AOT NotRun。PRI 遺漏是重要檢查點，但不是已證明的唯一原因。

## 7. 正式主機、package 管理、發行與未決事項

[e90a4ad](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e90a4ad83d7ab67f31f672dc22c017d1c2417cc6) 移除獨立 Host project，將 loader/session/context/settings store/residency 搬至正式 Service/Plugin；PrototypeHost 透過 Compile Link 重用核心原始碼。之後恢復 install、navigation、設定編輯、command、update 與本機 SDK distribution。PrototypeHost 不涵蓋正式 management transaction 和主程式 window/DI lifecycle。

重要決策與 regression risk：

| 決策 | 原因與驗收 |
|---|---|
| 固定 ABI 與兩種語言 projection | 不依賴主機 CLR 型別；ABI 變更須做相容性測試 |
| Package hash 與解壓 allowlist | 避免誤載、損毀、path 衝突；不是安全 sandbox；Test-Packaging.ps1 有 negative cases，尚未執行 |
| 主機預先編譯 PluginHostPage 承載 UIElement | 避免 Frame.Navigate 面對未知 plugin type；測試多外掛 navigation、返回與 cleanup |
| Module 常駐、邏輯 disable | FreeLibrary 不安全；測試失敗、重複啟停、callback 和物件洩漏 |
| Settings 使用個別 JSON 檔案 | 保留同 ID/同型別舊設定；background atomic write 後更新 cache；測試 I/O failure 和 shutdown race |
| Staging update，restart 後明確 Apply | 不替換已 mapping DLL；新版成功前保留 backup；異常結束/transaction 中斷仍須 fault injection |
| C++ core 和 compiled 範例分開 | Resource 實驗不應阻擋基本 ABI；先前由同一 DLL 依 manifest PluginId 選擇路徑 |
| v1 migration 與 SDK distribution | 不載入舊 managed DLL；保留設定後重裝；NuGet 是開發相依性且未公開發行 |

### 目前驗收表（記錄至 00ebfee）

| 案例 | 歷史證據 | 目前 HEAD |
|---|---|---|
| Debug x64 solution | 6 succeeded, 0 failed | NotRun |
| C# Native AOT Release Publish | 修正 Get-FileHash 後成功，但有 warnings | NotRun |
| 舊 Debug harness C++ / C# UI | 有顯示成功回報 | NotRun |
| C++ compiled 外部 Page | 相對 URI Fail；明確延遲方式有成功回報 | NotRun / 實驗 |
| C# command 連續 await | Expected UI STA Fail；修正已 commit | NotRun |
| 舊 JIT/AOT publish host | 啟動 FailFast | NotRun（標準範本） |
| 四種 Release ABI 組合 | 沒有完整實測 | NotRun |
| C# AOT Binding / TwoWay / ICommand | 新範例 | NotRun |
| 正式主程式 MSIX/unpackaged、update/rollback、關閉、fault injection | Source 已接入 | NotRun |
| 外部範本、NuGet distribution、package negative、reference count/效能基準 | Source/scripts | NotRun |

後續記錄應包含 commit、Windows build、VS/MSVC/SDK version、configuration、host publish path、package hash、完整的第一個 error、最小重現、修正 commit、驗證命令與結果。先確認失敗階段是在 build、native mapping、ABI、XAML resource、type projection 或 threading，再決定修正方式。不要把所有問題都歸因於 AOT，也不要因 Debug 成功就省略正式驗證。

## 8. 後續遷移補充

[cf77cd8](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/cf77cd8eaf28baf540d53282eee9f21ca36536b8) 以已核准 manifest declaration、active snapshot 與使用前 hash check 恢復既有 Island 遊戲擴充，不新增任意 process-control API。[b03b634](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/b03b6349fa426ffcb30970f0c9beec3ecdf12cef) 提供可重用的 PluginXaml.hpp URI helper、範本 Build-Plugin.ps1、C# event await 修正與 package negative cases。完整 Windows regression NotRun。v1 EmbeddedResource/XamlReader.Load、實際 navigation 插入、game library declaration 遷移請見[Migration](PluginSDK2-Migration.md)；PRI/XBF 差異及尚未完成的全域資源整合請見[XAML](PluginSDK2-Xaml.md)。

### E16：標準 PrototypeHost 編譯 CS0103：找不到 AddOtherProvider

AddOtherProvider 不是 Application 公開 API，而是 XAML compiler 條件式產生的 App partial member。上游 [CSharpAppPass1.tt](https://github.com/microsoft/microsoft-ui-xaml/blob/main/src/XamlCompiler/BuildTasks/Microsoft/Xaml/XamlCompiler/CodeGenerators/CSharpAppPass1.tt#L90-L99) 在 `!ProjectInfo.GenerateProviderCode && !ProjectInfo.EnableTypeInfoReflection` 時產生；Pass2 的 `_AddOtherProvider` forwarding implementation 使用相同條件。`DoNotGenerateOtherProviders` 會將 GenerateProviderCode 設為 false。PrototypeHost 專案明確設定 `EnableTypeInfoReflection=false` 與 `XamlCodeGenerationControlFlags=DoNotGenerateOtherProviders`，並在 App.InitializeComponent 前呼叫 AddOtherProvider，註冊 `Microsoft.UI.Xaml.XamlTypeInfo.XamlControlsXamlMetaDataProvider`。停用自動 OtherProviders 產生後必須主動恢復平台 controls provider，否則標準 App.xaml 的 XamlControlsResources 可能無法解析。後續 plugin provider 仍透過 RegisterMetadataProvider 動態新增。不要修改 generated file，也不要使用 reflection。參考 Microsoft [#5318](https://github.com/microsoft/microsoft-ui-xaml/issues/5318)。實際 CS0103 已確認；修正後 Windows Debug、Release、JIT/AOT Publish 仍 NotRun。清理 PrototypeHost obj/bin 後重建；檢查 generated App.g.i.cs 的 AddOtherProvider declaration、XamlTypeInfo.g.cs 的 `_AddOtherProvider` implementation、空主機啟動與外部 Page 載入。此修正不等於 PRI resource mapping 已整合。

### E17：C++ Core 誤進 compiled Page

Log 顯示 Core 執行 Creating Page / LoadComponent URI，代表實際進入只應屬於 compiled mode 的程式碼。當時兩個 package 共用 TestPlugin.Native.dll，並由 PluginId 選擇 factory。舊 DLL、錯誤 package 或混用 build configuration 都可能導致，但沒有 breakpoint/hash 證據確認根因。使用者之後確認 Core 恢復正常。為消除範例間耦合，`d8979f7` 將兩者拆成不同專案與 DLL；`cb53dcb` 移至 samples/CppCore、samples/CppCompiled；`f7bbe39` 接受標準 `.xaml` 並保留舊 `.hxaml` input 相容。PrototypeHost 範例按鈕不再 fallback 到 bare DLL，並記錄 package ID/mode/entry/hash/viewId。Pack-Samples 明確要求 build configuration；Build-Samples 自動建置與封裝。已驗證的外部 Page/XBF URI 機制未修改，也沒有對正式主機開放 compiled。拆分後六種正向組合與一般 IL DLL 測試 NotRun；舊 Debug Core 成功不代表新專案已完成建置驗收。

### E18：移除 .hxaml 相容與 bare DLL 額外預檢

SDK 2.0 不要求向後相容：LoadXaml 只接受 `.xaml`，並保留已驗證的 manifest path check；package size 分類也只處理 `.xaml`。為觀察一般 C# IL DLL 在 JIT/AOT PrototypeHost 的實際行為，撤銷 f7bbe39 新增的 bare DLL/shared loader PE 預檢（ValidateNativeEntry）。正式 `.hutao` 原有 native PE/CorHeader 驗證及 trust confirmation 仍保留。Bare DLL 直接進入 LoadLibraryExW，只有 mapping 成功後才尋找 HutaoPluginCreate export。實際 Windows error code 尚未驗證（NotRun）。這不是新增一般 C# 外掛支援。

### E19：切換標準 .xaml 後 C# AOT LoadXaml 遭拒

2026-11-27 實際 log 顯示 C# OnInstall/OnLoad 已完成，但 CreateViewCore 呼叫 LoadXaml 時，在副檔名或已驗證 file list check 拋出 UnauthorizedAccessException，尚未呼叫 XamlReader。現有 source 與 Pack-Samples 使用 views/PluginPage.xaml；需依實際 request 和 manifest 分辨舊 DLL/package 或沒有 resource manifest 的 bare DLL。將兩項檢查拆開，輸出 path、plugin ID、宣告 XAML。Build-Samples 會清除舊 C# publish output/package、明確指定 publish output，並可只重建 CSharpAot。共用 NativePluginLoader 改用 CsWin32 P/Invoke，讓正式主程式與 PrototypeHost 產生相同必要 Win32 calls；ABI、module residency、search flags 和 bare DLL 診斷路徑不變。修正後 Windows 驗收 NotRun。

### E20：一般 C# IL DLL 實際載入結果與 VS-first 流程

使用者回報 JIT/AOT 主機都無法載入 `managed-fixture/TestPlugin.Aot.dll`。AOT log 明確顯示 EntryPointNotFoundException: HutaoPluginCreate / Win32 127。LoadLibraryExW 已成功 mapping，但一般 Build 中的 UnmanagedCallersOnly 只有 metadata；只有 Native AOT Publish 會產生 native export。沒有新增 managed plugin loader。既有 `.hutao` PE check 與 bare DLL 診斷方式保留。

日常流程簡化：移除 Build-Samples.ps1；VS Build Solution 自動產生 contract 與 C++ DLL；C# 使用 VS NativeAot Publish profile；三個 sample 依需求 Pack-Samples，兩個外部範本只用 Pack-Plugin（不建置），新增 C# template Publish profile。內部 Generate-Contracts 仍自動執行；distribution/negative-case scripts 不屬日常開發。Plugin compiled XAML 仍依賴實體 XBF；當時 PRI-only 尚未驗證，因此不改動已通過的外部 URI 方式。新的 VS flow Windows 驗收 NotRun。

### E21：從實體 XBF 改用 PRI 內嵌資源

舊 absolute URI 曾成功載入 Page，但會重複部署 XBF 並需要 custom URI。`43dd0ce` 改用標準 generated InitializeComponent、DisableEmbeddedXbf=false、component PRI 封裝，以及 PrototypeHost ResourceManagerRequested + ResourceNotFound routing。上游 MRT ResourceMap.cpp 證明 TryGetValueWithContext 失敗也會觸發 ResourceNotFound；WinUI ModernResourceProvider.cpp 查詢 Files/ path，MRTResource.cpp 可載入 EmbeddedData。使用獨立 ResourceManager/Context 並複製 qualifier；不修改 host PRI、不實作 sealed ResourceMap、不使用 private hook。Package 要求同名 PRI 並拒絕獨立 XBF，也新增 negative cases 和實際 hit log。ResourceMap.TryGetSubtree 不會走此 callback；x:Uid 和完整 qualifier 行為尚未驗證。舊 Debug Pass 不代表 PRI-only Pass；新路徑當時 NotRun。正式主機仍拒絕 compiled，C# compiled 未實作。

### E22：C++ PRI-only 實測成功，正式主機整合

2026-11-27 使用者回報 TestPlugin.Native.hutao（SHA256 `585dd2390d3d29a887caf2ffffde072d620b0c9764f9e8c16b96fd9dfae030dc`）：Generated InitializeComponent returned、Last embedded resource 是 Files/TestPlugin.Native/PluginPage.xbf、兩次 Click、worker UI callback、async round trip、Exercise ABI 均完成。PRI-only 項目 Pass（host publish mode 未註明）。Commit c95e27c 將 PluginPriResources 移至正式 Service/Plugin，PrototypeHost 透過 Compile Link 重用。正式 App 在 GeneratedConstructor 的 PreConstruct 階段訂閱 ResourceManagerRequested；App.PluginXaml.cs 明確實作 IXamlMetadataProvider，沿用 generated provider 的自動依賴查詢並新增 plugin provider 查詢。不使用 DoNotGenerateOtherProviders，也不硬編碼第三方控制項 provider 清單。上游 CSharpTypeInfoPass2.tt 會在 pass1/pass2 產生獨立 XamlMetaDataProvider，但 App 的 public forwarding method 只在 pass2 產生；因此明確的 interface forwarding 使用獨立 generated provider。XamlProjectName 固定為原專案名稱安全化後的 Snap_Hutao_Remastered。Enable/startup/update 的 compiled gate 已移除。新的正式環境編譯與執行 NotRun；由於 C# compiled 尚未實作，loose / IPluginUi 仍保留。E16/E21 是歷史狀態，請以本節與目前 API/XAML 指南為準。

## C# First 後續架構決策

新增業務契約改用 CsWinRT 2.3.1 C# Authoring → WinMD → 統一 consumer projection。保留已驗證的核心 ABI，避免整個主程式 public API 含有不符合 WinRT 型別規則的型別，以及 generator 階段的相依衝突。請參閱[Authoring 架構與驗證](PluginSDK2-Authoring.md)。SourceGeneration PR #2 負責 XAML/AOT analysis 與 source generation，不取代 WinMD authoring。目前 Windows 實測 NotRun。

## E16：CsWinRT 2.3.1 Authoring + WinMDOnly 缺少 WinRT.Module

實際 Windows build（正式主程式 Debug / win-x64 / PublishAot=true）在 Services.Authoring project 回報 `ExportsType.g.cs(16,20): error CS0234: The type or namespace name 'Module' does not exist in the namespace 'WinRT'`。本機 SourceGeneration test package 已成功產生，restore 成功；錯誤發生於 Authoring 專案編譯，主專案與 Native AOT 原生編譯尚未開始。

[Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L183-L190) 在 WinMDOnly mode 略過 GenerateSources；但 [Execute](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L539-L551) 在 CsWinRTComponent=true 時仍產生 ExportsType.g.cs，呼叫 `global::WinRT.Module.GetActivationFactory`。該 Module 原本由 `cswinrt.exe -component` 產生。修正方式：移除 CsWinRTGenerateWinMDOnly 及其 CompilerVisibleProperty，保留完整 Authoring，並透過 ReferenceOutputAssembly=false 的 build dependency 只消費 WinMD。不要手寫 Module、升級 dependency 或關閉 AOT diagnostics。原始失敗已觀察；修正後 Windows build NotRun。
