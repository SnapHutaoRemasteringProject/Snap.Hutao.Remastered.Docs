# 外掛 XAML 開發指南：loose XAML、Binding、XBF 與 PRI

## 1. 選擇頁面建置方式

| 目標 | 模式 | 套件內容 |
|---|---|---|
| 以程式碼建立控制項、排查資源問題 | `programmatic` | 原生 DLL |
| 在 C# 或 C++ 使用 `x:Class`、`x:Bind`、XAML events | `compiled` | 原生 DLL + 內嵌 XBF 的同名 PRI |
| 維護已採用 runtime parsing 的 v2 頁面 | `loose` | 原生 DLL + 套件內文字 `.xaml` |

### C# compiled page

從 SDK C# 專案範本開始。先開啟預設頁面，確認按鈕通知能正常運作，再新增自己的頁面。一般應用程式與外掛使用相同的 WinUI XAML compiler。外掛由 Hutao 既有 WinUI application instance 開啟，因此專案輸出 DLL，視窗和執行緒由主機管理。

#### 1. 將 Page 加入編譯

假設專案 `RootNamespace` 為 `Example.MyPlugin`。在 `PluginPage.xaml` 宣告頁面型別與按鈕：

```xml
<Page x:Class="Example.MyPlugin.PluginPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel Spacing="8">
        <TextBlock Text="{x:Bind Title}" />
        <Button x:Name="ClickButton" Content="傳送通知" />
    </StackPanel>
</Page>
```

專案檔中的 `<Page Include="PluginPage.xaml" />` 會交由 XAML compiler 處理。Compiler 依 `x:Class` 產生同名 partial class，提供 InitializeComponent、x:Bind 存取程式碼及 ClickButton 欄位。在相同 namespace 加入自己的 partial class：

```csharp
using Microsoft.UI.Xaml.Controls;

namespace Example.MyPlugin;

public sealed partial class PluginPage : Page
{
    public PluginPage() => InitializeComponent();

    public string Title => "My Plugin";

    internal Button ActionButton => ClickButton;
}
```

此處 `x:Bind Title` 預設只讀取一次頁面自己的 property。若值在 runtime 會變動，依需求設定 `Mode=OneWay` 並為 source 提供 property-change notification。傳統 `{Binding ...}` 會從 `DataContext` 依名稱尋找 property。Native AOT 的自訂 binding source 需要 `[WinRT.GeneratedBindableCustomProperty]` 和 `partial`，讓 CsWinRT 在編譯時產生 XAML 所需的 property lookup。同一頁面可同時使用兩種方式；`samples/CSharpAot/BindingPage.xaml` 展示後者。

#### 2. 註冊頁面並連結生命週期

範本在 OnEnable 註冊 view factory，再讓 navigation item 指向它。每次開啟頁面都會呼叫 factory，建立獨立的 control tree。`Plugin.cs` 的核心程式碼：

```csharp
private PluginView CreateView()
{
    PluginPage page = new();

    void Click(object sender, RoutedEventArgs args)
    {
        Context.Notify(NotificationKind.Success, "Hello from plugin");
    }

    page.ActionButton.Click += Click;
    return new(page, () => page.ActionButton.Click -= Click);
}
```

InitializeComponent 會在建構時載入頁面資源。主機關閉頁面後會呼叫 PluginView cleanup callback。新增第二頁時，再加一個 `Page` item 並註冊不同的 view key。同一外掛的頁面共用這份 PRI 和 metadata provider。

#### 3. 檢查 metadata 名稱與兩階段編譯

範本設定 `XamlProjectName=Plugin`，因此 WinUI 產生的 provider 完整型別名稱是 `Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider`。此 provider 實作 IXamlMetadataProvider，將 XAML 型別名稱、property 與 activation 行為提供給主機。將完整名稱填入 `manifest.template.json` 的 `ui.metadataProvider`，並維持 `ui.mode=compiled`。變更 namespace 時，也要同步修改頁面的 x:Class、C# 檔案與 manifest。Visual Studio 範本會替換這些位置。

外掛有兩個原生 export。主機先透過 HutaoPluginCreate 取得外掛 instance；compiled UI 接著使用 DllGetActivationFactory 取得上述 metadata provider。範本的 `XamlExports.cs` 透過 SDK 的 `PluginXamlExport.GetActivationFactory<T>` 轉送至 WinUI 產生的型別。專案會先從預設 compile items 排除此檔，再由 SDK 的 `CompiledPluginXaml.targets` 在 MarkupCompilePass2 後加入。第一階段產生 XAML compiler 讀取用的 managed metadata，第二階段補齊最終 generated code。Export 在第二階段後編譯，參照最終 provider。

