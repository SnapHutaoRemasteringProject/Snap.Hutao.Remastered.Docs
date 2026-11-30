# SDK 2.0：C# First 業務服務 Authoring（優先支援 Native AOT）

## 架構與目的

Snap Hutao 應用程式內的 service 在自己的 DI container 中執行。外掛只使用公開 WinRT 介面的投影，不會參照並重新編譯應用程式的業務實作。**C# First** 表示新的業務 ABI 由 C# 介面定義，CsWinRT Authoring 自動產生 WinMD，再由 CsWinRT / C++/WinRT 為消費端產生 ABI 程式碼。這不是透過 runtime reflection 匯出所有 public method，也不會自動共用 CLR 物件。

```mermaid
flowchart LR
  A["C# 介面 contracts/Services"] --> B["CsWinRT Authoring"]
  B --> C["Services.winmd"]
  D["既有核心 IDL"] --> E["MIDL → Contracts.winmd"]
  C --> F["統一 C# Projection"]
  E --> F
  C --> G["C++/WinRT"]
  E --> G
  F --> H["應用程式 / C# Native AOT 外掛"]
  G --> I["C++ 外掛"]
  H --> J["GetService(IID) → 應用程式真正的 DI service"]
  I --> J
```

既有 HutaoPluginCreate、14 個核心介面及 IID 均維持不變。新增業務契約不再手寫 IDL。正式主專案仍負責實作業務邏輯；Authoring 專案只編譯公開契約。這個建置邊界可避免相依循環，也避免把主程式實作帶進外掛。

## 為什麼不對整個應用程式直接啟用 CsWinRTComponent？

CsWinRT 2.3.1 Authoring 是掃描公開 API 的元件產生器，不是會依任意標記自動挑選所有 CLR method 的 proxy 產生器。目前主程式 `Service/Game/IGameService.cs` 包含 `ValueTask<ValueResult<bool,string>>`、`Func<string,Task<ValueResult<bool,string?>>>`、`GameAccount` 與 `IAdvancedCollectionView<GameAccount>` 等簽章。這些型別不能直接成為 WinRT ABI。既有 XAML 型別、公開泛型、DI 與其他產生程式碼也需要檢查。Suppress 診斷並不能讓這些型別變成合法 ABI 型別。

公開契約放在獨立的 Authoring 專案。它使用完整元件產生流程建立 WinMD，而主程式繼續實作 service。這個邊界讓 Projection 先讀取契約，再由主程式參照。若在主程式內產生契約，Projection 會依賴主程式，主程式又依賴 Projection，形成 project reference 循環。

新增 service 時，先在 `contracts/Services` 定義 WinRT 可表示的介面並指派穩定 IID（介面識別碼），再重新建置 Projection，最後在主程式 `PluginHostContext` 實作授權與分派。例如回傳字串的非同步方法使用 `IAsyncOperation<string>`，由 host 在內部將既有 async service 轉接至此 WinRT 介面。介面簽章和 host 實作可各自演進。

### 重現整個主程式 Authoring 的診斷

在命令列將 CsWinRT 內建的 `CsWinRTComponent` 設為 `true`，即可重現整個主程式的實驗。主專案會啟用診斷 log，並把既有 `Contracts.winmd`、`Services.winmd` 作為輸入，供產生器解析介面參照。MSBuild 預設會把 `-p` 屬性傳給 project reference；主專案使用 `GlobalPropertiesToRemove`，讓開關只套用於主專案。獨立契約專案仍依自己的設定產生 WinMD。

```powershell
$project = '.\src\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj'
dotnet build $project -c Debug -p:Platform=x64 -p:CsWinRTComponent=true -tl:off -bl:authoring.binlog
```

