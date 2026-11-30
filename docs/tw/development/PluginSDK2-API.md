# SDK 2.0 API 參考

本參考依據 HutaoPlugin.idl、C# PluginContext.cs / PluginSettings.cs / HutaoPlugin.cs，以及正式主機的 PluginHostContext.cs。SDK 產品版本 2.0 與 ABI major 1 / minor 0 是不同概念。ABI 是 DLL 與主機之間的二進位介面；重構 C# 或 C++ 專案時，不可改變既有 IID 或 vtable 方法順序。

ABI、NuGet、主機與外掛的關係請先讀[架構與開發模型](PluginSDK2-Architecture.md)。[Engineering Notes](PluginSDK2-EngineeringNotes.md)說明 threading、marshaling、XAML 與建置方面的歷史問題。

新舊 API 的程式碼對照請看[遷移](PluginSDK2-Migration.md)，完整 UI 範例與 XBF/PRI 說明請看[XAML 開發指南](PluginSDK2-Xaml.md)。遊戲擴充程式庫是透過[套件](PluginSDK2-Packages.md)宣告的 contribution，不會新增通用的 process-control ABI。

新增業務服務由 C# Authoring 定義，請參閱[C# First 業務 API](PluginSDK2-Authoring.md)。C# 的 `Context.GamePath` 回傳 `IHutaoGamePathService?`；C++ 使用 `GetService(guid_of<IHutaoGamePathService>())`。`LocateAsync()` 需要 game-path capability 與 active UI STA，會呼叫主程式真正的 service，找不到路徑時回傳空字串。

## 1. 生命週期與 threading

| Callback | 執行時機 | 可執行的工作 |
|---|---|---|
| OnLoad(context) | 每個新 instance，export 成功後 | 儲存 context、註冊預設設定、讀取設定、記錄 log、註冊暫時 contribution；notification 暫存到 enable |
| OnInstall() | 首次 OnLoad 成功後，且 package hash 尚無完成安裝標記時 | 初始化私人資料並執行 idempotent migration；不要註冊 contribution |
| OnEnable() | OnLoad 與選用的 OnInstall 成功後 | 註冊 view、navigation、command；主機驗證 viewId，commit 後才顯示 |
| OnDisable() | disable、正常結束、enable 部分失敗 | 撤銷 token、取消 event 訂閱、取消工作、釋放物件；不要新建 view 或 dialog |
| OnUninstall() | 移除目前 active instance，在 OnDisable 之後 | 執行業務清理；主機預設保留使用者資料；移除 disabled 外掛不會再執行 DLL |

Lifecycle callback 不是 Windows DLLMain。主機在主要 UI STA（Single-Threaded Apartment）呼叫所有 callback。OnInstall 成功後記錄 marker；處理程序 crash 時無法保證第三方 file/network 副作用 exactly-once，因此安裝作業必須 idempotent。不要讓 C++/CLR exception 跨越原生邊界。C++/WinRT 和 CsWinRT 會將失敗轉換為 HRESULT，主機再記錄並清理。

View 生命週期：RegisterView 只註冊 factory。導覽時，主機呼叫 CreateView(viewId)、讀取 Element，並放進 ContentControl。離開時先呼叫 OnClosing，再將 element 從 visual tree 移除。每個 plugin session 同時間最多只有一個由主機承載的 view。不要在 OnLoad 存取尚未存在的 XamlRoot，也不要讓同一 UIElement 同時有多個 parent。

## 2. C# facade

`HutaoPlugin` 是外掛作者繼承的抽象類別。OnLoad 開始後才能使用 `Context`；它不會透過 ABI 傳遞。`PluginExport.Create<T>(uint, nint*)` 會初始化外掛端 ComWrappers、建立 T、匯出 IHutaoPlugin；T 必須有 public parameterless constructor。DLL 必須匯出 HutaoPluginCreate。成功時 `result` 是持有一個 owned reference 的 IInspectable，由主機釋放。

