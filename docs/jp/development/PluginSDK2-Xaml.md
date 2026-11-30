# Plugin XAML 開発ガイド: loose XAML、Binding、XBF、PRI

## 1. Page の build mode を選ぶ

| 目的 | mode | package に含めるもの |
|---|---|---|
| code で control を作成、resource 問題を調査 | `programmatic` | Native DLL |
| C# / C++ の `x:Class`、`x:Bind`、XAML event を使用 | `compiled` | DLL native + XBF 埋め込みの同名 PRI |
| runtime parsing を使用する既存 v2 page の保守 | `loose` | DLL native + package 内の `.xaml` text |

### C# compiled page

SDK C# project template から開始します。最初に default page を開き、click notification を確認してから独自 page を追加します。通常の application と plugin は同じ WinUI XAML compiler を使います。plugin は Hutao が既に起動している WinUI application instance 内で実行されるため、project output は DLL となり、window と thread は host が管理します。

#### 1. Page を compile に追加

project の `RootNamespace` が `Example.MyPlugin` の例です。`PluginPage.xaml` で page type と button を宣言します。

```xml
<Page x:Class="Example.MyPlugin.PluginPage"
      xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <StackPanel Spacing="8">
        <TextBlock Text="{x:Bind Title}" />
        <Button x:Name="ClickButton" Content="通知を送信" />
    </StackPanel>
</Page>
```

project file の `<Page Include="PluginPage.xaml" />` が compiler に page を渡します。compiler は `x:Class` から同名 partial class を生成し、InitializeComponent、x:Bind access code、ClickButton field を用意します。同じ namespace に partial class を追加します。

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

ここで `x:Bind Title` は default で page 自身の property を一度だけ読みます。runtime 中に値が変わる場合は必要に応じて `Mode=OneWay` とし、source に property change notification を用意してください。通常の `{Binding ...}` は `DataContext` から名前で property を検索します。Native AOT の custom binding source は `[WinRT.GeneratedBindableCustomProperty]` と `partial` が必要です。CsWinRT が compile time に XAML の property lookup を生成します。二方式は一つの page で併用できます。`samples/CSharpAot/BindingPage.xaml` は後者の例です。

#### 2. Page の登録と lifecycle 接続

Template は OnEnable で view factory を登録し、navigation item から参照します。page を開くたび factory が呼ばれ、独立した control tree を生成します。`Plugin.cs` の主要 code:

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

InitializeComponent は constructor 中に page resource を読み込みます。host は page を閉じた後 PluginView cleanup callback を呼びます。2枚目の page は `Page` item を追加し、別の view key を登録します。同じ plugin の page は PRI と metadata provider を共有します。

#### 3. Metadata 名と二段階 compile を確認

Template は `XamlProjectName=Plugin` を設定します。そのため WinUI が生成する provider の完全な型名は `Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider` です。この provider は IXamlMetadataProvider を実装し、XAML type 名、property、activation 動作を host に渡します。この完全名を `manifest.template.json` の `ui.metadataProvider` に記載し、`ui.mode=compiled` を維持します。namespace を変更する場合、page の x:Class、C# file、manifest も変更します。Visual Studio template は該当箇所を置換します。

Plugin には二つの native export があります。host はまず HutaoPluginCreate で plugin instance を取得し、compiled UI では DllGetActivationFactory を使って metadata provider を取得します。Template の `XamlExports.cs` は SDK の `PluginXamlExport.GetActivationFactory<T>` 経由で WinUI 生成型に forward します。project はこの file を default compile item から除外し、SDK の `CompiledPluginXaml.targets` が MarkupCompilePass2 後に追加します。Pass1 は XAML compiler が読む managed metadata を生成し、Pass2 は最終生成 code を完成します。export は Pass2 の後に compile され、最終 provider を参照します。

#### 4. Publish、resource 確認、page 表示

Developer PowerShell で template の `NativeAot` configuration を使います。

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
dumpbin /exports .\publish\MyPlugin.dll
makepri dump /if .\publish\MyPlugin.pri /of .\plugin-pri.xml /dt detailed /o
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

