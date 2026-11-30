# SDK 2.0 API リファレンス

このリファレンスは HutaoPlugin.idl、C# PluginContext.cs / PluginSettings.cs / HutaoPlugin.cs、および production host の PluginHostContext.cs に基づきます。SDK product version 2.0 と ABI major 1 / minor 0 は別の概念です。ABI は DLL と host の binary interface であり、C# / C++ project を refactor しても既存 IID や vtable method の順番を変更してはいけません。

ABI、NuGet、host、plugin の関係は[アーキテクチャと開発モデル](PluginSDK2-Architecture.md)を参照してください。[Engineering Notes](PluginSDK2-EngineeringNotes.md)では threading、marshaling、XAML、build に関する過去の問題を説明します。

旧 API と新しい code の比較は[Migration](PluginSDK2-Migration.md)、UI 全体の例と XBF/PRI の説明は[XAML 開発ガイド](PluginSDK2-Xaml.md)にあります。game extension library は[Packages](PluginSDK2-Packages.md)で宣言する contribution であり、汎用 process-control ABI を追加するものではありません。

新しい business service は C# Authoring で定義します。[C# First business API](PluginSDK2-Authoring.md)を参照してください。C# の `Context.GamePath` は `IHutaoGamePathService?` を返します。C++ は `GetService(guid_of<IHutaoGamePathService>())` を使います。`LocateAsync()` には game-path capability と active UI STA が必要で、実際の application service を呼び出し、path が見つからなければ空文字列を返します。

## 1. Lifecycle と threading

| Callback | 実行タイミング | 実行できること |
|---|---|---|
| OnLoad(context) | export 成功後、新しい instance ごと | context を保存、default setting 登録、setting 読み込み、log、temporary contribution 登録。notification は enable まで buffer |
| OnInstall() | 初回 OnLoad 成功後、package hash に install 完了 marker がない場合 | private data を初期化し、idempotent migration を実施。contribution は登録しない |
| OnEnable() | OnLoad と任意の OnInstall が成功した後 | view、navigation、command を登録。host は viewId を検証し、commit 後に表示 |
| OnDisable() | disable、正常終了、enable の部分失敗 | token revoke、event unsubscribe、作業 cancel、object 解放。view/dialog は新規作成しない |
| OnUninstall() | active instance の uninstall 時、OnDisable の後 | business cleanup。host の default は user data 保持。disabled plugin の uninstall では DLL を再実行しない |

Lifecycle callback は Windows DLLMain ではありません。host は main UI STA（Single-Threaded Apartment）で callback を実行します。OnInstall 成功後に marker が記録されます。プロセス crash 時に第三者の file/network 副作用が厳密に一度だけ実行される保証はないため、install 処理は idempotent にします。C++/CLR exception を native boundary 越しに投げてはいけません。C++/WinRT と CsWinRT は失敗を HRESULT に変換し、host が記録して cleanup します。

View lifecycle: RegisterView は factory の登録のみ行います。navigation 時に host は CreateView(viewId) を呼び、Element を取得し ContentControl に追加します。view を離れるときは visual tree から外す前に OnClosing を呼びます。plugin session が同時に host 表示できる view は最大一つです。OnLoad でまだ存在しない XamlRoot にアクセスしたり、同じ UIElement を複数の parent に入れたりしないでください。

## 2. C# facade

`HutaoPlugin` は plugin author が継承する abstract class です。`Context` は OnLoad 開始後に利用可能になります。ABI 越しには渡されません。`PluginExport.Create<T>(uint, nint*)` は plugin 側 ComWrappers を初期化し、T を生成して IHutaoPlugin を export します。T には public parameterless constructor が必要です。DLL は HutaoPluginCreate を export します。成功時 `result` は owned reference を一つ持つ IInspectable であり、host が release します。

### PluginContext

