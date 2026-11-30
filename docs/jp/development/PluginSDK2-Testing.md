# SDK 2.0 検証、トラブルシューティング、v1 移行

最初に[アーキテクチャと開発モデル](PluginSDK2-Architecture.md)を読んでください。過去の build/runtime failure、元の diagnostic、修正 commit、検証範囲は[Engineering Notes](PluginSDK2-EngineeringNotes.md)にまとめています。このページでは現行版の regression test を実行します。過去の Pass を現在の Pass として扱わないでください。

新しい C# First service の WinMD/IID、四つの組み合わせ、実 DI test は[Authoring 検証](PluginSDK2-Authoring.md)を参照します。二つの core sample で Exercise C# First service command を実行してください。PrototypeHost は fixture を使います。production application では breakpoint を使って IGameService.GetGamePathAsync が実際に呼ばれることを確認します。

## 1. Build と regression

### A. Visual Studio での日常的な Debug

1. 起動中の PrototypeHost を閉じます。`src/Snap.Hutao.Plugin.SDK/Snap.Hutao.Plugin.SDK.slnx` を開き、Debug | x64 を選び、Build Solution を実行します。MIDL/projection と二つの C++ DLL は Build で自動生成されます。
2. Samples で TestPlugin.Aot を右クリック → Publish → NativeAot → Publish。`artifacts/aot-plugin/TestPlugin.Aot.dll` を確認します。C# Build はこの手順の代わりになりません。
3. SDK root の terminal で package を作成します（日常用 script はこれだけ）。