`DisableEmbeddedXbf=false` により生成 XBF が PRI（Package Resource Index）に binary data として入ります。`plugin-pri.xml` で `Files/MyPlugin/PluginPage.xbf` に対応する `EmbeddedData` を探します。XBF は compile 済み page data です。package 内には `bin/x64/MyPlugin.dll` と `bin/x64/MyPlugin.pri` を保持します。host は DLL を読み込み、その component の resource lookup を PRI に routing します。

PrototypeHost で `artifacts/MyPlugin.hutao` を開き、page load、title、button click を確認します。その後、通常版と Native AOT 版 production host の両方で install、enable、page 表示を再現します。失敗時はまず package 内 DLL/PRI の名前一致を調べ、次に manifest の provider 完全名と生成 `XamlTypeInfo.g.cs` を照合し、最後に PRI に XBF が本当に embedded data として入っているかを確認します。

## 2. loose XAML を使用する v2 plugin の保守

現在 loose と compiled XAML はどちらも標準 `.xaml` extension を使います。compile されるかは extension でなく project item type（Build Action）で決まります。C# template は default Page item を無効化済みです。loose XAML の Build Action は None にしてください。C++ Core project では CoreView.xaml が None、CppCompiled の PluginPage.xaml のみ Page です。loose XAML は XBF、code connection、自身の PRI を生成しません。compiled XAML は XAML compiler で処理されます。SDK 2.0 は旧 `.hxaml` に非対応です。migration 時に `.xaml` に rename し、project item、package path、LoadXaml argument も合わせて変更します。

```xml
<!-- C#: text resource を Page として compile しない -->
<PropertyGroup>
  <EnableDefaultPageItems>false</EnableDefaultPageItems>
</PropertyGroup>
<ItemGroup>
  <Page Remove="resources\views\Main.xaml" />
  <None Update="resources\views\Main.xaml" />
</ItemGroup>
```

```xml
<!-- C++: project ごとに個別指定 -->
<None Include="CoreView.xaml" />
<!-- CppCompiled project にのみ存在: -->
<Page Include="PluginPage.xaml" />
```

どちらの resource も pack 前に staging にコピーします。loose は `.xaml` source、compiled は XBF を含む component PRI をコピーします（単独 `.xbf` はコピーしない）。同じ file を None と Page の両方で扱わないでください。

以下は `ui.mode=loose` を使い `xaml` capability を宣言済みの v2 project 向けです。`resources/views/Main.xaml` を作成します。

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Spacing="8">
    <TextBlock x:Name="CountText" Text="0" />
    <Button x:Name="IncrementButton" Content="Increment" />
