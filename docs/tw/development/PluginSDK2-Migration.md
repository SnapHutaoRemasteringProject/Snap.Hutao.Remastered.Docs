# 從 Plugin SDK 1.0 遷移至 2.0

若您有舊版 `.hutao` 外掛，**不要只修改 manifest version，也不要將舊 managed DLL 放進新 package。** 請先用新版範本建立專案，再移轉業務程式碼與資源。新版 SDK 保留外掛 lifecycle、settings、notifications、navigation、view、command、game DLL declaration 等能力；改變的是主機與外掛之間的呼叫界線。

舊版基準：[2.0.2 TestPlugin](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/2.0.2/src/Snap.Hutao.Plugin.SDK/TestPlugin)。以下 v1 程式碼來自該範例或明確標示的精簡示意；不假設舊程式使用 compiled XAML。

## 1. 哪些功能需要重寫？

| v1 行為 | v2 遷移方式 | 目前狀態 |
|---|---|---|
| 一般 C# DLL + AssemblyLoadContext | C# Native AOT shared DLL 或 C++/WinRT DLL | 原生 entry 已實作；舊 managed DLL 不相容 |
| PluginMain attribute / HutaoPlugin | HutaoPluginCreate export + SDK HutaoPlugin | 已實作 |
| 參照主程式 csproj / IServiceProvider | SDK NuGet + 固定 WinRT service | 公開 services 已實作；不公開任意內部 service |
| OnLoad/Install/Enable/Disable/Uninstall | 同名 lifecycle callback | 已實作；呼叫順序更嚴格 |
| Reflection 找 MainView 並插入 NavigationViewItem | RegisterView + RegisterNavigationItem | 已接入正式 navigation；Windows regression 待測 |
| PluginScopedPage + .hxaml + XamlReader.Load | PluginView + LoadXaml / ParseXaml | 對應行為已實作 |
| Binding、ViewModel、ICommand | 外掛自有 ViewModel + AOT 產生的 property metadata | 有完整測試範例；AOT regression 待驗證 |
| int/bool/string settings | Context.Settings.Register + `PluginSetting<T>` | 同 ID、同名、同型別時 storage 相容 |
| IMessenger / InfoBarMessage | Context.Notify | 已實作 |
| ITaskContext | CaptureDispatcher + InvokeAsync / RunOnUiAsync | 已實作；連續 await 待 regression |
| inject/ 目錄 | manifest 明確列出 gameLibraries 與 game-libraries capability | 已恢復既有 Island 啟動流程；實際遊戲相容性未驗證 |
| Harmony、private field、任意 host API | 使用公開 API；欠缺業務能力時另行設計 contract | 沒有通用替代；不相容 |
| 使用者 script（動態編譯 C#） | 將所需功能改寫成原生外掛 | 不會恢復舊 script runtime |
| ALC unload 或替換 DLL | 邏輯 disable；重新啟動處理程序後替換 | 不支援 hot-unload |
| GenerateHutaoPlugin | VS Build/Native AOT Publish + Pack-Plugin.ps1：staging→pack→verify | 已提供 script；本機驗證待完成 |
| Compiled .xaml / x:Bind | C++ 或 C# compiled XAML + 內嵌 XBF 的 PRI | C++ 已在 PrototypeHost 實測；C# 與正式主機待 Windows 驗收 |

「已實作」只表示有程式碼路徑，不代表所有 Windows/AOT 組合都已 Pass。

## 2. 遷移 project file

v1 範例包含以下 project item：

```xml
<GenerateHutaoPlugin>true</GenerateHutaoPlugin>
<PackageReference Include="Snap.Hutao.Plugin.SDK" Version="1.0.0" />
<EmbeddedResource Include="TestPluginPage.hxaml">
  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
</EmbeddedResource>
<ProjectReference Include="..\..\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj" />
```

移除 GenerateHutaoPlugin、舊 SDK reference、主程式 ProjectReference。複製新版 `templates/CSharpPlugin`，再修改專案名稱、外掛 ID 和 manifest。新版專案的重要設定如下（完整設定請見範本）：

```xml
<PropertyGroup>
  <TargetFramework>net11.0-windows10.0.26100.0</TargetFramework>
  <OutputType>Library</OutputType>
  <RuntimeIdentifier>win-x64</RuntimeIdentifier>
  <PublishAot>true</PublishAot>
  <NativeLib>Shared</NativeLib>
  <SelfContained>true</SelfContained>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
<ItemGroup>
  <PackageReference Include="Snap.Hutao.Plugin.SDK" Version="2.0.0-preview.1" />
  <PackageReference Include="Microsoft.Windows.CsWinRT" Version="2.3.1" />
  <PackageReference Include="Microsoft.WindowsAppSDK" Version="2.6.6-experimental" />
</ItemGroup>
```