| Member | Return / parameter | 制約と用途 |
|---|---|---|
| PluginId, PluginName, PluginVersion | string | Manifest metadata |
| PackageDirectory | string | 検証済み展開 workspace。read-only として扱う。永続 storage ではない |
| DataDirectory | string | plugin 専用の永続 data directory |
| ApiMinor | uint | 現在の host ABI minor = 0 |
| Settings | PluginSettings | settings capability が必要 |
| HasThreadAccess | bool | UI callback 内で利用可能。worker は事前に CaptureDispatcher した object を利用 |
| Log(kind,message) | void | UI STA で log。notifications 権限は不要 |
| Notify(kind,message) | void | notifications が必要。activation 中は buffer、active 時に host が表示 |
| LoadXaml(relativePath) | UIElement | xaml + loose が必要。manifest 宣言済み `.xaml` のみ |
| ParseXaml(markup) | UIElement | xaml + loose が必要。host の XamlReader.Load で解析、最大 1 MiB |
| ShowMessageAsync(title,message,primaryText="OK",secondaryText="Cancel") | `Task<DialogResult>` | dialogs と active 状態が必要。XamlRoot は host が用意し、ユーザーの選択を返す |
| RegisterView(id,factory) | IDisposable | navigation が必要。`Func<PluginView>` を登録、viewId は plugin 内で一意 |
| RegisterNavigationItem(id,title,iconGlyph,viewId) | IDisposable | navigation が必要。登録済み viewId を参照。iconGlyph は Unicode scalar 一つまたは空 |
| RegisterCommand(id,title,execute) | IDisposable | commands が必要。execute は `Func<Task>`。await しない長時間処理を開始しない |
| CaptureDispatcher() | PluginDispatcher | UI thread でのみ呼び出し。worker に渡せる dispatcher を返す |
| InvokeAsync(Action) | Task | UI から dispatcher callback に入る。worker は capture 済み PluginDispatcher を使う |
| `RunOnUiAsync(Func<Task>)` | Task | plugin UI event 用。plugin synchronization context を設定し、後続 await を UI に戻す。worker→UI 切り替え API ではない |
| Dispose() | void | SDK 内でも登録を cleanup。author は host context を早期 Dispose しない |

NotificationKind: Information=0, Success=1, Warning=2, Error=3。DialogResult: None=0, Primary=1, Secondary=2。キャンセルや dialog を閉じることは Primary を意味しません。SDK dialog は plugin ごとに同時一つまでです。

### Settings

対応型は int (Int32)、bool (Boolean)、string (String) のみです。OnLoad で default を登録します。

```csharp
private PluginSetting<int> counter = null!;
private PluginSetting<string> message = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Number of clicks");
    message = context.Settings.Register("Message", "Default Message", "Saved message");
}
```

`PluginSetting<T>` の Name は setting 名、Value は cache を同期読み込み、SetValueAsync(T) は disk write・cache 更新・notification を待ち、ResetAsync() は登録済み default に戻します。Subscribe(Action) は永続化後の変更を監視し IDisposable を返します。write は active 時のみ可能です。OnInstall/OnLoad で任意の write をしないでください。private install migration data には DataDirectory を使います。setting 名は plugin 内で case-insensitive、重複登録は失敗します。上限は setting 128 個、observer 32 個です。

```csharp
IDisposable subscription = counter.Subscribe(() => countText.Text = counter.Value.ToString());
await counter.SetValueAsync(counter.Value + 1);
await counter.ResetAsync();
// ページを閉じるとき:
subscription.Dispose();
```

永続 file は `Plugins/<id>/<name>.json` です。各 file は raw JSON primitive を含み、JSON object を string として保存する形式ではありません。同名・同型の旧 setting は読み込まれます。型不一致の場合は default を使い log に記録します。Reset は旧版互換の clear marker として空 file を書きます。write は host background で行われ、成功まで Value は変わりません。cache、observer、serialization を迂回して plugin から setting file を直接編集しないでください。

### Background work と UI thread

plugin と host の二つの独立した Native AOT DLL は別々の .NET runtime を持ちます。Windows DispatcherQueue は共有可能な native object ですが、SynchronizationContext.Current は各 managed runtime に属します。SDK は ABI callback から C# に入るとき plugin 側 context を設定し、各 Post callback でも設定し直します。host service を引き続き使う経路では ConfigureAwait(false) を使わないでください。

```csharp
private async Task ExecuteAsync()
{
    PluginDispatcher dispatcher = Context.CaptureDispatcher();
    string dataDir = Context.DataDirectory; // 通常の string は UI で取得
    await Task.Run(async () =>
    {
        // worker: 通常 data と I/O のみ。Context/control/Settings に触れない。
        string text = await File.ReadAllTextAsync(Path.Combine(dataDir, "message.txt"));
        await dispatcher.InvokeAsync(() => Context.Log(NotificationKind.Information, text));
    });
    // ここも UI STA のままになるはず（SDK synchronization context が continuation を戻す）。
    await Context.ShowMessageAsync("Plugin", "Completed");
}
```

