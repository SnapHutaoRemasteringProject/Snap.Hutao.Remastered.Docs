# Plugin SDK 1.0 から 2.0 への移行

旧 `.hutao` plugin がある場合、**manifest version だけを書き換えたり、旧 managed DLL を新 package に入れたりしないでください。** 新 template で project を作成し、business code と resource を移行します。新 SDK は lifecycle、setting、notification、navigation、view、command、game DLL declaration などの plugin 能力を維持します。変更されるのは host と plugin の呼び出し境界です。

旧版の基準は[2.0.2 TestPlugin](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/2.0.2/src/Snap.Hutao.Plugin.SDK/TestPlugin)です。以下の v1 code はその例、または明示した短縮例に由来します。旧 code が compiled XAML を使っていたとは仮定しません。

## 1. 何を書き直す必要があるか

| v1 の動作 | v2 への移行 | 現在の状態 |
|---|---|---|
| 通常の C# DLL + AssemblyLoadContext | C# Native AOT shared DLL または C++/WinRT DLL | native entry 実装済み。旧 managed DLL は非互換 |
| PluginMain attribute / HutaoPlugin | HutaoPluginCreate export + SDK HutaoPlugin | 実装済み |
| application csproj / IServiceProvider を参照 | SDK NuGet + 固定 WinRT service | 公開 service 実装済み。任意の内部 service は非公開 |
| OnLoad/Install/Enable/Disable/Uninstall | 同名 lifecycle callback | 実装済み。呼び出し順はより厳密 |
| Reflection で MainView を探して NavigationViewItem を追加 | RegisterView + RegisterNavigationItem | production navigation 統合済み。Windows regression 待ち |
| PluginScopedPage + .hxaml + XamlReader.Load | PluginView + LoadXaml / ParseXaml | 同等動作実装済み |
| Binding、ViewModel、ICommand | plugin 所有 ViewModel + AOT 生成 property metadata | 完全な test example。AOT regression 待ち |
| int/bool/string setting | Context.Settings.Register + `PluginSetting<T>` | ID/name/type が同じ場合 storage 互換 |
| IMessenger / InfoBarMessage | Context.Notify | 実装済み |
| ITaskContext | CaptureDispatcher + InvokeAsync / RunOnUiAsync | 実装済み。await 連続テスト待ち |
| inject/ directory | manifest の gameLibraries と game-libraries capability | 既存 Island launch 経路を復元。実 game 互換性未検証 |
| Harmony、private field、任意 host API | 公開 API を使用。不足 business capability は個別に contract を設計 | 汎用代替なし。非互換 |
| user script（C# 動的 compile） | 必要機能を native plugin として書き直す | 旧 script runtime は復活しない |
| ALC unload / DLL 置換 | 論理 disable。process restart 後に置換 | hot-unload 非対応 |
| GenerateHutaoPlugin | VS Build/Native AOT Publish + Pack-Plugin.ps1: staging→pack→verify | script あり。local verification 待ち |
| compiled .xaml / x:Bind | C++/C# compiled XAML + XBF 埋め込み PRI | C++ は PrototypeHost でテスト済み。C# と production host は Windows 検証待ち |

「実装済み」は code path があるという意味で、すべての Windows/AOT 組み合わせが Pass したという意味ではありません。

## 2. Project file を移行

v1 example には次の project item が含まれます。

```xml
<GenerateHutaoPlugin>true</GenerateHutaoPlugin>
<PackageReference Include="Snap.Hutao.Plugin.SDK" Version="1.0.0" />
<EmbeddedResource Include="TestPluginPage.hxaml">
  <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
</EmbeddedResource>
<ProjectReference Include="..\..\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj" />
```

GenerateHutaoPlugin、旧 SDK reference、application ProjectReference を削除します。新しい `templates/CSharpPlugin` をコピーし、project name、plugin ID、manifest を変更します。新 project の主な設定（完全な設定は template 参照）:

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