在 `authoring.binlog` 搜尋 CsWinRT 診斷。CsWinRT 2.3.1 在公開宣告不符合 WinRT 規則時會中止本次 Authoring，不會只輸出合法介面的部分 WinMD。對 `ValueTask<ValueResult<...>>` 這類型別，先定義 WinRT 可表示的 service 介面，再於 host 內轉接既有回傳型別。consumer 端的 `CsWinRTIncludes` 只限制要產生投影的 namespace，不會改變元件端掃描的公開宣告。獨立 Authoring 專案也曾遇到 WinMD-only mode 產生 `ExportsType.g.cs`、卻缺少相依 `WinRT.Module` 的問題，請見下方建置機制。主程式遷移成功的條件是公開介面通過掃描、產生的 WinMD 可由 consumer 參照，且一般版與 Native AOT 都通過 Windows 驗證。請參閱 [CsWinRT 2.3.1 產生器實作](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L151-L189)及 [SourceGeneration #1](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/issues/1)。

## 第一個真正的 service：IHutaoGamePathService

Source：`src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs`。

```csharp
[Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
public interface IHutaoGamePathService
{
    IAsyncOperation<string> LocateAsync();
}
```

- IID 固定，不要改變既有介面的方法順序。未來不相容的擴充請新增介面與 IID。
- `LocateAsync` 使用主程式既有的 `IGameService.GetGamePathAsync()`（內部呼叫 `IGamePathService.SilentLocateGamePathAsync()`）。找到時回傳 path，找不到時回傳空字串；exception 透過 HRESULT/WinRT async object 傳遞。它可能把找到的 game path 同步到主程式設定，因此不是純 read-only query。
- Package 必須宣告 `"game-path"` capability。Host 在提供物件及每次呼叫時都會檢查 capability。呼叫也要求 Active 階段和 UI STA。Async task 納入 session DrainAsync。外掛即使快取介面，也無法繞過 shutdown 後的檢查。這不是 OS 安全 sandbox。
- PrototypeHost 不參照主程式 game service，而是透過相同 async 介面提供明確的 synthetic fixture path。Production DI 必須在實際主程式驗證。

C# 外掛：

```csharp
Context.RegisterCommand("locate", "Locate game", async () =>
{
    var service = Context.GamePath;
    if (service is null) return; // 未授權、舊版 host 或 service 不可用
    string path = await service.LocateAsync();
    // 非空表示尋找成功。
});
```

C++/WinRT（header mode）：

```cpp
#include <winrt/Snap.Hutao.Plugin.Services.h>

using namespace winrt::Snap::Hutao::Plugin::Services;

auto service = context.GetService(winrt::guid_of<IHutaoGamePathService>()).try_as<IHutaoGamePathService>();
if (service)
{
    auto path = co_await service.LocateAsync();
}
```

Module mode 使用 `import winrt.Snap.Hutao.Plugin.Services;`，請參考 samples/CppCore。不要從 worker 直接呼叫此 service；透過既有 dispatcher 回到 UI。C# facade 會轉換具體介面，不會依賴 reflection 動態尋找任意 service 型別。建立 game service 不需要啟用新的 runtimeclass，也不需要 DllGetActivationFactory。

## 建置機制與 AOT

Authoring 專案設定 `CsWinRTComponent=true` 並使用完整元件產生流程；不啟用 CsWinRTGenerateWinMDOnly。CsWinRT 2.3.1 同時啟用兩者會產生 `ExportsType.g.cs`，卻略過它相依的 `WinRT.Module`，造成 CS0234。請停用 `CsWinRTGenerateProjection` 和 `CsWinRTAotExportsEnabled`。即使產生了元件程式碼，consumer 仍只使用其 WinMD，不會 link 或 activate Authoring assembly。詳見 [Engineering Notes](PluginSDK2-EngineeringNotes.md)。Source reference：[Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs)、[Helper.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Helper.cs)、[Authoring.targets](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/nuget/Microsoft.Windows.CsWinRT.Authoring.targets)。

Projection 以 `ReferenceOutputAssembly=false` 參照 Authoring 專案；產生的 `Services.winmd` 放在 `artifacts/metadata`，並與既有 `Contracts.winmd` 一同成為 CsWinRTInputs。兩個 namespace 都加入 CsWinRTIncludes。主程式與 C# 外掛只使用 Projection；C++ Core 和外部 C++ 範本參照兩個 WinMD。Build-Sdk.ps1 將 Services.winmd 隨 native SDK 一起發行。C# NuGet projection DLL 包含新介面，不會增加對 Authoring DLL 的 runtime dependency。

產生 `Contracts.winmd` 時，MIDL（介面定義編譯工具）會先使用專案 `TargetPlatformVersion` 對應的 Windows SDK，目前為 10.0.26100.0。如果該版本不完整，則選擇已安裝且較新的完整版本。MIDL tools、`Windows.winmd` 和 headers 一律來自同一套 SDK。建置輸出會記錄所選版本。

主程式 PluginHostContext 是 source-visible partial type，直接實作產生的介面。CsWinRT 2.x AOT optimizer 可分析其 CCW（將 managed object 暴露給 COM 的包裝器）和封閉的 `IAsyncOperation<string>` ABI。若使用 OptIn 而非 Auto，請依診斷將 GeneratedWinRTExposedType 等必要 metadata 加在原始宣告，不要只加在其他 Roslyn generator 的輸出。沒有 runtime reflection scan、手寫 vtable 或額外 .NET runtime。Native AOT publish 仍須檢查 analyzer warning 與 async/COM reference lifetime。

## 主程式如何使用 SourceGeneration

[SourceGeneration PR #2](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/pull/2) 已合併。主程式從一般 NuGet source 還原[版本 1.3.19](https://www.nuget.org/packages/Snap.Hutao.Remastered.SourceGeneration/1.3.19)，版本記錄於 repository 根目錄的 `Directory.Packages.props`。這個 Roslyn source generator 為 C# 型別產生 dependency properties、binding 相關程式碼與診斷。Windows Runtime 契約編譯為 WinMD，則由獨立 Authoring 專案中的 CsWinRT 完成。

若編譯出現 `SHSGAOT`，先依診斷找出原始型別宣告。兩個 Roslyn source generator 讀取相同輸入宣告；不要假設其中一個會在同次編譯看到另一個剛產生的 property。依診斷將 WinRT AOT 所需 opt-in metadata 放在輸入 source 上。[Source generator 驗證指南](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/blob/main/docs/developer-validation.md)說明如何執行 tests、檢查 generated file，並確認應用程式實際還原的版本。

## 本機驗證（尚未在 Windows 執行）

1. 在 SDK 根目錄執行以下命令，確認兩個 WinMD、Projection 產生的 source，以及 IHutaoGamePathService 固定 IID。
```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64 -tl:off
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64 -tl:off
Get-ChildItem .\artifacts\metadata\*.winmd
```
2. 在 VS 重建 SDK solution Release x64，publish CSharpAot NativeAot，執行 `Pack-Samples.ps1 -Configuration Release`。
3. 分別啟動 JIT 與 Native AOT PrototypeHost，載入 CppCore 和 CSharpAot packages，執行 Exercise C# First service command。預期 fixture path 非空、有成功 log，且 await 後的 UI thread access 正確。
4. 在 production app 兩種建置設定安裝相同 package 並執行 command。在 `PluginService.LocateGamePathAsync` 和 `IGameService.GetGamePathAsync` 設 breakpoint，確認真正呼叫既有 DI service。未設定/找不到 path 時回傳空字串也是正常的業務結果。
5. 從 manifest 移除 game-path 後重新封裝，GetService 應回傳 null；透過 QI 取得介面後呼叫也必須被拒絕。測試 shutdown 中及 worker thread 呼叫、原始 HRESULT、重複呼叫、disable/re-enable。
6. 檢查 SDK package 和外部範本；Authoring implementation DLL 不可成為 runtime dependency。驗證不同 build/語言的 WinMD/IID 一致。將每項記錄為 Pass/Fail/NotRun；generator tests 通過不代表 Windows ABI 已通過。

目前只實作並 commit 第一個真正的 C# First 業務 service 與消費流程。Hutao 其他業務能力尚未移轉；舊 core IDL 保留。Windows build、AOT publish、四種組合、production service、negative cases 和外部發行全部 NotRun。