Dispatcher.InvokeAsync(Action) は callback が UI で実行されることを保証しますが、その後の任意の worker code が UI に変わることは保証しません。worker は capture 済み `dispatcher.HasThreadAccess` を使います。worker から `Context.Dispatcher` にアクセスして service を取得しないでください。SDK service は UI STA が default です。thread が違うと RPC_E_WRONG_THREAD 0x8001010E が返ります。thread check の削除、UI block、同期 Wait/Result、内部 pointer 取得で回避しないでください。

WinUI の Click/Command などの event は SDK ABI adapter を通らない場合があります。async event handler は Context.RunOnUiAsync で包み、その中で exception を処理します。ページを閉じるときは handler を外し、observer を revoke し、自分の work を cancel します。SDK は第三者 Task を強制 cancel できません。shutdown に応答するよう実装し、完了時にページが閉じているか確認してください。

## 3. サポートされる三つの UI mode と一つの実験

| ui.mode | 対応する UI | 注意点 |
|---|---|---|
| none | navigation/view を登録しない | command と setting は可能 |
| programmatic | Button / StackPanel などの組み込み control を生成 | xaml capability 不要 |
| loose | programmatic control、LoadXaml/ParseXaml | xaml capability 必須。loose XAML では x:Class/compiled event 不可 |
| compiled | WinUI runtime component + XBF 埋め込み component PRI | C++ は PrototypeHost でテスト済み、production host に統合済みだが検証待ち。C# compiled 未実装 |

### Loose XAML (.xaml)