</StackPanel>
```

Template の Exports は維持し、MyPlugin class を以下に置き換えます。必要な using:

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

Manifest を次のように変更します。

```json
"ui": { "mode": "loose" },
"capabilities": ["navigation", "settings", "xaml"]
```

Template project 内の `resources/views/Main.xaml` に置くのがおすすめです。Pack-Plugin.ps1 は `resources` 全体を staging へコピーし path を保つため、script 編集は不要です。手動 staging の同等 command（pack 後に file を追加しないでください）:

```powershell
New-Item -ItemType Directory -Force (Join-Path $stage 'resources\views') | Out-Null
Copy-Item -LiteralPath (Join-Path $root 'resources\views\Main.xaml') -Destination (Join-Path $stage 'resources\views\Main.xaml')
```

最終 package file: `manifest.json`、`bin/x64/MyPlugin.dll`、`resources/views/Main.xaml`。filename は LoadXaml argument と一致させます。view を開くたび新しい control tree が作られ、close 時に event と setting subscription を解除します。

Host の LoadXaml 実装は、xaml capability、active 状態、loose mode を確認 → manifest 相対 path を PackageDirectory 内に解決 → text 読み込み → XamlReader.Load → UIElement を返します。plugin assembly の GetManifestResourceStream は呼び出さず、XAML compiler 生成 code も実行しません。x:Class、x:Bind、`Click="Increment"` は使わず、C#/C++ で event を明示的に接続します。DynamicWindowsRuntimeCast は AOT で WinRT runtime class cast を保持するもので、binding property の generator ではありません。

## 3. 本物の Binding を使う

control と business state を分離する場合は、plugin 独自 ViewModel を使います。完全な reference:

- [SampleViewModel.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/SampleViewModel.cs)
- [BindingPage.xaml](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/BindingPage.xaml)
- [TestPlugin.cs](../src/Snap.Hutao.Plugin.SDK/samples/CSharpAot/TestPlugin.cs) の CreateBindingView()

XAML:

```xml
<TextBlock Text="{Binding Counter, Mode=OneWay}" />
<TextBox Text="{Binding Message, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
<Button Content="Save message" Command="{Binding SaveCommand}" />
```

model は `[WinRT.GeneratedBindableCustomProperty]` + partial で WinRT からアクセス可能な property を生成し、INotifyPropertyChanged で更新を通知、ICommand で button action を処理します。`root.DataContext=model` に設定し、OnClosing で DataContext を clear して Dispose します。通常 v1 JIT Binding と違い、Native AOT で任意 CLR property の runtime reflection discovery に依存してはいけません。setting observer は永続化後に PropertyChanged を発火し、TwoWay draft は SaveCommand で setting に保存します。この例は実際の AOT host × AOT plugin で検証が必要です。

## 4. XAML の相対 path が失敗する理由

次の三種の path を区別してください。

| Path | 解決者 |
|---|---|
| Context.LoadXaml("resources/views/Main.xaml") | SDK host。plugin workspace の manifest path を使用 |
| ms-appx:///Assets/Logo.png | WinUI package/application resource resolver。default は host resource |
| ms-resource:///Resources/Title または x:Uid | MRT Core resource manager。resource mapping/PRI に依存 |

LoadLibrary で DLL を host process に map しても、WinUI の application resource root が DLL の隣へ切り替わるわけではありません。`XamlReader.Load(string)` も `.xaml` file の disk location から相対 Source URI 用の plugin private root を自動作成しません。host install directory を plugin workspace として使わないでください。

一般的な image は package に含めた plugin file を明示的に読み込みます。C# UI thread で bitmap を作成する例:

```csharp
using Windows.Storage;
using Microsoft.UI.Xaml.Media.Imaging;

string path = Path.Combine(Context.PackageDirectory, "assets", "logo.png");
StorageFile file = await StorageFile.GetFileFromPathAsync(path);
using var stream = await file.OpenAsync(FileAccessMode.Read);
BitmapImage bitmap = new();
await bitmap.SetSourceAsync(stream);
// 自分の Image.Source に設定
image.Source = bitmap;
```

file は staging/assets/logo.png に存在し、package 後に変更してはいけません。この例は plugin 自身の package resource を直接読むだけで SDK ABI は増えません。動的 string path は path traversal 防止のため plugin resource root 内に制限し、user data は DataDirectory に書き込みます。XAML の ResourceDictionary.Source、x:Uid、nested custom control が自動 resource resolution に対応するとは推定しないでください。

## 5. 現在の C++ compiled-XAML 実験で何をしているか

実 source の [TestPlugin.Native](../src/Snap.Hutao.Plugin.SDK/samples/CppCompiled) を参照します。この project は独立 Application ではなく WinUI Runtime Component です。PluginPage.idl、PluginPage.xaml、PluginPage.xaml.h/.cpp を含み、IDL が runtime class を定義し、XAML の x:Class が生成 code と接続します。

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

XAML compiler は `.g.h` / `.g.cpp`、Connect/GetBindingConnector などの接続 code、PluginPage.xbf を生成します。default InitializeComponent は `ms-appx:///TestPlugin.Native/PluginPage.xaml` に似た論理 URI を使います。host resource lookup 失敗時は 0x80004005 Cannot locate resource、続いて XamlParseException が報告されました。UserControl を Page に変えただけでは解決しません。