### PluginContext

| Member | 回傳 / 參數 | 限制與用途 |
|---|---|---|
| PluginId, PluginName, PluginVersion | string | Manifest metadata |
| PackageDirectory | string | 經驗證的解壓 workspace；視為唯讀；不是持久儲存目錄 |
| DataDirectory | string | 外掛專屬的持久資料目錄 |
| ApiMinor | uint | 目前主機 ABI minor = 0 |
| Settings | PluginSettings | 需要 settings capability |
| HasThreadAccess | bool | UI callback 中可用；background 使用先前 CaptureDispatcher 取得的物件 |
| Log(kind,message) | void | 在 UI STA 記錄；不需要 notifications 權限 |
| Notify(kind,message) | void | 需要 notifications；activation 期間暫存，active 時由主機顯示 |
| LoadXaml(relativePath) | UIElement | 需要 xaml + loose；只接受 manifest 宣告的 `.xaml` |
| ParseXaml(markup) | UIElement | 需要 xaml + loose；由主機 XamlReader.Load 解析，最大 1 MiB |
| ShowMessageAsync(title,message,primaryText="OK",secondaryText="Cancel") | `Task<DialogResult>` | 需要 dialogs 且處於 active；主機提供 XamlRoot；回傳使用者選擇 |
| RegisterView(id,factory) | IDisposable | 需要 navigation；註冊 `Func<PluginView>`；viewId 在 plugin 內唯一 |
| RegisterNavigationItem(id,title,iconGlyph,viewId) | IDisposable | 需要 navigation；參照已註冊 viewId；iconGlyph 為一個 Unicode scalar 或空字串 |
| RegisterCommand(id,title,execute) | IDisposable | 需要 commands；execute 為 `Func<Task>`；不要啟動未 await 的長時間工作 |
| CaptureDispatcher() | PluginDispatcher | 只在 UI thread 呼叫；回傳可傳給 worker 的 dispatcher |
| InvokeAsync(Action) | Task | 從 UI 進入 dispatcher callback；worker 必須使用先前擷取的 PluginDispatcher |
| `RunOnUiAsync(Func<Task>)` | Task | 用於 plugin UI event；設定 plugin synchronization context，讓後續 await 回到 UI；不是 worker→UI 切換 API |
| Dispose() | void | SDK 內部也會清理註冊；作者不可提早 Dispose 主機 context |

NotificationKind: Information=0、Success=1、Warning=2、Error=3。DialogResult: None=0、Primary=1、Secondary=2。取消或關閉 dialog 不代表 Primary。每個 plugin 同時間只能有一個 SDK dialog。

### Settings

只支援 int（Int32）、bool（Boolean）、string（String）。在 OnLoad 註冊預設值：

```csharp
private PluginSetting<int> counter = null!;
private PluginSetting<string> message = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Number of clicks");
    message = context.Settings.Register("Message", "Default Message", "Saved message");
}
```

`PluginSetting<T>` 中，Name 是設定名稱；Value 同步讀取 cache；SetValueAsync(T) 等待寫入磁碟、更新 cache 與通知完成；ResetAsync() 還原註冊的預設值；Subscribe(Action) 訂閱已持久化的變更並回傳 IDisposable。只有 active 時可寫入。不要在 OnInstall/OnLoad 隨意寫入；安裝遷移的私人資料請用 DataDirectory。外掛內的名稱不分大小寫，重複註冊會失敗。上限：128 個設定、32 個 observer。

```csharp
IDisposable subscription = counter.Subscribe(() => countText.Text = counter.Value.ToString());
await counter.SetValueAsync(counter.Value + 1);
await counter.ResetAsync();
// 關閉頁面時：
subscription.Dispose();
```