**C# 外掛必須使用 Native AOT Publish。** 即使主機未啟用 AOT，且 C# 專案已設定 PublishAot=true，一般 `dotnet build` 產生的 IL DLL 仍不能安裝。PublishAot=false 的一般 Publish 同樣不支援。主機使用 Windows 原生 DLL loader 和 HutaoPluginCreate export，不再透過 AssemblyLoadContext 載入 CLR assembly。SDK 不會在 runtime 將 managed DLL 編譯成原生程式碼。

C++ 外掛不需要 Native AOT（編譯器與 linker 本來就產生原生程式碼）。請使用 CppPlugin 範本與相同的 Contracts.winmd。

## 3. 遷移 lifecycle 與 settings

v1 TestPlugin.OnLoad：

```csharp
pluginService = context.ServiceProvider.GetRequiredService<IPluginService>();
Counter = new PluginSetting<int>(pluginService, nameof(Counter), 0);
Counter.Register(Manifest.Id, "Counter setting for Test Plugin");
messenger.Send(InfoBarMessage.Success("Hello Test Plugin"));
```

v2（外掛 instance 欄位，不是 static host type）：

```csharp
private PluginSetting<int> counter = null!;
private PluginSetting<string> message = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Counter setting");
    message = context.Settings.Register("Message", "Default Message", "Message setting");
    context.Notify(NotificationKind.Success, "Hello Test Plugin");
}
```

更新值時請等待持久化完成：

```csharp
await counter.SetValueAsync(counter.Value + 1);
await message.SetValueAsync("New message");
await counter.ResetAsync();
```

在 OnLoad 註冊預設值；active 時讀寫 settings。若 OnInstall 需要遷移自己的檔案，請使用 Context.DataDirectory 並確保操作 idempotent。保留 manifest ID、setting 名稱與型別，舊 JSON setting 才有機會載入；不要在安裝時無條件重設所有值。

## 4. Navigation：不再搜尋主視窗，也不需要 Harmony

v1 範例在 OnEnable 呼叫 SetupPage，使用 reflection 找 MainView、遍歷 VisualTree，接著執行：

```csharp
navigationView!.MenuItems.Add(testPluginItem);
```

點擊時直接替換 Frame.Content；window 重建時則用 Harmony patch 再加入項目。

v2 在 OnEnable 註冊 view 與 navigation item（完整可編譯的 entry point 和 project file 請見[快速入門](PluginSDK2-GettingStarted.md)）：

```csharp
public override void OnEnable()
{
    Context.RegisterView("counter", CreateCounterView);
    Context.RegisterNavigationItem("counter-nav", "Counter", "\uE74C", "counter");
}

private PluginView CreateCounterView()
{
    Button button = new() { Content = "Show counter" };
    void Click(object sender, RoutedEventArgs args)
    {
        Context.Notify(NotificationKind.Information, $"Counter: {counter.Value}");
    }
    button.Click += Click;
    return new(button, () => button.Click -= Click);
}
```

Manifest capabilities 必須包含 navigation、notifications；`ui.mode` 使用 programmatic（若呼叫 LoadXaml，則改用 loose 並新增 xaml）。第一個 ID counter 是 view factory ID；counter-nav 是 menu item ID；最後一個參數 counter 參照 view。多個 navigation item 可指向不同 view；各 ID 在各自 plugin 內唯一。Glyph 是字型圖示字元，不是圖片路徑。

在正式 Snap Hutao 啟用成功後，PluginService.Navigation 讀取 active session contribution，ServiceRecipientNavigationViewBehavior.RefreshPluginNavigation 建立真正的 NavigationViewItem 並加入主程式 MenuItems；點擊後由 PluginHostPage 承載 CreateView 回傳的 UIElement。外掛不需要也不能取得 MainView instance。停用時會撤銷 contribution 並移除 menu item；window 重建時由 service 重新建立。目前只允許在 OnLoad / OnEnable 註冊，不允許任意時刻直接修改主機 menu。新的 navigation 行為仍須在實際主機測試。

C++ 對應實作（位於實作 IHutaoPlugin 與 IPluginViewFactory 的類別中）：

```cpp
void OnEnable()
{
    auto contributions = context.Contributions();
    viewRegistration = contributions.RegisterView(L"counter", get_strong().as<IPluginViewFactory>());
    navigationRegistration = contributions.RegisterNavigationItem(
        L"counter-nav", L"Counter", L"\uE74C", L"counter");
}
```

請參閱[完整 C++ 範本](../src/Snap.Hutao.Plugin.SDK/templates/CppPlugin/MyPlugin.cpp)，其中包含 CreateView、IPluginView、OnClosing、Revoke。C# facade 會自動保存 registration token；C++ 必須自行保存與撤銷。

## 5. UI、XAML 與 ViewModel

v1 `TestPluginPage.hxaml.cs` 的核心：

```csharp
public TestPluginPage(HutaoPlugin plugin) : base(plugin)
{
    LoadXamlManually("TestPluginPage.hxaml");
}
```