旧 Debug 実験では絶対 URI で standalone XBF を読み込み、外部 Page/Metadata Provider の基本経路を確認しました。新方式ではその配布を廃止しました。通常の WinUI compile flow を維持しつつ component project に次を設定します。

```xml
<EnablePriGenTooling>true</EnablePriGenTooling>
<AppxGeneratePriEnabled>true</AppxGeneratePriEnabled>
<DisableEmbeddedXbf>false</DisableEmbeddedXbf>
```

plugin developer が workspace の絶対 URI を構築する必要はありません。C++ sample の遅延初期化は、plugin context を設定してから compiler が生成した native method を呼ぶためだけに残しています。

```cpp
void PluginPage::InitializeComponent()
{
    // plugin context が使えるまで最初の make_self 呼び出しを遅延する。
}

void PluginPage::InitializePluginView(IPluginContext const& context)
{
    if (_contentLoaded) throw winrt::hresult_illegal_method_call();
    m_context = context;
    PluginPageT<PluginPage>::InitializeComponent();
}
```

生成 method は元の `ms-appx:///TestPlugin.Native/PluginPage.xaml` URI と Connect、GetBindingConnector、x:Bind code を引き続き使います。LoadComponent URI を手書きする必要はありません。旧 PluginXaml.hpp は削除済みです。

### Host は PRI をどのように識別するか？

Native DLL、Metadata Provider、PRI はそれぞれ異なる役割を持ちます。PrototypeHost は App constructor 内で InitializeComponent より前に Application.ResourceManagerRequested に subscribe し、通常の MRT Core ResourceManager を WinUI に渡します。

```csharp
ResourceManagerRequested += (_, args) =>
{
    pluginResources ??= new PluginPriResources();
    args.CustomResourceManager = pluginResources.Manager;
};
```

PluginPriResources は実 ResourceManager の ResourceNotFound を購読します。通常の host resource は既存 PRI で解決します。host lookup が失敗し、resource 名が登録済み plugin component のものだった場合のみ、その component の PRI を調べます。登録は承認済み package load 後、OnLoad 前（Metadata Provider 登録と同時）です。主要処理:

```csharp
ResourceContext context = component.Manager.CreateResourceContext();
// 実装では host context の qualifier 値を component context にコピーする。
ResourceCandidate? candidate = component.Manager.MainResourceMap.TryGetValue(key, context);
if (candidate?.Kind == ResourceCandidateKind.EmbeddedData)
    args.SetResolvedCandidate(candidate);
```

完全な source は[PluginPriResources.cs](../src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin/PluginPriResources.cs)です。MRT Context は作成元 Manager に属するため、host context を別 PRI に直接渡してはいけません。language、scale、theme などの qualifier をコピーします。component routing は DLL filename（`.dll` なし）を一意な resource prefix に使います。たとえば TestPlugin.Native.dll は `Files/TestPlugin.Native/...` に対応します。component PRI はこの prefix または component root 相対 path を使えます。compiler 生成 URI prefix は DLL 名と一致し、host/他 component と重複してはいけません。host lookup が優先され既存 resource は上書きされません。FilePath candidate は扱わず、一時 XBF も書かず、host PRI も変更しません。resource mapping は resident DLL とともに process 終了まで保持されます。

Metadata Provider も必須です。manifest は `ui.mode=compiled`、`metadataProvider=TestPlugin.Native.XamlMetaDataProvider` を指定し、両 host は DllGetActivationFactory で取得します。PrototypeHost は検証済み App.AddOtherProvider を引き続き利用します。production application は既存 control library の自動登録を止められないため、App.PluginXaml.cs が IXamlMetadataProvider を明示実装し、compiler 生成の完全な host provider、次に plugin provider を検索します。PreConstruct は source-generated constructor が InitializeComponent を呼ぶ前に ResourceManagerRequested を購読します。両方の host は同じ PluginPriResources を使い、host PRI file は変更しません。C# compiled project も同じ export/host PRI routing を使用します。production の通常版/AOT build と新しい C# path は Windows 検証待ちです。