#### 4. Publish、檢查資源、開啟頁面

在 Developer PowerShell 使用範本的 `NativeAot` 設定：

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
dumpbin /exports .\publish\MyPlugin.dll
makepri dump /if .\publish\MyPlugin.pri /of .\plugin-pri.xml /dt detailed /o
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

`DisableEmbeddedXbf=false` 會將產生的 XBF 作為二進位資料放入 PRI（Package Resource Index）。在 `plugin-pri.xml` 找出 `Files/MyPlugin/PluginPage.xbf` 對應的 `EmbeddedData`。XBF 是編譯後頁面資料。套件保留 `bin/x64/MyPlugin.dll` 與 `bin/x64/MyPlugin.pri`；主機載入 DLL，並把該元件的資源查詢導向 PRI。

使用 PrototypeHost 開啟 `artifacts/MyPlugin.hutao`，依序檢查頁面載入、標題與按鈕點擊。最後在一般版與 Native AOT 正式主機重複安裝、啟用和開啟頁面。若載入失敗，先檢查套件內 DLL/PRI 是否同名，再比對 manifest 的完整 provider 名稱與產生的 `XamlTypeInfo.g.cs`，最後確認 PRI 中 XBF 確實為內嵌資料。

## 2. 維護使用 loose XAML 的 v2 外掛

Loose 與 compiled XAML 現在都使用標準 `.xaml` 副檔名。檔案是否編譯取決於專案 item type（Build Action），不是副檔名。C# 範本已關閉預設 Page items；新增 loose XAML 時，Build Action 應設為 None。C++ Core 專案將 CoreView.xaml 標記為 None；只有 CppCompiled 專案的 PluginPage.xaml 是 Page。Loose XAML 不產生 XBF、code-behind connection 或自己的 PRI；compiled XAML 則交給 XAML compiler。SDK 2.0 不相容舊 `.hxaml`。遷移時將它改名為 `.xaml`，並同步修改專案 item、package path 和 LoadXaml 參數。

```xml
<!-- C#：不要將文字資源當成 Page 編譯 -->
<PropertyGroup>
  <EnableDefaultPageItems>false</EnableDefaultPageItems>
</PropertyGroup>
<ItemGroup>
  <Page Remove="resources\views\Main.xaml" />
  <None Update="resources\views\Main.xaml" />
</ItemGroup>
```

```xml
<!-- C++：兩個獨立專案分別宣告 -->
<None Include="CoreView.xaml" />
<!-- 只有 CppCompiled 專案才有： -->
<Page Include="PluginPage.xaml" />
```

封裝前都要將資源複製至 staging：loose 複製 `.xaml` source；compiled 複製含 XBF 的 component PRI（不複製單獨 `.xbf`）。不要讓同一檔案同時作為 None 和 Page。

以下範例適用於已使用 `ui.mode=loose` 並宣告 `xaml` capability 的 v2 專案。建立 `resources/views/Main.xaml`：

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Spacing="8">
    <TextBlock x:Name="CountText" Text="0" />
    <Button x:Name="IncrementButton" Content="Increment" />
</StackPanel>
```

保留範本的 Exports，並以下列實作替換 MyPlugin class。必要 using：

```csharp
using Microsoft.UI.Xaml;
using Microsoft.UI.Xaml.Controls;
using Snap.Hutao.Plugin.Contracts;
using Snap.Hutao.Plugin.SDK;
```

```csharp
public sealed class MyPlugin : HutaoPlugin
{
    private PluginSetting<int> counter = null!;

    public override void OnLoad(PluginContext context)
    {
        counter = context.Settings.Register("Counter", 0, "Click count");
    }

    public override void OnEnable()
    {
        Context.RegisterView("main", CreateView);
        Context.RegisterNavigationItem("main-nav", "My Counter", "\uE74C", "main");
    }