```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

C# だけ再 publish する場合は `-Sample CSharpAot`、C++ sample 一つだけ変更した場合は `-Sample CppCore` または `-Sample CppCompiled` を追加します。script は Build/Publish を再実行しません。C# 変更前に host を閉じ、Publish 成功後に package 化します。必要であれば古い `artifacts/aot-plugin` を削除してください。古い file を新しい publish output と取り違えないでください。

4. PrototypeHost を startup project にして F5。package を切り替える前に process 全体を閉じて再起動します。

| Button | Package | 検証する view |
|---|---|---|
| C++ core | artifacts/TestPlugin.Native.Core.hutao | programmatic、loose |
| C++ compiled (experimental) | artifacts/TestPlugin.Native.hutao | main、x:Bind、Click |
| C# AOT sample | artifacts/TestPlugin.hutao | main、binding、programmatic |

sample launcher には package path のみ入力します。Inspect and load → Trust this package を押し、各 Plugin view を選び control をクリックします。C# main では counter の確認、編集、Save を試し、binding では OneWay/TwoWay と ICommand を確認します。Exercise ABI → Run command を選び、dialog で OK を押して Command completed を確認します。続けて Disable and re-enable、Uninstall session を行います。Bare DLL には検証済み resource manifest がないため、通常の UI test では必ず `.hutao` package を使います。

### B. Release host matrix

1. VS で Release | x64 を選び Build Solution。C# plugin code が変わっていたら TestPlugin.Aot（NativeAot）を再 Publish。
2. SDK root で `pwsh -File .\build\Pack-Samples.ps1 -Configuration Release` を実行。
3. PrototypeHost を右クリック → Publish → JitRelease → Publish し `artifacts/jit-host/PrototypeHost.exe` を生成。その後 NativeAot → Publish で `artifacts/aot-host/PrototypeHost.exe` を生成します。両 directory に resources.pri が必要です。二つの publish directory を混在/上書きしないでください。
4. それぞれの publish EXE を起動し、A の三 package を再確認します。package 切替時は毎回 process を閉じます。F5 Debug は Release Native AOT と同じではありません。
5. Package negative case は `build/Test-Packaging.ps1` を実行（maintainer regression のみ）。通常 managed DLL の診断は下記を参照。

Test workspace は `LocalAppData/Snap.Hutao.Plugin.SDK.Tests` で production app と分離されています。install marker は test process 内の memory state です。

## 2. Core case と証拠

| ID | 手順 | 必須の結果 |
|---|---|---|
| ABI-01 | 各 host で C++ core / C# AOT を load | export、QI、OnLoad、OnInstall、OnEnable 完了。実 UIElement が表示 |
| UI-01 | programmatic view を選択して Button をクリック | native control の text 変更と notification。XAML parse なし |
| UI-02 | loose view で button をクリック | manifest の `.xaml` が load され、named control と Click callback が動作 |
| UI-03 | C# Binding view で Increment、Message 編集、Save | Counter OneWay 更新、TextBox TwoWay draft 更新、ICommand 実行。再表示時に保存値あり |
| ASYNC-01 | Exercise ABI を選び Run command | int/bool/string setting round-trip。worker は UI access なし、dispatcher callback は access あり。dialog OK。C# の二回の Task.Yield と各段階 assertion 成功 |
| LIFE-01 | Disable and re-enable | OnDisable 後に UI/contribution 消失。同じ package/module の新 instance が OnLoad/OnEnable。OnInstall は再実行しない |
| LIFE-02 | Uninstall session | active の OnDisable/OnUninstall。FreeLibrary しない |
| LIFE-03 | plugin に故意に throw させ、enable/disable と open/close を反復 | HRESULT/log 正確。重複 contribution、view/event/setting observer の残存なし。失敗 module は同一 process で置換不可 |
| PKG-01 | Test-Packaging.ps1 | 正常 package は Pass。余分な file、path traversal、case conflict、manifest 欠落、DLL 改変は拒否 |
| PKG-02 | managed DLL、誤 architecture、重複 ID、誤 hash を追加 | pack/verify/install が拒否。scan 中に DLL を実行しない |
| SEC-01 | trust 拒否、package 改変、elevated 起動、異常終了 | 未承認 hash は load されない。elevated host は auto-enable しない。running marker で recovery mode |
| SET-01 | application setting page で変更/Reset、restart | cache と永続 file が一致し plugin page refresh。I/O failure を成功扱いしない |
| UPDATE-01 | test v1 install、v2 stage、restart/apply/enable | 旧 process では置換なし。新 version 成功まで backup 保持。中断/rollback も試験 |
| GAME-01 | capability 欠落、未宣言 path、重複宣言、不正 PE、改変 package | validator が拒否し game を実行しない |
| GAME-02 | game が許可する隔離環境で、承認済み active package の Island launch extension を検証 | 宣言 library のみ今回の launch に含む。未承認/disabled、通常 launch、Resume は含めない。互換性保証なし（NotRun） |
| NAV-01 | 複数 plugin contribution、page 間 navigation/back、window 再構築 | built-in navigation 正常。plugin ID unique。PluginHostPage が view を host し、離脱時に close |
| BUILD-01 | production app JIT/AOT MSIX とサポート対象 unpackaged 起動 | install、navigation、notification、setting、終了が正常。既存 release behavior に regression なし |

### Host × plugin 全組み合わせ

| Plugin output | JIT PrototypeHost | Native AOT PrototypeHost |
|---|---|---|
| C++ Core（programmatic UI、loose .xaml） | Positive run | Positive run |
| C++ Compiled（XBF、x:Bind） | Positive experiment | Positive experiment |
| C# Native AOT | Positive run | Positive run |
| 通常 C# IL DLL（PublishAot=false、bare DLL） | 利用者確認済み失敗。export なし | EntryPointNotFoundException / Win32 127 を観測 |

上の最初の六組はそれぞれ実行結果を記録してください。compiled XAML は実験段階です。最後の二組は診断用途であり、通常 managed plugin のサポートを意味しません。PrototypeHost の bare-DLL debug entry は PE pre-check を追加せず、Windows native loader LoadLibraryExW または CsWin32 GetProcAddress の実際の error を観察します。production `.hutao` は native x64 DLL を引き続き要求し、従来の CorHeader check を維持します。Native AOT output を上書きせず、独立の診断 sample を build します。

```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```

script は正しい package entry を通常 managed DLL に置き換え、正しい SHA256 を再計算してから verify が拒否することを要求します。hash が誤っているだけとは説明できません。続けて JIT/AOT PrototypeHost を別々に起動し、その bare DLL の絶対 path を手入力（package 化しない）して Inspect and load します。ローカルで自分が build した信頼済み sample のみ使用してください。LoadLibraryExW の成否を記録します。失敗時は Win32Exception.NativeErrorCode、mapping 成功後に HutaoPluginCreate export がない場合は CsWin32 GetProcAddress の EntryPointNotFoundException を記録します。2026-11-27、利用者は両 host で通常 IL DLL を load できないと報告しました。提供された AOT log では LoadLibraryExW は成功したものの GetProcAddress(HutaoPluginCreate) は ERROR_PROC_NOT_FOUND (127) を返しました。JIT も失敗しましたが完全な stack はありません。これは通常 Build が native export を生成しないことを示し、ALC managed loader の復活ではありません。各 case で commit、SDK version、host path、package SHA256、Windows build、log、Pass/Fail/NotRun を記録します。production Snap Hutao には compiled mode が統合されていますが、実際の build/runtime 検証は必要です。

C++ compiled は独立した実験として検証します。CppCompiled を rebuild し DLL + PRI のみの新 package を作成し、C++ compiled (experimental) を選択します。Generated InitializeComponent returned、`[PluginPRI] Last embedded resource` が component resource（none ではない）、x:Bind text、Click を確認します。theme、nested control、同名 resource、複数 plugin、二つの publish host も試します。標準 template App の AddOtherProvider 接続も要検証です。失敗しても core の programmatic/loose test には影響しません。production app は compiled を install/enable できるようになったため、C# でも同じ手順を行います。`dumpbin /exports` で二つの export を検証し、`makepri dump` で二ページの XBF が EmbeddedData であることを確認し、Binding page で counter と theme text の更新を試します。

## 3. 現在の状態と release gate

実際に報告されたテスト（旧 Debug harness）: 二種類の DLL build/publish と package 作成成功、両 plugin で UI load 成功。C++ compiled Page は旧 standalone XBF/absolute URI 方式で成功し、新 PRI-only 経路も後日利用者が成功を確認（下の E22）。2026-11-27 には C++ Core が正常 load したという確認もあります（project 分割前）。分割後 project、標準 extension、positive 6/negative 2 matrix は再テストが必要です。C# Exercise ABI は一度 Expected UI STA で失敗し、その後 commit された synchronization-context 修正の完全回帰証拠はありません。旧 JIT/AOT publish host は両方 startup FailFast となり、後に標準 WinUI template が導入されました。

今回の構造変更、production-host integration、三つの core UI、Binding example、local SDK distribution、update recovery、test script は source implementation であり、**Windows 実行環境での新しい build/run 結果はありません**。実装完了をテスト Pass と見なさないでください。merge/release 前に前述の test を実行してください。特に標準 WinUI metadata provider、resource publish、C# AOT Binding、production DI generator、shutdown、update fault injection が重要です。元の Design.md との差: update は明示的な app restart が必要、旧 package は data を保持して uninstall してから新規 install、compiled XAML の production source 経路は開放済みだが runtime 未検証、NuGet 未公開、ABI reference count stress・全 transaction fault injection・production performance baseline 未実施です。後続の実 Windows log でこれらを閉じる必要があり、隠れた互換性保証ではありません。

## 4. Production application のテスト

`src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx` を開き、repository 既存の AOT/non-AOT build と MSIX publish flow を使用します。plugin 問題回避のため application TFM、Windows App SDK、CI publish 設定を変更しないでください。まず独立 profile（repository の `SNAP_HUTAO_PROFILE_ROOT` は unpackaged のみ対応）を使い、実ユーザーの Plugins directory を避けるのが推奨です。plugin management page で二つの core `.hutao` package を install し、上記 case を実施します。elevated user confirmation、正常終了、crash 模擬、再起動、update/rollback、旧 package list と data 保持も確認します。production app は core host source を含み、PrototypeHost は Compile Link で同じ file を compile します。Snap.Hutao.Plugin.Host.dll には依存しません。

## 5. よくある問題の調査

| Error | 原因と確認事項 |
|---|---|
| MSB3073 Generate-Contracts.ps1 | 外部 script exit code。`-tl:off -v:normal` で実際の MIDL/MSVC/WinMD error を確認 |
| Package entry must be native x64 DLL | C# Build 普通出力、architecture 不一致、PE 破損。Native AOT Publish をやり直す |
| LoadLibrary / missing export | `dumpbin /exports`、`/dependents`、entry、VC runtime、native dependency を確認 |
| XAML parsing failed / Cannot locate resource | ui.mode、manifest path、resource hash を確認。compiled は component PRI、logical resource key、EmbeddedData candidate を調べ、ABI failure と決めつけない |
| Specified cast is not valid / CsWinRT1034 | Native AOT が動的 runtimeclass projection を trim。実際の cast target に DynamicWindowsRuntimeCast を付与 |
| Expected UI STA / 0x8001010E | worker が host service にアクセス、または await continuation で plugin runtime の synchronization context 消失。CaptureDispatcher、UiCall、各 await を確認。CheckThread を削除しない |
| 0xC000027B / 0xC0000602 | XAML stowed exception / fail-fast。debugger `$stowedexception`、元 HRESULT、startup-error.txt を確認し、最後の RaiseFailFastException stack だけに頼らない |
| Debug 正常、Publish 起動時 crash | resources.pri、publish output、WinUI initialization を比較。標準 project は App.xaml と生成 InitializeComponent が必要。PrototypeHost は PRI 存在も確認 |
| Plugin ID already mapped / restart required | module residency/quarantine。process を閉じる。FreeLibrary は不可 |
| NU1507 | NuGet Central Package Management の複数 source warning。実 feed の Package Source Mapping を設定し、AOT error と誤認しない |

## 6. v1 → v2 migration

コードの完全な行単位移行は[Migration](PluginSDK2-Migration.md)、compiled resource、PRI、loose XAML の例は[XAML](PluginSDK2-Xaml.md)を参照します。

旧 Snap.Hutao.Plugin.SDK 1.0.0 は netstandard2.0 の build-only NuGet package（`IncludeBuildOutput=false`）で、`.targets/GenerateHutaoPlugin` により通常 Build 後に `.hutao` を自動生成しました。旧 TestPlugin も application を ProjectReference し、[PluginMain]、AssemblyLoadContext、host internal API を使っていました。旧 README は削除 commit 6ce3721469609913121c955c0115a01bde94dca5 の親 commit にあります。安全な native hot reload は提供していませんでした。

| 旧 | 新 |
|---|---|
| SDK 1.0.0 build-only package | SDK 2.0 の実 C# facade NuGet + projection NuGet |
| [PluginMain] | HutaoPluginCreate export + `PluginExport.Create<T>` |
| application ProjectReference | 削除。SDK、projection、対応する WinAppSDK を参照 |
| Build が managed DLL を作成 | PublishAot/NativeLib=Shared が native DLL を作成 |
| GenerateHutaoPlugin / HutaoPluginOutputPath | Publish 後に明示 staging と PluginPack |
| 旧 PluginScopedPage / host ViewModel | 実 UIElement を返し、host PluginHostPage が visual tree を管理 |
| Embedded .hxaml + runtime reflection | manifest 宣言 .xaml + LoadXaml、event、AOT-generated Binding |
| 旧 settings API | OnLoad で int/bool/string を登録し `PluginSetting<T>`。同じ path で同名/同型 setting を維持 |
| inject/ | gameLibraries + game-libraries capability を明示し旧 Island extension を復元。実 game 検証待ち |
| Harmony patch | 汎用代替なし。公開 contribution interface を使い、不足 business extension は個別設計 |
| ALC unload | 論理 disable。native module は process 終了まで resident |

旧 package を uninstall（setting/data は削除しない）し、同じ ID で SDK2 package を build し直して、再度 trust します。setting 名/type は変えないでください。manifest schemaVersion や DLL filename を変えて upgrade を偽装しないでください。migration 完了は実 package、四つの組み合わせ、production application regression の証拠で判断します。

### PRI-only package verification（maintainer）

SDK root で `pwsh -File .\build\Test-Packaging.ps1 -Package .\artifacts\TestPlugin.Native.hutao` を実行します。有効 package は通り、manifest を同期変更した missing PRI と standalone XBF の二つの negative case を拒否するはずです。これは package rule のみを検証します。embedded data は実際の WinUI 実行と makepri dump で確認してください。XAML ガイド参照。

### Production host compiled integration verification（E22）

2026-11-27 の利用者 log（package SHA256 `585dd2390d3d29a887caf2ffffde072d620b0c9764f9e8c16b96fd9dfae030dc`）: TestPlugin.Native、compiled、`[PluginPRI] Last embedded resource: Files/TestPlugin.Native/PluginPage.xbf`、`Generated InitializeComponent returned`、`Compiled C++ XAML click` 二回、worker callback、async round trip、Exercise ABI 完了。これらは Pass（host publish mode は不明）ですが、x:Bind 表示値、JIT/AOT matrix、production application の Pass を意味しません。

production integration commit c95e27c: まず plugin なしで production app Debug|x64 を Rebuild し、既存 SettingsCard、DevWinUI theme、window、navigation、resource/custom control を確認。次に既に成功した TestPlugin.Native.hutao を install/enable し、navigation を押して page/event/command、disable/re-enable、restart 後の自動 load を検証します。さらに通常版と Native AOT publish、高い version への staged update/rollback も確認します。VS Output に `[PluginPRI] EmbeddedData: Files/TestPlugin.Native/PluginPage.xbf` が出るはずです。生成 provider type 名、IXamlMetadataProvider marshaling、App initialization が失敗した場合、最初の compile error/exception を記録し、source integration のみで Pass にしないでください。新しい production host 検証はすべて NotRun です。