舊 PluginScopedPage.LoadXamlManually 會先用 Assembly.GetManifestResourceStream 讀取 EmbeddedResource，找不到時再嘗試 Assembly.Location 旁的檔案；接著呼叫 XamlReader.Load(string)，並把結果指定給 Page.Content。這不是 XAML compiler 產生的 InitializeComponent，也沒有使用外掛自己的 XBF/PRI。

v2 將 loose XAML 改用標準 `.xaml`，以 None 而非 Page item 加入，放在 staging/views/，然後呼叫：

```csharp
[WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
private PluginView CreateCounterView()
{
    FrameworkElement root = (FrameworkElement)Context.LoadXaml("views/Counter.xaml");
    CounterViewModel model = new(counter);
    root.DataContext = model;
    return new(root, () =>
    {
        root.DataContext = null;
        model.Dispose();
    });
}
```

CounterViewModel 是您自己的型別，不參照主程式 ViewModel base class。`TextBlock Text="{Binding Counter}"` 適用的最小 bindable 實作：

```csharp
[WinRT.GeneratedBindableCustomProperty]
public sealed partial class CounterViewModel : System.ComponentModel.INotifyPropertyChanged, IDisposable
{
    private readonly PluginSetting<int> counter;
    private readonly IDisposable subscription;
    public CounterViewModel(PluginSetting<int> counter)
    {
        this.counter = counter;
        subscription = counter.Subscribe(() => PropertyChanged?.Invoke(this, new(nameof(Counter))));
    }
    public int Counter => counter.Value;
    public event System.ComponentModel.PropertyChangedEventHandler? PropertyChanged;
    public void Dispose() => subscription.Dispose();
}
```

可複製 `samples/CSharpAot/SampleViewModel.cs` 和 BindingPage.xaml，學習 OneWay、TwoWay、ICommand、INotifyPropertyChanged、GeneratedBindableCustomProperty。完整程式碼與資源配置請見[XAML 指南](PluginSDK2-Xaml.md)。不要把舊 XAML 的主機內部控制項、markup extension 或 reflection-based binding 當成公開 API。

## 6. Command、通知與 threading

將 v1 IMessenger/InfoBarMessage 改為 Context.Notify，不必取得主機 IMessenger。註冊可從 plugin manager 與 PrototypeHost 執行的 command：

```csharp
public override void OnEnable()
{
    Context.RegisterCommand("increment", "Increment counter", async () =>
    {
        await counter.SetValueAsync(counter.Value + 1);
        Context.Notify(NotificationKind.Success, "Counter updated");
    });
}
```

在 manifest capabilities 加入 commands、settings、notifications。Async command 經 SDK adapter 執行。一般 UI Click callback 請明確呼叫 `Context.RunOnUiAsync(Func<Task>)`，不要直接使用主機 ITaskContext。啟動背景工作前先在 UI 擷取 dispatcher；worker 只處理一般資料，使用 dispatcher.InvokeAsync 回到 UI。詳見 API 與 Engineering Notes E14。

## 7. 既有遊戲 DLL 擴充

v1 的 [GameIslandInterop](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/2.0.2/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Game/Island/GameIslandInterop.cs) 會列舉 enabled plugin 的 inject/ 目錄 DLL。v2 恢復此主機擴充點，但不再因目錄裡有任意檔案就自動執行：package 必須明確宣告 gameLibraries 和 game-libraries capability。使用者可在 trust dialog 看見具體要求。Package 驗證、active session、完整性檢查都由主機處理；外掛不必自行呼叫 Windows process-control API。

遷移既有遊戲擴充元件時，依照[套件格式](PluginSDK2-Packages.md)的宣告方式，保留可合法散佈的第三方元件，並重新製作 v2 package。仍需有效的 v2 原生 plugin entry；舊版純 managed plugin 不能直接沿用。此功能僅涵蓋既有 Island 新遊戲啟動流程；一般啟動、已執行中的遊戲、Resume 不包含在內。PrototypeHost 不會啟動遊戲，也不執行這類 contribution。第三方元件合法性、遊戲規則、anti-cheat 相容性、帳號安全與設定檔位置都須另行確認。ReShade 尚未驗證。

## 8. 建立新套件、安裝與驗證

依[快速入門](PluginSDK2-GettingStarted.md)產生或取得 SDK distribution。在 VS Build/Publish 後執行範本的 Pack-Plugin.ps1，檢查 `.hutao` 輸出。正式應用程式中移除舊外掛（保留 `Plugins/<id>` 資料），以相同 ID 安裝新 package 並確認來源與 hash。依序測試：enable、navigation item 顯示、view 開啟、command、setting 讀寫、disable、重新 enable、restart、uninstall。若有遊戲擴充，只能在允許且受控的測試環境驗證相容性；package 驗證通過不代表遊戲一定正常執行。

不要修改應用程式安裝檔案、恢復 Harmony/ALC、使用未公開的內部物件或繞過遊戲安全機制。缺少必要業務介面時，請提交最小重現和期望的公開 service，不要依賴內部實作。