    [WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
    [WinRT.DynamicWindowsRuntimeCast(typeof(TextBlock))]
    [WinRT.DynamicWindowsRuntimeCast(typeof(Button))]
    private PluginView CreateView()
    {
        FrameworkElement root = (FrameworkElement)Context.LoadXaml("resources/views/Main.xaml");
        TextBlock count = (TextBlock)root.FindName("CountText");
        Button button = (Button)root.FindName("IncrementButton");
        bool closed = false;
        bool busy = false;

        void Refresh() => count.Text = counter.Value.ToString();
        Refresh();
        IDisposable subscription = counter.Subscribe(Refresh);

        async void Increment(object sender, RoutedEventArgs args)
        {
            try
            {
                await Context.RunOnUiAsync(async () =>
                {
                    if (closed || busy) return;
                    busy = true;
                    try { await counter.SetValueAsync(counter.Value + 1); }
                    finally { busy = false; }
                });
            }
            catch (Exception error) { System.Diagnostics.Debug.WriteLine(error); }
        }

        button.Click += Increment;
        return new(root, () =>
        {
            closed = true;
            button.Click -= Increment;
            subscription.Dispose();
        });
    }
}
```

Manifest 修改如下：

```json
"ui": { "mode": "loose" },
"capabilities": ["navigation", "settings", "xaml"]
```

建議直接將 Main.xaml 放在範本專案的 `resources/views/Main.xaml`。Pack-Plugin.ps1 會把整個 resources 目錄複製至 staging，保留該路徑；不需要編輯 script。手動 staging 的等效命令如下（pack 後不要再新增檔案）：

```powershell
New-Item -ItemType Directory -Force (Join-Path $stage 'resources\views') | Out-Null
Copy-Item -LiteralPath (Join-Path $root 'resources\views\Main.xaml') -Destination (Join-Path $stage 'resources\views\Main.xaml')
```

最終 package 檔案：`manifest.json`、`bin/x64/MyPlugin.dll`、`resources/views/Main.xaml`。檔名必須與 LoadXaml 參數一致。每次開啟 view 都建立新的 control tree；關閉時撤銷 event 與 setting subscription。

主機的 LoadXaml 實作：檢查 xaml capability、active 狀態與 loose mode → 依 manifest 相對路徑解析至 PackageDirectory → 讀取文字 → XamlReader.Load → 回傳 UIElement。它不會呼叫外掛 assembly 的 GetManifestResourceStream，也不會執行 XAML compiler 產生的程式碼。不要使用 x:Class、x:Bind 或 `Click="Increment"`；請在 C# 或 C++ 明確連接 event。DynamicWindowsRuntimeCast 讓 AOT 保留 WinRT runtime class cast 支援，不會產生 binding properties。

## 3. 使用真正的 Binding

若要將控制項與業務狀態分離，請使用外掛自有 ViewModel。完整參考：

- [SampleViewModel.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs)
- [BindingPage.xaml](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)
- [TestPlugin.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/TestPlugin.cs) 的 CreateBindingView()

XAML：

```xml
<TextBlock Text="{Binding Counter, Mode=OneWay}" />
<TextBox Text="{Binding Message, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
<Button Content="Save message" Command="{Binding SaveCommand}" />
```

在 model 使用 `[WinRT.GeneratedBindableCustomProperty]` + partial，產生 WinRT 可存取的 property；以 INotifyPropertyChanged 通知變更、ICommand 處理按鈕動作。將 `root.DataContext=model`，OnClosing 時清空 DataContext 並 Dispose。不同於一般 v1 JIT Binding，Native AOT 不應依賴 runtime reflection 尋找任意 CLR properties。設定 observer 在持久化完成後觸發 PropertyChanged；TwoWay draft 由 SaveCommand 寫入設定。此範例仍需在實際 AOT host × AOT plugin 驗收。

## 4. 為什麼 XAML 內的相對路徑可能失敗？

請區分以下三種路徑：

| 路徑 | 解析者 |
|---|---|
| Context.LoadXaml("resources/views/Main.xaml") | SDK host，依該 plugin workspace 的 manifest path |
| ms-appx:///Assets/Logo.png | WinUI package/application resource resolver，預設是 host resource |
| ms-resource:///Resources/Title 或 x:Uid | MRT Core resource manager，依賴 resource mapping/PRI |

用 LoadLibrary 將 plugin DLL map 進 host process，不代表 WinUI application resource root 會切換到 DLL 旁邊的目錄。`XamlReader.Load(string)` 也不會根據 `.xaml` 檔案的磁碟位置，自動替相對 Source URI 建立 plugin-private root。不要把 host 安裝目錄當成 plugin workspace。

一般圖片請明確讀取隨 package 發行的 plugin 檔案。例如在 C# UI thread 建立 bitmap：

```csharp
using Windows.Storage;
using Microsoft.UI.Xaml.Media.Imaging;

string path = Path.Combine(Context.PackageDirectory, "assets", "logo.png");
StorageFile file = await StorageFile.GetFileFromPathAsync(path);
using var stream = await file.OpenAsync(FileAccessMode.Read);
BitmapImage bitmap = new();
await bitmap.SetSourceAsync(stream);
// 指派給您的 Image.Source
image.Source = bitmap;
```

檔案必須位於 staging/assets/logo.png，封裝後不得修改。此範例是外掛直接讀取自己的 packaged resource，不是新增 SDK ABI。動態字串路徑應限制在 plugin resource root，避免 path traversal；使用者資料寫入 DataDirectory。不要據此推論 XAML ResourceDictionary.Source、x:Uid、巢狀自訂控制項已支援自動解析。

## 5. 目前 C++ compiled XAML 實驗做了什麼？

參考實際原始碼 [TestPlugin.Native](../src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)。此專案是 WinUI Runtime Component，不是獨立 Application。包含 PluginPage.idl、PluginPage.xaml、PluginPage.xaml.h/.cpp。IDL 定義 runtime class，XAML 的 x:Class 連接 generated code：

```xml
<Page x:Class="TestPlugin.Native.PluginPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel>
        <TextBlock Text="{x:Bind TitleText, Mode=OneTime}" />
        <Button x:Name="ClickButton" Content="Click" Click="OnClick" />
        <TextBlock x:Name="StatusText" />
    </StackPanel>
</Page>
```

XAML compiler 產生 `.g.h`/`.g.cpp`、Connect/GetBindingConnector 等 connection code，以及 PluginPage.xbf。預設 InitializeComponent 使用類似 `ms-appx:///TestPlugin.Native/PluginPage.xaml` 的 logical URI。主機 resource lookup 曾失敗並回報 0x80004005 Cannot locate resource，最後出現 XamlParseException。只把 UserControl 改成 Page 無法解決。

舊 Debug 實驗以 absolute URI 載入 standalone XBF，證明外部 Page/Metadata Provider 基本路徑可行。新版取消此部署方式。Component 專案設定以下屬性，仍使用標準 WinUI 編譯流程：

```xml
<EnablePriGenTooling>true</EnablePriGenTooling>
<AppxGeneratePriEnabled>true</AppxGeneratePriEnabled>
<DisableEmbeddedXbf>false</DisableEmbeddedXbf>
```

外掛開發者不需組出指向 workspace 的 absolute URI。C++ 範例保留延遲初始化，只為先設定 plugin context，再呼叫 compiler 產生的原生方法：

```cpp
void PluginPage::InitializeComponent()
{
    // 等 plugin context 可用後，再延遲第一次 make_self 呼叫。
}

void PluginPage::InitializePluginView(IPluginContext const& context)
{
    if (_contentLoaded) throw winrt::hresult_illegal_method_call();
    m_context = context;
    PluginPageT<PluginPage>::InitializeComponent();
}
```

Generated method 仍使用原有 `ms-appx:///TestPlugin.Native/PluginPage.xaml` URI，以及 Connect、GetBindingConnector、x:Bind code。不要手動撰寫 LoadComponent URI；舊 PluginXaml.hpp 已移除。

### 主機如何辨識 PRI？

Native DLL、Metadata Provider 和 PRI 負責不同工作。PrototypeHost 在 App constructor、InitializeComponent 前訂閱 Application.ResourceManagerRequested，將一般 MRT Core ResourceManager 提供給 WinUI：

```csharp
ResourceManagerRequested += (_, args) =>
{
    pluginResources ??= new PluginPriResources();
    args.CustomResourceManager = pluginResources.Manager;
};
```

PluginPriResources 訂閱真正 ResourceManager 的 ResourceNotFound。一般 host resource 仍由既有 PRI 處理。只有 host lookup 失敗，而且名稱屬於已註冊 plugin component 時，才查詢該 component 的 PRI。註冊發生於已核准 package 載入後、OnLoad 前（與 Metadata Provider 註冊同時）。核心邏輯：

```csharp
ResourceContext context = component.Manager.CreateResourceContext();
// 實作會將 host context 的 qualifier value 複製過來。
ResourceCandidate? candidate = component.Manager.MainResourceMap.TryGetValue(key, context);
if (candidate?.Kind == ResourceCandidateKind.EmbeddedData)
    args.SetResolvedCandidate(candidate);
```

完整原始碼：[PluginPriResources.cs](../src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin/PluginPriResources.cs)。MRT Context 屬於建立它的 Manager，不能直接將 host context 傳給另一個 PRI；需複製 language、scale、theme 等 qualifier。Component routing 使用 DLL 檔名（不含 `.dll`）作為唯一 resource prefix。例如 TestPlugin.Native.dll 對應 `Files/TestPlugin.Native/...`；component PRI 可使用此 prefix 或相對於 component root 的 path。Compiler 產生的 URI prefix 必須與 DLL 名稱一致，且不可與 host 或其他 component 重複。Host lookup 優先，不會覆蓋既有 resource。不處理 FilePath candidate、不寫暫存 XBF、不修改 host PRI。Resource mapping 與 resident DLL 一樣保留到 process 結束。

Metadata Provider 仍然必要：manifest 設定 `ui.mode=compiled`、`metadataProvider=TestPlugin.Native.XamlMetaDataProvider`；兩個 host 透過 DllGetActivationFactory 取得 provider。PrototypeHost 仍使用已驗證的 App.AddOtherProvider。正式應用程式不能停用既有 control library 的自動註冊，因此 App.PluginXaml.cs 明確實作 IXamlMetadataProvider，先查 compiler 產生的完整 host provider，再查 plugin provider。PreConstruct 會在 source-generated constructor 呼叫 InitializeComponent 前訂閱 ResourceManagerRequested。兩者共用 PluginPriResources，不修改 host PRI。C# compiled project 也透過相同 export 與 host PRI routing 載入。正式主程式一般版/AOT build 及新的 C# path 尚待 Windows 驗證。

## 6. PRI 與 XBF：部署及驗證

XBF 是 runtime 使用的實際二進位頁面資料。PRI 可儲存資料（EmbeddedData）或檔案路徑（FilePath）。`DisableEmbeddedXbf=false` 允許將 XBF 資料嵌入 PRI，**不表示建置目錄不再產生 `.xbf`**。獨立 `.xbf` 可能是 toolchain intermediate file，但不是 SDK 2.0 compiled package 的部署檔案。

範例 package 結構：

```text
TestPlugin.Native.hutao
  manifest.json
  bin/x64/
    TestPlugin.Native.dll
    TestPlugin.Native.pri
```

PRI 必須與 entry DLL 同目錄、同名且副檔名改為 `.pri`，並列入 files hash manifest。Pack-Samples.ps1 從 component Build output 讀取 PRI，統一命名為 TestPlugin.Native.pri；若不存在就失敗，不會從 obj 搜尋 XBF。Package validation 會拒絕缺少對應 PRI 或包含獨立 `.xbf` 的 compiled package。PRI 存在不代表資料已嵌入，仍須透過 MRT EmbeddedData candidate 與實際 Page 初始化驗證。

僅供疑難排解的檢查方式（日常開發非必要），在 Developer PowerShell 執行：

```powershell
$pri = Get-ChildItem .\artifacts\native\Debug\compiled -Filter *.pri -File
foreach ($file in $pri) {
    makepri dump /if $file.FullName /of ($file.FullName + '.xml') /o
    if ($LASTEXITCODE -ne 0) { throw "makepri dump failed: $($file.FullName)" }
}
```

在 XML dump 找出 PluginPage.xbf 的 resource 名稱與 candidate type，確認是內嵌資料而非 Path。執行 PrototypeHost 時，確認 `[PluginPRI] Last embedded resource` 顯示 plugin resource 名稱（不可為 none），且 Generated InitializeComponent returned、x:Bind text、Click 都成功。請用不含獨立 XBF 的新 package 測試，不能沿用舊 absolute URI 的 Pass。

Upstream 參考：[ResourceManagerRequested](https://learn.microsoft.com/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.application.resourcemanagerrequested)、[MRT ResourceMap.cpp](https://github.com/microsoft/WindowsAppSDK/blob/main/dev/MRTCore/mrt/Microsoft.Windows.ApplicationModel.Resources/src/ResourceMap.cpp)、[WinUI ModernResourceProvider.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/ModernResourceProvider.cpp)、[MRTResource.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/MRTResource.cpp)。TryGetValue 失敗也會觸發 ResourceNotFound，因此 WinUI 能使用 EmbeddedData。另請參閱[XBF 重複部署回報 WinUI #10308](https://github.com/microsoft/microsoft-ui-xaml/issues/10308)。

2026-11-27 使用者已在 PrototypeHost 驗證 PRI-only 頁面初始化、embedded resource 命中、Click 與 async command。x:Uid 使用的 TryGetSubtree path 不會觸發上述 callback，因此本實作不保證自動處理 localized property package。一般 file candidate、跨元件資源、巢狀 dictionary、多執行緒、多外掛、JIT/AOT host 仍須分開驗證。正式應用程式已接入相同 PRI routing；JIT/AOT compile、啟動與執行仍待驗收。

## 7. 測試順序

先通過 programmatic → loose + event → loose + Binding，再獨立執行 compiled 實驗。確認實際 package files、頁面建立、Click、x:Bind、關閉與重開；再測 theme、巢狀控制項、兩種 publish host、多個 plugin。除了上述使用者實測通過項目，其餘 resource/Binding 組合請依[Testing](PluginSDK2-Testing.md)驗收。