持久化檔案位於 `Plugins/<id>/<name>.json`。每個檔案儲存原始 JSON primitive，不是序列化成字串的 JSON object。同名且同型別的舊設定會載入；型別不符時使用預設值並記錄 log。Reset 會寫入空檔案作為舊版相容的清除標記。寫入由主機 background 執行，成功之前 Value 不變。不要從外掛直接修改設定檔，以免繞過 cache、observer 與 serialization。

### Background work 與 UI thread

兩個獨立 Native AOT DLL（外掛和主機）各有自己的 .NET runtime。Windows DispatcherQueue 是可共用的原生物件，但 SynchronizationContext.Current 屬於各自的受管理 runtime。SDK 從 ABI callback 進入 C# 時會建立外掛端 context，並在每個 Post callback 重新設定。在仍需呼叫主機服務的路徑上不要使用 ConfigureAwait(false)。

```csharp
private async Task ExecuteAsync()
{
    PluginDispatcher dispatcher = Context.CaptureDispatcher();
    string dataDir = Context.DataDirectory; // 一般字串在 UI 擷取
    await Task.Run(async () =>
    {
        // worker：只處理一般資料與 I/O；不要碰 Context、controls、Settings。
        string text = await File.ReadAllTextAsync(Path.Combine(dataDir, "message.txt"));
        await dispatcher.InvokeAsync(() => Context.Log(NotificationKind.Information, text));
    });
    // 這裡應仍在 UI STA（SDK synchronization context 會恢復 continuation）。
    await Context.ShowMessageAsync("Plugin", "Completed");
}
```

Dispatcher.InvokeAsync(Action) 保證 callback 在 UI 執行，但不會讓呼叫後任意 worker code 變成 UI。Worker 要使用已擷取的 `dispatcher.HasThreadAccess`；不要從 worker 取得 Context.Dispatcher service。SDK services 預設在 UI STA；thread 錯誤會回傳 RPC_E_WRONG_THREAD 0x8001010E。不要刪除 thread check、阻塞 UI、同步 Wait/Result 或取得 internal pointer 來規避。

WinUI Click、Command 等 event 不一定經過 SDK ABI adapter。Async event handler 請用 Context.RunOnUiAsync 包裝，並在其中處理 exception。頁面關閉時解除 handler、撤銷 observer、取消自己的工作。SDK 無法強制取消任意第三方 Task；請讓工作能回應 shutdown，並在完成時確認頁面是否已關閉。

## 3. 三種支援的 UI mode 與一項實驗

| ui.mode | 可使用的 UI | 注意事項 |
|---|---|---|
| none | 不註冊 navigation/view | 可註冊 command/settings |
| programmatic | 建立 Button/StackPanel 等內建控制項 | 不需要 xaml capability |
| loose | 程式建立控制項、LoadXaml/ParseXaml | 需要 xaml capability；loose XAML 不支援 x:Class/compiled event |
| compiled | WinUI runtime component + 內嵌 XBF 的 component PRI | C++ 已在 PrototypeHost 測試；已接入 production host 但待驗證；C# compiled 尚未實作 |

### Loose XAML (.xaml)

