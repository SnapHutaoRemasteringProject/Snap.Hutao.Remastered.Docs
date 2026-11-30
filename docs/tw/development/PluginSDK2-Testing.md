# SDK 2.0 驗收、疑難排解與 v1 遷移

請先閱讀[架構與開發模型](PluginSDK2-Architecture.md)。過往建置/執行失敗、原始診斷、修復 commit 與驗證界線集中於[工程筆記](PluginSDK2-EngineeringNotes.md)。本頁負責執行目前版本的 regression tests；不要以歷史 Pass 取代目前的 Pass。

新增 C# First service 的 WinMD/IID、四種組合與真正 DI 測試，請參閱[Authoring 驗收](PluginSDK2-Authoring.md)。在兩個 core 範例執行 Exercise C# First service command。PrototypeHost 使用 fixture；正式應用程式必須實際設 breakpoint 驗證 IGameService.GetGamePathAsync。

## 1. 建置與 regression

### A. Visual Studio 日常偵錯

1. 關閉先前的 PrototypeHost。開啟 `src/Snap.Hutao.Plugin.SDK/Snap.Hutao.Plugin.SDK.slnx`，選擇 Debug | x64，執行 Build Solution。MIDL/projection 與兩個 C++ DLL 會隨 Build 自動產生。
2. 在 Samples 對 TestPlugin.Aot 按右鍵 → Publish → NativeAot → Publish。檢查 `artifacts/aot-plugin/TestPlugin.Aot.dll`。C# Build 不能取代此操作。
3. 在 SDK root 的 terminal 封裝（唯一的日常 script）：