**C# plugin は Native AOT Publish が必須です。** host が AOT でなく、C# project に PublishAot=true が設定されていても、通常の `dotnet build` でできた IL DLL は install できません。PublishAot=false の通常 Publish も非対応です。host は Windows native DLL loader と HutaoPluginCreate export を使い、AssemblyLoadContext による CLR assembly 読み込みは行いません。SDK は runtime 中に managed DLL を native code にコンパイルしません。

C++ plugin に Native AOT は不要です。compiler/linker がもともと native code を生成します。CppPlugin template と同じ Contracts.winmd を使います。

## 3. Lifecycle と setting の移行

v1 TestPlugin.OnLoad:

```csharp
pluginService = context.ServiceProvider.GetRequiredService<IPluginService>();
Counter = new PluginSetting<int>(pluginService, nameof(Counter), 0);
Counter.Register(Manifest.Id, "Counter setting for Test Plugin");
messenger.Send(InfoBarMessage.Success("Hello Test Plugin"));
```

v2（static host type ではなく plugin instance の field）:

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

値を更新する際は永続化の完了を待ちます。

```csharp
await counter.SetValueAsync(counter.Value + 1);
await message.SetValueAsync("New message");
await counter.ResetAsync();
```

default は OnLoad で登録し、setting は active 中に読み書きします。OnInstall で独自 file を移行する場合は Context.DataDirectory を使い、処理を idempotent にします。旧 JSON setting を読み込めるよう manifest ID、setting name、type は維持します。install 時に全 value を無条件 reset しないでください。

## 4. Navigation: main window 検索も Harmony も不要

v1 example は OnEnable で SetupPage を呼び、reflection で MainView を探し、VisualTree をたどってから次を実行しました。

```csharp
navigationView!.MenuItems.Add(testPluginItem);
```

Click 時に Frame.Content を直接置換し、window 再生成時には Harmony patch で item を再追加していました。

v2 では OnEnable で view と navigation item を登録します（完全な compile 可能 entry point と project file は[はじめに](PluginSDK2-GettingStarted.md)を参照）。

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

manifest の capabilities に navigation と notifications が必要です。`ui.mode: programmatic` を使います（LoadXaml を使う場合は loose にし xaml を追加）。最初の ID counter は view factory ID、counter-nav は menu item ID、最後の引数 counter は view を参照します。複数 navigation item が別々の view を参照できます。ID は plugin 内で一意にします。Glyph は font icon 文字であり画像 path ではありません。

production Snap Hutao で enable が成功すると、PluginService.Navigation が active session の contribution を読み込み、ServiceRecipientNavigationViewBehavior.RefreshPluginNavigation が実際の NavigationViewItem を作成して application MenuItems に加えます。Click 後は PluginHostPage が CreateView の UIElement を表示します。plugin は MainView instance を取得する必要も、取得することもできません。Disable 時に contribution と menu item が削除され、window 再生成時は service から作り直されます。現在登録できるのは OnLoad / OnEnable のみで、任意のタイミングに host menu を直接変更できません。新しい navigation の動作は実際の host でテストが必要です。

C++ の同等実装（IHutaoPlugin と IPluginViewFactory を実装する class 内）:

```cpp
void OnEnable()
{
    auto contributions = context.Contributions();
    viewRegistration = contributions.RegisterView(L"counter", get_strong().as<IPluginViewFactory>());
    navigationRegistration = contributions.RegisterNavigationItem(
        L"counter-nav", L"Counter", L"\uE74C", L"counter");
}
```

CreateView、IPluginView、OnClosing、Revoke を含む[完全な C++ template](../src/Snap.Hutao.Plugin.SDK/templates/CppPlugin/MyPlugin.cpp)を参照してください。C# facade は登録 token を自動保存しますが、C++ は自身で保存して revoke します。

## 5. UI、XAML、ViewModel

v1 `TestPluginPage.hxaml.cs` の要点:

```csharp
public TestPluginPage(HutaoPlugin plugin) : base(plugin)
{
    LoadXamlManually("TestPluginPage.hxaml");
}
```

旧 PluginScopedPage.LoadXamlManually はまず Assembly.GetManifestResourceStream で EmbeddedResource を読み、見つからない場合は Assembly.Location の隣の file を試します。その後 `XamlReader.Load(string)` を呼び、結果を Page.Content に代入します。これは XAML compiler が生成する InitializeComponent ではなく、plugin 独自の XBF/PRI も使いません。

v2 では標準 `.xaml` 拡張子にし、Page ではなく None item として staging/views/ に置いて次を呼びます。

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

CounterViewModel は独自型で、application の ViewModel base class は参照しません。`TextBlock Text="{Binding Counter}"` 向けの最小 bindable 実装:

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

OneWay、TwoWay、ICommand、INotifyPropertyChanged、GeneratedBindableCustomProperty の学習には `samples/CSharpAot/SampleViewModel.cs` と BindingPage.xaml をコピーできます。コードと resource layout 全体は[XAML ガイド](PluginSDK2-Xaml.md)を参照してください。旧 XAML の host 内部 control、markup extension、reflection-based binding を公開 API と見なさないでください。

## 6. Command、notification、threading

v1 の IMessenger/InfoBarMessage は Context.Notify に置き換えます。host の IMessenger を取得する必要はありません。plugin manager と PrototypeHost の両方で実行できる command を登録します。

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

manifest に commands、settings、notifications capability を追加します。async command は SDK adapter を通じて実行されます。通常の UI Click callback では host ITaskContext の代わりに `Context.RunOnUiAsync(Func<Task>)` を明示的に呼びます。background task を開始する前に UI で dispatcher を capture し、worker では通常 data のみ処理して dispatcher.InvokeAsync で UI に戻ります。API と Engineering Notes E14 を参照してください。

## 7. 既存 game DLL extension

v1 の [GameIslandInterop](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/2.0.2/src/Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Game/Island/GameIslandInterop.cs) は enabled plugin の inject/ directory から DLL を列挙していました。この host extension point は v2 で復元されましたが、directory に任意 file があるだけで自動実行はしません。package は gameLibraries と game-libraries capability を明示宣言し、利用者は trust 時に要求内容を確認できます。package 検証、active session、整合性確認は host が行うため、plugin 自身が Windows process-control API を呼ぶ必要はありません。

既存 game extension は[Package Format](PluginSDK2-Packages.md)の declaration に従い、合法的に再配布できる third-party component を保持して v2 package を作成します。有効な v2 native plugin entry も必須であり、旧 managed-only plugin はそのまま使えません。対象は既存 Island の新規 game launch path のみです。通常起動、既に起動中の game、Resume は対象外です。PrototypeHost は game を起動せず contribution も実行しません。third-party component のライセンス、game rule、anti-cheat compatibility、account safety、設定 file の場所は個別に確認してください。ReShade は未検証です。

## 8. 新しい package を作成し、install/検証

[Getting Started](PluginSDK2-GettingStarted.md)に従い SDK 配布物を生成/取得します。VS Build/Publish 後、template の Pack-Plugin.ps1 を実行して `.hutao` output を確認します。production app では旧 plugin を uninstall（`Plugins/<id>` の data は保持）し、同じ ID の新 package を install して source と hash を確認します。順に enable、navigation item 表示、view 表示、command、setting の読み書き、disable、再 enable、restart、uninstall を試します。game extension がある場合は許可された管理環境でのみ互換性を検証します。package validation が成功しても game が正常動作する証明にはなりません。

application install file を変更したり、Harmony/ALC を復活させたり、未公開 internal object を使ったり、game の security mechanism を迂回したりしないでください。必要な business interface が不足する場合は、internal implementation に依存せず、最小再現と希望する公開 service を提出してください。