標準副檔名不代表會編譯：C# project 關閉 EnableDefaultPageItems，並將檔案設為 None；C++ project 使用 None 而非 Page。SDK 2.0 的 `LoadXaml` 只接受 `.xaml`，不接受舊 `.hxaml`。

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Button x:Name="RunButton" Content="Run"/>
</StackPanel>
```

將檔案放在 `staging/views/Main.xaml`，呼叫 `Context.LoadXaml("views/Main.xaml")`。XamlReader.Load 回傳原生控制項，經 WinRT ABI 投影為 UIElement。C# Native AOT 可能裁切動態目標型別的投影；請在執行 cast 的方法上標註目標型別：

```csharp
[WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
[WinRT.DynamicWindowsRuntimeCast(typeof(Button))]
private PluginView CreateView()
{
    FrameworkElement root = (FrameworkElement)Context.LoadXaml("views/Main.xaml");
    Button button = (Button)root.FindName("RunButton");
    void Click(object sender, RoutedEventArgs e) => Context.Notify(NotificationKind.Success, "Run");
    button.Click += Click;
    return new(root, () => button.Click -= Click);
}
```

DynamicWindowsRuntimeCast 是 CsWinRT 用來保留 trimming 後 runtime-class cast metadata 的 attribute，不是一般 C# cast 的替代品。不要 suppress CsWinRT1034。x:Name/FindName 使用同一 namescope。Loose XAML 不可依賴 XAML compiler 產生的 `Click="Handler"` 或 x:Bind。

### C# AOT Binding / MVVM

Binding 透過 ICustomPropertyProvider 讀取 C# property；與 x:Bind 不同，它不是編譯後程式碼。自訂 C# AOT ViewModel 必須是 partial，並標註 `[WinRT.GeneratedBindableCustomProperty]`。Property notification 請實作 INotifyPropertyChanged。ICommand 實作也建議為 partial，讓 CsWinRT 產生 ABI wrapper。不要依賴 reflection 搜尋 property。完整範例位於 `samples/CSharpAot/SampleViewModel.cs` 與 `BindingPage.xaml`（Counter OneWay、Message TwoWay 與 UpdateSourceTrigger=PropertyChanged、Increment/Save command、cleanup）。TwoWay 編輯只修改 draft，Save 才明確持久化。

```csharp
[WinRT.GeneratedBindableCustomProperty]
public sealed partial class Model : System.ComponentModel.INotifyPropertyChanged
{
    public event System.ComponentModel.PropertyChangedEventHandler? PropertyChanged;
    private string message = "";
    public string Message
    {
        get => message;
        set
        {
            if (message == value) return;
            message = value;
            PropertyChanged?.Invoke(this, new(nameof(Message)));
        }
    }
}
```

設定 `root.DataContext = model` 時，原生 WinUI 透過外掛端 CCW（COM Callable Wrapper）存取 Model；主機不必知道 Model 的 CLR 型別。此實作需要在獨立 AOT runtime 之間實際驗證，目前不能承諾所有 Binding、converter、template 都支援。Event-based UI 是另一個 baseline，不能作為 Binding 已成功的證據。

### Compiled-XAML 實驗

C++ runtime-component Page 使用一般 IDL、x:Class、x:Bind、compiler 產生的 Connect/GetBindingConnector 與 InitializeComponent。XBF 內嵌在 component PRI，不單獨發行。兩個 host 共用 PluginPriResources：ResourceManagerRequested 接上一般 MRT manager；ResourceNotFound 將找不到的 component resource 導向其 PRI 並回傳 EmbeddedData。PrototypeHost 使用 generated AddOtherProvider；production host 保留自動 provider generation，並明確實作 IXamlMetadataProvider 以加入 plugin provider search。C++ PRI page、Click、Exercise ABI 有使用者成功回報；production build、兩種 release 設定與完整 resource 行為仍待驗證。C# compiled template 使用相同 PRI routing 與 WinRT activation interface；詳見[XAML Guide](PluginSDK2-Xaml.md)。

## 4. C++/WinRT ABI 參考

MIDL 的 14 個介面與 IID 定義在 HutaoPlugin.idl。公開參數使用 WinRT String/Guid/Boolean/Int32/UInt32/IInspectable、UIElement 或 WinRT async 型別。不要跨 ABI 傳遞 std::string、C++ pointer、.NET Task、GCHandle 或 managed object 位址。

| Interface | Methods/properties | 用途 |
|---|---|---|
| IHutaoPlugin | OnLoad/OnInstall/OnEnable/OnDisable/OnUninstall | Entry instance lifecycle |
| IPluginContext | PluginId/Name/Version、PackageDirectory/DataDirectory、AbiMajor/ApiMinor、Settings/Notifications/Dispatcher/Dialogs/Contributions/Ui、Log、GetService(Guid) | 主機提供的受限 context |
| IPluginSettings | RegisterInt32/Boolean/String、GetInt32/Boolean/String、SetInt32/Boolean/StringAsync、ResetAsync、Subscribe | Settings；Set/Reset 回傳 IAsyncAction |
| IPluginNotifications | Show(kind,message) | Notifications |
| IPluginDialogs | ShowMessageAsync(title,message,primary,secondary) | `IAsyncOperation<DialogResult>` |
| IPluginDispatcher | HasThreadAccess、InvokeAsync(IPluginAction) | Worker → UI 唯一 ABI entry |
| IPluginAction | Invoke() | 排程的同步 callback |
| IPluginContributions | RegisterCommand、RegisterNavigationItem、RegisterView | 回傳 IPluginRegistration |
| IPluginRegistration | Revoke() | UI STA 上 idempotent 撤銷 |
| IPluginViewFactory | CreateView(viewId) | 回傳 IPluginView |
| IPluginView | Element、OnClosing | 真正的 UIElement 與關閉 cleanup |
| IPluginCommand | ExecuteAsync(commandId) | 回傳 IAsyncAction |
| IPluginSettingObserver | OnChanged(name) | 已持久化 setting observer |
| IPluginUi | LoadXaml(relativePath)、ParseXaml(markup) | Loose XAML |

GetService 只識別上述允許的 service IID；未知 Guid 回傳 null。取得 service 不代表可略過 capability 與 phase 驗證。不要查詢應用程式的 IServiceProvider、Window、ViewModel、IMessenger、database 或 game-injection interface。WinRT QI（QueryInterface）不是安全邊界；主機會在呼叫時重新驗證權限。

```cpp
auto settings = context.Settings();
settings.RegisterInt32(L"Counter", 0, L"Clicks");
// active:
co_await settings.SetInt32Async(L"Counter", settings.GetInt32(L"Counter") + 1);
auto dispatcher = context.Dispatcher();
winrt::apartment_context ui;
co_await winrt::resume_background();
// action 實作 IPluginAction，且是 agile WinRT object
co_await dispatcher.InvokeAsync(action);
co_await ui;
auto result = co_await context.Dialogs().ShowMessageAsync(L"Plugin", L"Done", L"OK", L"Cancel");
```

完整 coroutine、IPluginAction、registration token、get_strong 範例見 `samples/CppCore/TestPlugin.cpp`。Coroutine suspend 前請保留物件生命週期。Worker 不使用 Context。Callback 與 Dispatcher 必須實作 IAgileObject（可跨 COM apartment 使用的物件），或採用已驗證的 marshaling 方式。不要在 UI 上同步等待 co_await。

## 5. 錯誤與限制

- 固定的 14 個核心 IID 以 IDL 為準。新增業務介面以 C# Authoring 原始碼為準，明確固定 IID，不可重新排序既有介面。
- HRESULT error：entry 參數錯誤、ABI mismatch、權限、thread、resource 錯誤由 generated projection 轉換為語言 exception。C++ 使用 hresult_error / check_hresult，C# 使用 exception 與 Task。Plugin boundary 與 event handler 應保留原始訊息。
- Contribution 上限：每個 plugin 16 個 view、16 個 navigation item、64 個 command。Local ID 最多 64 個 ASCII 字元，以英文字母/數字開頭，可包含 ._-，不分大小寫。標題 1–128 字元；navigation glyph 為單一 Unicode scalar 或空字串。
- Module residency：同一處理程序中，相同 ID 只能對應一組 version/path/hash。Disable 會撤銷 contribution，但不卸載 DLL。失敗 module 會 quarantine 到下次 process 啟動。不可聲稱原生程式碼具備 sandbox。
- Source of truth：HutaoPlugin.idl、HutaoPlugin.hpp、SDK C# facade。本文不新增尚未實作的主機服務。