```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

若只重新發行 C#，可加上 `-Sample CSharpAot`；若只修改一個 C++ 範例，則加上 `-Sample CppCore` 或 `-Sample CppCompiled`。Script 不會重新 Build/Publish。修改 C# 前先關閉主機，且須等 Publish 成功才封裝。必要時清除舊的 `artifacts/aot-plugin`。不要將舊檔案誤認為新 publish 結果。

4. 將 PrototypeHost 設為 startup project 並按 F5。每次更換 package 前，先關閉整個 process 再啟動：

| 按鈕 | 載入套件 | 測試 view |
|---|---|---|
| C++ core | artifacts/TestPlugin.Native.Core.hutao | programmatic、loose |
| C++ compiled (experimental) | artifacts/TestPlugin.Native.hutao | main、x:Bind、Click |
| C# AOT sample | artifacts/TestPlugin.hutao | main、binding、programmatic |

範例 launcher 只填 package path。按 Inspect and load → Trust this package；選擇所有 Plugin view 並點擊控制項。C# main 檢查 counter、編輯並 Save；binding 檢查 OneWay/TwoWay 與 ICommand。選 Exercise ABI → Run command → 在 dialog 按 OK，確認 Command completed。接著執行 Disable and re-enable、Uninstall session。Bare DLL 沒有經驗證的資源 manifest，正常 UI 測試必須使用 `.hutao`。

### B. Release 主機矩陣

1. 在 VS 選擇 Release | x64，Build Solution。若 C# plugin code 有變更，重新 Publish TestPlugin.Aot（NativeAot）。
2. 在 SDK root 執行 `pwsh -File .\build\Pack-Samples.ps1 -Configuration Release`。
3. 對 PrototypeHost 按右鍵 → Publish → JitRelease → Publish，產生 `artifacts/jit-host/PrototypeHost.exe`；再選 NativeAot → Publish，產生 `artifacts/aot-host/PrototypeHost.exe`。兩個目錄都應有 resources.pri。不要混用或覆寫兩個 publish 目錄。
4. 分別啟動兩個已 publish 的 EXE，重複 A 的三種 package；每次換 package 前關閉 process。F5 Debug 不等於 Release Native AOT。
5. Package negative cases：執行 `build/Test-Packaging.ps1`（僅 maintainer regression）。一般 managed DLL 診斷見下方。

測試 workspace 位於 `LocalAppData/Snap.Hutao.Plugin.SDK.Tests`，與正式應用程式隔離；install marker 是測試 process 內的記憶體狀態。

## 2. 核心案例與證據

| ID | 步驟 | 必須看到的結果 |
|---|---|---|
| ABI-01 | 每種 host 載入 C++ core / C# AOT | Export、QI、OnLoad、OnInstall、OnEnable 完成；顯示真正 UIElement |
| UI-01 | 選 programmatic view 並點擊 Button | 原生控制項文字變更、notification 顯示；不經 XAML parsing |
| UI-02 | 選 loose view 並點擊按鈕 | 載入 manifest 的 `.xaml`，named control 與 Click callback 正常 |
| UI-03 | 在 C# Binding view 按 Increment、編輯 Message 並 Save | Counter OneWay 更新、TextBox TwoWay 更新 draft、ICommand 執行；重開 view 讀到已儲存值 |
| ASYNC-01 | 選 Exercise ABI 並按 Run command | int/bool/string settings round-trip；worker 無 UI access、dispatcher callback 有 access；dialog OK；C# 兩次 Task.Yield 與各階段 assertion 通過 |
| LIFE-01 | Disable and re-enable | OnDisable 後 UI/contribution 消失；同 package/module 新 instance 執行 OnLoad/OnEnable；不重複 OnInstall |
| LIFE-02 | Uninstall session | active 的 OnDisable/OnUninstall；不呼叫 FreeLibrary |
| LIFE-03 | 讓 plugin 故意 throw，重複啟停及開關頁面 | HRESULT/log 正確；沒有重複 contribution 或殘留 view/event/observer；失敗模組不能在此 process 替換 |
| PKG-01 | Test-Packaging.ps1 | 正常 package 通過；額外 file、path traversal、大小寫衝突、manifest 缺漏、DLL 遭修改都拒絕 |
| PKG-02 | 加入 managed DLL、錯誤架構、重複 ID、錯誤 hash | pack/verify/install 拒絕；掃描不執行 DLL |
| SEC-01 | 拒絕 trust、變更 package、管理員啟動、異常結束 | 未核准 hash 不載入；管理員 host 不 auto-enable；running marker 進入 recovery mode |
| SET-01 | 在主程式 settings page 修改/Reset 並 restart | Cache 與持久檔一致、plugin page refresh；模擬 I/O failure 不回報成功 |
| UPDATE-01 | 安裝 test v1、stage v2、restart/apply/enable | 舊 process 不替換；新版本成功前保留 backup；測試中斷及 rollback |
| GAME-01 | 測試 capability 缺漏、未宣告 path、重複 declaration、PE 錯誤、package 遭修改 | Validator 拒絕；不執行遊戲 |
| GAME-02 | 在遊戲允許的隔離環境驗證核准 active package 的 Island 啟動擴充 | 只有宣告的 library 進入這次啟動；未核准/停用、一般啟動與 Resume 不加入；不保證相容（NotRun） |
| NAV-01 | 多個 plugin contribution、跨頁 navigation/back、window 重建 | 內建 navigation 正常；plugin ID 唯一；PluginHostPage 承載 view，離開時關閉 |
| BUILD-01 | 正式應用程式 JIT/AOT MSIX 與支援的 unpackaged 執行 | 安裝、navigation、notification、setting、結束皆正常；既有 release 行為無 regression |

### 完整 host × plugin 矩陣

| Plugin 產物 | JIT PrototypeHost | Native AOT PrototypeHost |
|---|---|---|
| C++ Core（programmatic UI、loose .xaml） | 正向執行 | 正向執行 |
| C++ Compiled（XBF、x:Bind） | 正向實驗 | 正向實驗 |
| C# Native AOT | 正向執行 | 正向執行 |
| 一般 C# IL DLL（PublishAot=false，直接載入 bare DLL） | 使用者確認失敗：entry 不存在 | 實測 EntryPointNotFoundException / Win32 127 |

前六種組合應分別記錄實際執行結果；compiled XAML 仍是實驗。最後兩項是診斷案例，不代表支援一般 managed plugin。PrototypeHost 的 bare-DLL 偵錯 entry 不會額外做 PE 預檢，目的是觀察 Windows 原生 loader LoadLibraryExW 或 CsWin32 GetProcAddress 的實際錯誤。正式 `.hutao` 仍要求原生 x64 DLL，並保留 CorHeader 檢查。建立獨立診斷範例，不要覆寫 Native AOT 輸出：

```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```

Script 會用一般 managed DLL 取代有效 package entry，重新計算正確 SHA256，再要求 verify 拒絕；因此不能只用 hash 錯誤解釋拒絕。接著分別啟動 JIT/AOT PrototypeHost，手動輸入該 bare DLL 完整路徑（不要封裝），按 Inspect and load，只測試本機自行建置且可信的範例。記錄 LoadLibraryExW 是否成功。若失敗，記錄 Win32Exception.NativeErrorCode；若 mapping 成功但找不到 HutaoPluginCreate，記錄 CsWin32 GetProcAddress 的 EntryPointNotFoundException。2026-11-27 使用者回報兩種 host 都無法載入一般 IL DLL；提供的 AOT log 顯示 LoadLibraryExW 成功，但 GetProcAddress(HutaoPluginCreate) 回傳 ERROR_PROC_NOT_FOUND (127)。JIT 也失敗，但沒有完整 stack。這證實一般 Build 不會產生原生 export，不代表恢復 ALC managed loader。每項記錄 commit、SDK version、host path、package SHA256、Windows build、log 與 Pass/Fail/NotRun。正式 Snap Hutao 已接入 compiled mode，但仍須實際 build/runtime 驗證。

C++ compiled 是獨立實驗：重新建置 CppCompiled，封裝僅含 DLL + PRI 的新 package，選 C++ compiled (experimental)，確認 Generated InitializeComponent returned、`[PluginPRI] Last embedded resource` 為元件資源（不是 none）、x:Bind 文字及 Click。再測 theme、巢狀控制項、同名 resource、多個 plugin、兩種 publish host。標準範本 App 的 AddOtherProvider 接線也須驗證。失敗不影響 core programmatic/loose 測試。正式應用程式現在可安裝並啟用 compiled；C# 也重複相同步驟。額外用 `dumpbin /exports` 檢查兩個 export，以 `makepri dump` 確認兩頁 XBF 都是 EmbeddedData，並在 Binding page 驗證 counter/theme text 更新。

## 3. 目前狀態與發行門檻

曾回報的實際測試（舊 Debug harness）：兩種 DLL 都 build/publish/pack 成功，兩個 plugin 都成功載入 UI。C++ compiled Page 曾透過舊 standalone XBF/absolute URI 方式成功；使用者後續確認新 PRI-only path 成功（見下方 E22）。2026-11-27 使用者也確認 C++ Core 正常載入（專案拆分前）。拆分後專案、標準副檔名與六正兩負矩陣仍須重測。C# Exercise ABI 曾發生 Expected UI STA；後續提交的 synchronization-context 修正尚無完整 regression 證據。舊 JIT/AOT publish host 啟動都 FailFast，之後使用者引入標準 WinUI 範本。

本輪結構調整、正式主機整合、三種核心 UI、Binding 範例、本機 SDK 發行、update recovery 和測試 scripts 都是 source implementation；**沒有 Windows 執行環境中的新 build/run 結果**。不可將實作完成視為測試通過。正式合併/發行前必須執行以上測試，尤其標準 WinUI generated metadata provider、resource publish、C# AOT Binding、主程式 DI generator、關閉與 update fault injection。相較原始 Design.md 的差異：update 需要明確重啟 app；舊 package 要先移除並保留資料再安裝新版；正式主機 compiled XAML 已開放 source path 但 runtime 未驗收；NuGet 尚未發行；缺少 ABI reference count 壓力測試、完整交易 fault injection 與 production performance baseline。這些門檻需要後續真實 Windows log 才能關閉，不是隱含相容性保證。

## 4. 正式應用程式測試

開啟 `src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx`，使用 repository 既有 AOT/non-AOT build 與 MSIX publish 流程。不要修改應用程式 TFM、Windows App SDK 或 CI publish 設定來規避 plugin 問題。建議先用獨立 profile（repository 支援的 `SNAP_HUTAO_PROFILE_ROOT` 僅適用 unpackaged），避免碰觸使用者真正的 Plugins 目錄。在 plugin management page 安裝兩個 core `.hutao` 並執行上述案例；測試管理員確認、正常結束、模擬 crash、restart、update/rollback、舊 package 清單及資料保留。正式主程式包含核心 host 原始碼；PrototypeHost 透過 Compile Link 編譯這些檔案，不依賴 Snap.Hutao.Plugin.Host.dll。

## 5. 常見問題定位

| Error | 原因與檢查 |
|---|---|
| MSB3073 Generate-Contracts.ps1 | 外部 script exit code；使用 `-tl:off -v:normal` 查看真正的 MIDL/MSVC/WinMD error |
| Package entry must be native x64 DLL | C# 一般 Build、架構錯誤或 PE 損毀；重新 Native AOT Publish |
| LoadLibrary / missing export | 檢查 `dumpbin /exports`、`/dependents`、entry、VC runtime、native dependencies |
| XAML parsing failed / Cannot locate resource | 檢查 ui.mode、manifest path、resource hash；compiled 檢查 component PRI、logical resource key、EmbeddedData candidate；不要直接判定 ABI 失敗 |
| Specified cast is not valid / CsWinRT1034 | Native AOT 裁切 dynamic runtimeclass projection；對真正的 cast target 標註 DynamicWindowsRuntimeCast |
| Expected UI STA / 0x8001010E | worker 呼叫 host service，或 plugin runtime 的 synchronization context 在 continuation 消失；檢查 CaptureDispatcher、UiCall 與每個 await；不要移除 CheckThread |
| 0xC000027B / 0xC0000602 | XAML stowed exception / fail-fast；檢查 debugger `$stowedexception`、原始 HRESULT、startup-error.txt，不只看最後的 RaiseFailFastException stack |
| Debug 正常、Publish 啟動 crash | 比較 resources.pri、publish 輸出和 WinUI 初始化；標準專案須有 App.xaml 與 generated InitializeComponent；PrototypeHost 另外驗證 PRI 存在 |
| Plugin ID already mapped / restart required | Module residency/quarantine；關閉 process，不可 FreeLibrary |
| NU1507 | NuGet Central Package Management 多來源 warning；依實際 feed 設定 Package Source Mapping，不要誤判成 AOT error |

## 6. v1 → v2 遷移

完整逐行程式碼遷移請見[Migration](PluginSDK2-Migration.md)；compiled resources、PRI 與 loose XAML 範例請見[XAML](PluginSDK2-Xaml.md)。

舊版 Snap.Hutao.Plugin.SDK 1.0.0 是 netstandard2.0 build-only NuGet package（`IncludeBuildOutput=false`），透過 `.targets/GenerateHutaoPlugin` 在一般 Build 後自動建立 `.hutao`。舊 TestPlugin 也 ProjectReference 主程式，使用 [PluginMain]、AssemblyLoadContext 和主機內部 API。舊 README 可在刪除 commit 6ce3721469609913121c955c0115a01bde94dca5 的 parent commit 找到。它沒有提供安全的原生 hot reload。

| 舊版 | 新版 |
|---|---|
| SDK 1.0.0 build-only package | SDK 2.0 正式 C# facade NuGet + projection NuGet |
| [PluginMain] | HutaoPluginCreate export + `PluginExport.Create<T>` |
| ProjectReference 主程式 | 移除；改參照 SDK、projection 與相符 WinAppSDK |
| Build 產生 managed DLL | PublishAot/NativeLib=Shared 產生 native DLL |
| GenerateHutaoPlugin / HutaoPluginOutputPath | Publish 後明確 staging 與 PluginPack |
| 舊 PluginScopedPage / host ViewModel | 回傳真正 UIElement，由 host PluginHostPage 管理 visual tree |
| Embedded .hxaml + runtime reflection | manifest 宣告 `.xaml` + LoadXaml、events 或 AOT-generated Binding |
| 舊設定 API | 在 OnLoad 註冊 int/bool/string 與 `PluginSetting<T>`；相同路徑相容同名同型別設定 |
| inject/ | 明確 gameLibraries + game-libraries capability 恢復既有 Island extension；實際遊戲驗收待完成 |
| Harmony patch | 沒有通用替代；使用公開 contribution interface，缺少的業務擴充另行設計 |
| ALC unload | 邏輯 disable；native module 常駐至 process 結束 |

解除安裝舊 package（不要刪除 settings/data），以相同 ID 重建 SDK2 package 並重新確認 trust。保留設定名稱與型別。不要透過修改 manifest schemaVersion 或 DLL 檔名偽裝升級。遷移完成必須有真實 package、四種組合與正式應用程式 regression 證據。

### PRI-only package 驗證（維護者）

在 SDK root 執行 `pwsh -File .\build\Test-Packaging.ps1 -Package .\artifacts\TestPlugin.Native.hutao`。有效 package 應通過，並拒絕兩個負向案例：同步修改 manifest 後缺少 PRI，以及 standalone XBF。這只驗證 package 規則；embedded data 必須以實際 WinUI 執行和 makepri dump 驗證，請見 XAML Guide。

### 正式主機 compiled 整合驗收（E22）

2026-11-27 使用者 log（package SHA256 `585dd2390d3d29a887caf2ffffde072d620b0c9764f9e8c16b96fd9dfae030dc`）：TestPlugin.Native、compiled、`[PluginPRI] Last embedded resource: Files/TestPlugin.Native/PluginPage.xbf`、`Generated InitializeComponent returned`、兩次 `Compiled C++ XAML click`、worker callback、async round trip、Exercise ABI 完成。這些 PRI-only 項目為 Pass（未註明 host publish mode）；不能據此認定 x:Bind 顯示值、JIT/AOT matrix 或正式主程式 Pass。

正式整合 commit c95e27c：先在沒有外掛的情況下 Rebuild 主程式 Debug|x64，檢查既有 SettingsCard、DevWinUI theme、window、navigation、resources/custom controls。再安裝前述已通過的 TestPlugin.Native.hutao、enable、點 navigation，檢查 page/event/command、disable/re-enable，以及 restart 後 auto-load。接著驗證一般版與 Native AOT publish，以及升級至較高版本的 staged update/rollback。VS Output 應有 `[PluginPRI] EmbeddedData: Files/TestPlugin.Native/PluginPage.xbf`。若 generated provider type 名稱、IXamlMetadataProvider marshaling 或 App 初始化失敗，記錄第一個 compile error/exception；source 整合本身不算 Pass。所有新的正式主機整合檢查目前都是 NotRun。