## 6. PRI と XBF: deploy と検証

XBF は runtime page の実際の binary data です。PRI には data（EmbeddedData）または file path（FilePath）を格納できます。`DisableEmbeddedXbf=false` は XBF を PRI に埋め込めるようにしますが、**build directory に `.xbf` が生成されなくなるという意味ではありません**。単独 `.xbf` は toolchain の intermediate file として存在する場合がありますが、SDK 2.0 compiled package の deployment file ではありません。

Package 構成例:

```text
TestPlugin.Native.hutao
  manifest.json
  bin/x64/
    TestPlugin.Native.dll
    TestPlugin.Native.pri
```

PRI は entry DLL の隣に同名 `.pri` として置き、files hash manifest に含めます。Pack-Samples.ps1 は component Build output から PRI を取得し TestPlugin.Native.pri に名前を統一します。PRI がなければ失敗し、obj 内の XBF を検索しません。package validation は対応 PRI がない compiled package、または単独 `.xbf` を含む package を拒否します。PRI があるだけではデータ埋め込みを証明できません。MRT EmbeddedData candidate と実 Page 初期化で確認してください。

診断確認のみ（日常開発で必須ではありません）。Developer PowerShell で実行:

```powershell
$pri = Get-ChildItem .\artifacts\native\Debug\compiled -Filter *.pri -File
foreach ($file in $pri) {
    makepri dump /if $file.FullName /of ($file.FullName + '.xml') /o
    if ($LASTEXITCODE -ne 0) { throw "makepri dump failed: $($file.FullName)" }
}
```

XML dump で PluginPage.xbf の resource 名と candidate type を探し、Path ではなく embedded data であることを確認します。PrototypeHost 実行時は `[PluginPRI] Last embedded resource` が plugin resource 名を表示すること（none ではない）と、Generated InitializeComponent returned、x:Bind text、Click の成功を確認します。単独 XBF を含まない新 package でテストしてください。旧 absolute URI の Pass を流用できません。

Upstream reference: [ResourceManagerRequested](https://learn.microsoft.com/windows/windows-app-sdk/api/winrt/microsoft.ui.xaml.application.resourcemanagerrequested)、[MRT ResourceMap.cpp](https://github.com/microsoft/WindowsAppSDK/blob/main/dev/MRTCore/mrt/Microsoft.Windows.ApplicationModel.Resources/src/ResourceMap.cpp)、[WinUI ModernResourceProvider.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/ModernResourceProvider.cpp)、[MRTResource.cpp](https://github.com/microsoft/microsoft-ui-xaml/blob/main/dxaml/xcp/components/mrt/MRTResource.cpp)。TryGetValue が失敗しても ResourceNotFound が発生し、WinUI は EmbeddedData を利用できます。[WinUI #10308](https://github.com/microsoft/microsoft-ui-xaml/issues/10308) の XBF 重複 deploy 報告も参照してください。

2026-11-27、利用者は PrototypeHost の PRI-only page 初期化、embedded resource hit、Click、async command を検証しました。x:Uid が使う TryGetSubtree path は上記 callback を発生させないため、この実装は localized property package の自動処理を保証しません。通常 file candidate、component 間 resource、nested dictionary、複数 thread/plugin、JIT/AOT host は個別検証が必要です。production application に同じ PRI routing は統合済みですが、JIT/AOT compile、startup、runtime は未検証です。

## 7. Test の順序

programmatic → loose + event → loose + Binding の順に通し、その後 compiled を別実験として実行します。実 package file、page 作成、Click、x:Bind、close、reopen を確認し、続けて theme、nested control、二種類の publish host、複数 plugin を試します。上記の利用者検証済み項目以外の resource/Binding 組み合わせは[Testing](PluginSDK2-Testing.md)に従って確認してください。