拡張子が標準でもコンパイルを意味しません。C# project は EnableDefaultPageItems を無効にし、ファイルを None にします。C++ project は Page ではなく None を使います。SDK 2.0 の `LoadXaml` が受け取るのは `.xaml` のみで、旧 `.hxaml` には非対応です。

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Button x:Name="RunButton" Content="Run"/>
</StackPanel>
```

`staging/views/Main.xaml` に置き、`Context.LoadXaml("views/Main.xaml")` を呼びます。XamlReader.Load は native control を返し、WinRT ABI 経由で UIElement に projection されます。C# Native AOT では動的 target type の projection が trim される可能性があるため、cast を行う method に対象型を注釈します。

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

DynamicWindowsRuntimeCast は trim 時に runtime-class cast metadata を保持する CsWinRT attribute で、通常の C# cast の代替ではありません。CsWinRT1034 を suppression しないでください。x:Name/FindName は同じ namescope を使います。loose XAML では compiler が生成する `Click="Handler"` や x:Bind に依存できません。

### C# AOT Binding / MVVM

Binding は ICustomPropertyProvider 経由で C# property を読み取ります。x:Bind と違い compiled code ではありません。独自 C# AOT ViewModel は partial とし、`[WinRT.GeneratedBindableCustomProperty]` を付けます。property notification 用に INotifyPropertyChanged を実装します。ICommand 実装も partial にすると CsWinRT が対応 ABI wrapper を生成できます。property 検出に reflection を使わないでください。完全な例は `samples/CSharpAot/SampleViewModel.cs` と `BindingPage.xaml`（Counter OneWay、Message TwoWay と UpdateSourceTrigger=PropertyChanged、Increment/Save command、cleanup）です。TwoWay edit は draft のみ変更し、Save が明示的に永続化します。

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

`root.DataContext = model` とすると native WinUI は plugin 側 CCW（COM Callable Wrapper）経由で Model にアクセスします。host は Model CLR type を知る必要はありません。この実装は独立 AOT runtime 間で実際に検証する必要があり、すべての Binding/converter/template のサポートはまだ約束できません。event-based UI は別の baseline で、Binding 成功の証拠ではありません。

### Compiled XAML の実験

C++ runtime-component Page は通常の IDL、x:Class、x:Bind、compiler が生成する Connect/GetBindingConnector、InitializeComponent を使います。XBF は component PRI に埋め込まれ、単独配布しません。両 host は同一の PluginPriResources を使います。ResourceManagerRequested が通常 MRT manager を接続し、ResourceNotFound は未検出 component resource を PRI に routing して EmbeddedData を返します。PrototypeHost は生成済み AddOtherProvider を使用します。production host は provider 自動生成を維持し、IXamlMetadataProvider を明示実装して plugin provider lookup を追加します。C++ PRI page、Click、Exercise ABI はユーザーによる成功報告があります。production build、二つの release configuration、全 resource 動作は未検証です。C# compiled template も同じ PRI routing と WinRT activation interface を使います。[XAML ガイド](PluginSDK2-Xaml.md)を参照してください。

## 4. C++/WinRT ABI リファレンス

MIDL の14 interface と IID は HutaoPlugin.idl で定義されています。公開 parameter は WinRT String/Guid/Boolean/Int32/UInt32/IInspectable、UIElement、または WinRT async type を使います。std::string、C++ pointer、.NET Task、GCHandle、managed object address を ABI 越しに渡してはいけません。

| Interface | Method/property | 役割 |
|---|---|---|
| IHutaoPlugin | OnLoad/OnInstall/OnEnable/OnDisable/OnUninstall | entry instance lifecycle |
| IPluginContext | PluginId/Name/Version、PackageDirectory/DataDirectory、AbiMajor/ApiMinor、Settings/Notifications/Dispatcher/Dialogs/Contributions/Ui、Log、GetService(Guid) | host が提供する制限付き context |
| IPluginSettings | RegisterInt32/Boolean/String、GetInt32/Boolean/String、SetInt32/Boolean/StringAsync、ResetAsync、Subscribe | setting。Set/Reset は IAsyncAction を返す |
| IPluginNotifications | Show(kind,message) | notification |
| IPluginDialogs | ShowMessageAsync(title,message,primary,secondary) | `IAsyncOperation<DialogResult>` |
| IPluginDispatcher | HasThreadAccess、InvokeAsync(IPluginAction) | worker→UI の唯一の ABI entry |
| IPluginAction | Invoke() | schedule された同期 callback |
| IPluginContributions | RegisterCommand、RegisterNavigationItem、RegisterView | IPluginRegistration を返す |
| IPluginRegistration | Revoke() | UI STA で idempotent に revoke |
| IPluginViewFactory | CreateView(viewId) | IPluginView を返す |
| IPluginView | Element、OnClosing | 実 UIElement と close cleanup |
| IPluginCommand | ExecuteAsync(commandId) | IAsyncAction を返す |
| IPluginSettingObserver | OnChanged(name) | 永続化済み setting observer |
| IPluginUi | LoadXaml(relativePath)、ParseXaml(markup) | Loose XAML |

GetService が認識するのは上記の許可済み service IID のみです。未知 Guid は null を返します。service を取得しても capability/phase validation は迂回できません。application の IServiceProvider、Window、ViewModel、IMessenger、database、game injection interface を query しないでください。WinRT QI（QueryInterface）は security boundary ではなく、host は呼び出し時に権限を再検証します。

```cpp
auto settings = context.Settings();
settings.RegisterInt32(L"Counter", 0, L"Clicks");
// active:
co_await settings.SetInt32Async(L"Counter", settings.GetInt32(L"Counter") + 1);
auto dispatcher = context.Dispatcher();
winrt::apartment_context ui;
co_await winrt::resume_background();
// action は IPluginAction を実装する agile WinRT object
co_await dispatcher.InvokeAsync(action);
co_await ui;
auto result = co_await context.Dialogs().ShowMessageAsync(L"Plugin", L"Done", L"OK", L"Cancel");
```

coroutine、IPluginAction、registration token、get_strong() の完全な例は `samples/CppCore/TestPlugin.cpp` にあります。coroutine suspend を越えて object lifetime を保持します。worker は Context を使いません。callback と Dispatcher は IAgileObject（COM apartment を越えて利用可能な object）または検証済み marshaling 方式をサポートする必要があります。UI で co_await を block しないでください。

## 5. Error と制約

- 固定 IID の core 14 個は IDL が source of truth です。新 business interface は C# Authoring を source とし、IID を明示固定し、既存 interface の順序を変更しません。
- HRESULT error: entry parameter、ABI mismatch、permission、thread、resource の error は生成 projection が language exception に変換します。C++ は hresult_error / check_hresult、C# は exception と Task を使います。plugin boundary と event handler では元の message を保持してください。
- Contribution 上限: plugin あたり view 16、navigation item 16、command 64。local ID は ASCII で最大64文字、英字/数字で開始し ._- を含められ、case-insensitive です。title は1–128文字、navigation glyph は Unicode scalar 一つまたは空です。
- Module residency: 一つの process 内で同じ ID が指せる version/path/hash は一つです。Disable は contribution を revoke しますが DLL は unload しません。失敗 module は次回 process start まで quarantine されます。native code を sandbox として扱わないでください。
- Source of truth: HutaoPlugin.idl、HutaoPlugin.hpp、SDK C# facade。この文書は未実装の host service を追加しません。
