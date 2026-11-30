# SDK 2.0 Engineering Notes

この文書は 2026-11-26〜27 の aot/plugin branch 開発で発生した error、修正、再現方法、未検証リスクを記録します。先に[Architecture](PluginSDK2-Architecture.md) と [Getting Started](PluginSDK2-GettingStarted.md) を読んでください。過去に失敗した方法も記載しますが、**現在の推奨設定ではありません**。テスト状態は記載した commit/環境に対するものです。Pass は実際の報告あり、Fail は実際の失敗、NotRun は後続実測なしを示します。一部の元 log は repository に完全保存されていません。確認できた error のみ記載し、HRESULT、output、test result は作りません。旧版の成功は現在の HEAD の検証に代わりません。

## 1. Toolchain、MIDL、projection 生成

### E01: WinMD reference が不足、または version 混在

初期 script は WinAppSDK WinMD file の手動指定を要求しました。WinUI metadata directory だけでは参照先の全 type が定義される保証はありません。WinMD は Windows Runtime metadata であり、CsWinRT が生成する managed DLL ではありません。Microsoft.UI.Xaml.winmd の type は Composition、Dispatching、Input、InteractiveExperiences なども参照します。MIDL、cppwinrt、cswinrt は同一の restore 済み dependency を使う必要があります。

修正履歴: [9f9d842](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/9f9d842728904fd32b13de568a1ac5b638881028) は file/directory を受け入れるよう変更。[3b143fe](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/3b143fe921f0c8ac3f949346aba8ec505eeff88f) は生成処理を VS/MSBuild に接続。[0d8a64d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/0d8a64d3d2679cb7661c273a698c151cfc0b4a9e) は version directory と WebView2 WinMD を処理します。

現在の実装: Projection.csproj の GenerateHutaoContracts は ResolvePackageAssets に依存し、CsWinRTGenerateProjection 前に `build/Generate-Contracts.ps1` を実行します。script は NuGet cache 全体を列挙せず、project の `obj/project.assets.json` にある libraries/packageFolders から実際の restore version を読みます。同じ component の同名 WinMD は TargetPlatformVersion 以下の最高 version metadata を選び、なければ unversioned item を使います。同名重複 file は拒否し、`artifacts/references` にコピーします。MIDL は Windows SDK UnionMetadata/Windows.winmd とこれら reference から一つの Contracts.winmd を生成します。C++ solution build dependency により projection project が先に build されます。同じ artifacts directory を書き込む独立 solution build を並行実行しないでください。

検証: 実際の Debug x64 build log で dependency 列挙、MIDL の IDL 処理、C#/C++ projection 生成を確認。旧設定の build は成功しました。初期の missing type error 原文は残っていないため、推測を具体的 error として記載しません。現 branch の rebuild は NotRun。

### E02: MSBuild から MIDL 用 C preprocessor が見つからない

MIDL は IDL 処理に C/C++ preprocessor `cl.exe` を呼びます。C# MSBuild Exec の PATH に VS C++ tool が含まれるとは限らないため、通常の VS/dotnet publish build が Native Tools shell 内で動いているとは仮定できません。

[0d8a64d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/0d8a64d3d2679cb7661c273a698c151cfc0b4a9e) は Find-MsvcCompiler を追加します。VSInstallDir/VSINSTALLDIR、該当する場合 VCToolsInstallDir、次に vswhere と PATH を確認します。VS edition/MSVC minor を固定せず Microsoft.VCToolsVersion.default.txt を読みます。`cl.exe` directory は検出後、script process のみ PATH に追加します。VSInstallDir 末尾の dot は、閉じ quote 前の末尾 backslash が argument parsing に影響するのを防ぎます。

実 log は VS 18、MSVC 14.52.37025 Hostx64/x64/cl.exe、Windows SDK 10.0.28000.0 を特定しました。Project TargetPlatformVersion 10.0.26100.0 は tool 用 SDK version と別概念です。その後 MIDL は成功しましたが、現在の script は再実行されていません。

### E03: PowerShell metadata parser の破損

[b8c9ea0](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/b8c9ea0cdfd5ded9ac64538b03d2c207fa306aed) は初期 Build-Prototype.ps1 の切れた regex と重複/破損した resolver block を修正しました。この種の error は script parse/実行層にあり、MIDL ABI definition の誤りを意味しません。自動 text replace を review する際は PowerShell の `$Matches`、regex、quote を特に確認します。変更後は最初に script を parse し、その後実行してください。現在の script は `build/Generate-Contracts.ps1` で、旧名は履歴参照用です。

### E04: MSB3073 / Get-FileHash により Publish 失敗

実際の error: Projection.csproj の Exec が `powershell.exe -NoProfile ... Generate-Contracts.ps1` を呼び、exit 1。MSBuild は MSB3073 と表示しました。terminal logger を無効化すると MIDL は metadata を処理済みで、その後 Windows PowerShell が Get-FileHash は認識できる cmdlet ではないと報告しました。

原因は Native AOT compile でも NU1507 でもなく、この環境で不要な diagnostic hash command が利用できず、ErrorActionPreference=Stop によって generation target 全体が失敗したことです。[cc13755](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/cc13755c3696a16e6425aefafc08de6d05a3432c) は contract 生成末尾の hash 表示を削除しました。PluginPackage の整合性検証は無効化していません。その後 Projection、SDK、TestPlugin.Aot Release Publish 成功の報告があり、CsWinRT1028/1034、NU1507 warning は残りました。その歴史的 publish は Pass、現在の publish は NotRun。

SDK root での再現/診断:

```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```

MSB3073 は外部 command failure の wrapper error です。直前の最初の具体的 exception を探します。TFM/SDK package version を闇雲に変更したり target を無効化しないでください。Build-Sdk.ps1 の配布末尾では PowerShell 7 で file SHA256 を出力します。契約生成の Windows PowerShell 5.1 経路とは異なるため、別々に検証します。

### E05: NU1507 と CsWinRT1028

NU1507 は Central Package Management の複数 source warning で、packageSourceMapping を提案します。今回の Publish failure の根因ではありません。実際の feed を map し、warning 解消のために互換性のない WinAppSDK へ変更しないでください。

CsWinRT1028 は WinRT ABI を越える実装型に partial を付け、AOT optimizer が wrapper metadata を生成できるようにする警告です。過去の warning は IDisposable を実装する PluginContext、RegistrationHandle wrapper などに関係し、後続 source で partial になりました。すべての通常 CLR object を WinRT object にする必要はありません。実 ABI path を調べ、全面的な NoWarn を設定しないでください。現在の warning 一覧は新しい build で確認します。

## 2. C++/WinRT: header、module、生成 code

### E06: C3779、C2039/C2059、C3536

実 Debug build error: C3779 は Button::Click の auto return type を定義が見える前に使用。C2039/C2059 は TestPlugin 実装型に対応する `as` member がない/ template syntax の解析失敗。C3536 は前の expression compile failure に続き action が未初期化となったものです。

C++/WinRT で Button は ButtonBase を継承し、Click consumer implementation は Controls.Primitives projection にあります。Controls だけ include しても method definition が見えるとは限りません。従来 header mode は `<winrt/Microsoft.UI.Xaml.Controls.Primitives.h>` を追加し、module mode は対応 module を import します。Win32 `GetCurrentTime` macro は Timeline projection method と衝突する可能性があるため projection 前に undef します。

`struct TestPlugin : implements<...>` における `this` は implementation object の pointer であり、projection interface ではありません。`auto self = get_strong();` で reference を保持する com_ptr を取得し、`self.as<IPluginViewFactory>()` / `self.as<IPluginCommand>()` / `lifetime.as<IPluginAction>()` で QI します。implementation::T* を interface に reinterpret_cast しないでください。coroutine の suspend をまたぐ際は get_strong() を保持し object の早期破棄を防ぎます。

修正: [402d640](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/402d640221db13282e75f4d004a0aa2d3d360a7d)。後続の実 Debug build は成功。新しい CoreView の Release build は NotRun。

### E07: C2872 TestPlugin ambiguity と C++23 module

通常 DLL から WinUI runtime component template に変更後、IDL/XAML projection が `winrt::TestPlugin` namespace を生成しました。global `struct TestPlugin` が `using namespace winrt` で import された同名 namespace と衝突し C2872 となりました。module が class 名を変えたわけではありません。

修正 [e46c420](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e46c420a67ca8c0440ab317fcad46b85a5cf63dd) で実装名を TestPluginImpl にし export template で使用。Page は完全名 `winrt::TestPlugin::Native::implementation::PluginPage` を使います。

Project は CppWinRTBuildModule、BuildStlModules、C++23 を有効にし、従来 PCH を無効にします。XamlWorkaround.h は Win32/COM textual header と projection module の境界を作ります。XamlGeneratedWorkaround.h は XAML compiler が textual include を出す translation unit の互換境界です。MSBuild target InjectModuleImportsIntoXamlGenerated は ComputeXamlGeneratedCompileInputs 後に XamlTypeInfo.g、XamlTypeInfo.Impl.g、XamlMetaDataProvider、XamlLibMetadataProvider.g に ForcedIncludeFiles を設定します。同一 translation unit で textual/module projection を二重使用しないためです。生成 `.g.cpp` を直接編集しないでください。

HutaoPlugin.hpp は WINRT_IMPORT_MODULE に応じて import/include を選びます。`instance.template as<IInspectable>()` では instance 型が T に依存します。`template` は C++ disambiguation keyword で、`as` が小なり記号でなく member template であると compiler に伝えます。

実際のユーザー log: Debug x64 solution で 6 succeeded、0 failed、2 up-to-date。生成 XAML translation unit と DLL link に成功しました。その時点の compile は Pass ですが、runtime や現在の Release 成功を意味しません。参考: [OpenNet XamlWorkaround.h](https://github.com/hoshiizumiya/OpenNet/blob/master/OpenNet/XamlWorkaround.h)、[CppWinRTModulesWinUI3Example](https://github.com/YexuanXiao/CppWinRTModulesWinUI3Example/commit/43a095f8e512252aeb7559577194b482624ea8ac)。通常の第三者 C++ template は引き続き header を使い、module は不要です。

## 3. Native DLL、ABI、lifecycle

### E08: Build output は Native AOT DLL ではない

C# TestPlugin.Aot の通常 Build は managed input を生成します。project に PublishAot=true があっても native publish 完了を意味しません。NativeLib=Shared、win-x64、`dotnet publish` が必要です。native PE、CorHeader 不在、HutaoPluginCreate export を確認してください。C++ Link は直接 native DLL を生成します。

Pack-Samples.ps1 は managed publish directory と native C++ configuration directory を分離し、staging を明示し、plugin DLL と必要 resource のみを package 化します。PluginPack は PE Machine、DLL flag、CorHeader を検証しますが、export、dependency、runtime compatibility は証明しません。Developer PowerShell で:

```powershell
dumpbin /headers .\artifacts\aot-plugin\TestPlugin.Aot.dll
dumpbin /exports .\artifacts\aot-plugin\TestPlugin.Aot.dll
dumpbin /dependents .\artifacts\aot-plugin\TestPlugin.Aot.dll
```

過去には publish/package 成功報告あり。現在の三 package 生成と negative fixture は NotRun。

### E09: C ABI、COM reference、Native AOT residency

entry point は Cdecl `HutaoPluginCreate(uint32_t abiMajor, IInspectable** result)` に統一し HRESULT を返します。result=null で初期化し、ABI major 不一致は拒否します。WinRT interface 自体は規定の vtable calling convention を使い、export の Cdecl を全 COM method に適用してはいけません。NativePluginLoader は export を取得し、PluginAbi.Import が IHutaoPlugin IID に query し、元の owned reference を release します。C# PluginExport はこの module の ComWrappers を初期化して PluginAdapter を包みます。C++ detach_abi は caller に owned reference 一つを渡します。managed object address をコピーしたり、host/plugin で別 IID を生成したりしないでください。

NativePluginLoader は HMODULE を cache し FreeLibrary を呼びません。PluginResidency は ID/path/version/hash で制限し、失敗 session を quarantine します。論理 Disable は registration revoke、view close、追跡 async operation の完了待ちを行いますが、物理 unload ではありません。AOT DLL は unload できず、WinUI も metadata/object を cache する可能性があるため任意の最適化ではありません。reference count stress、failure path、多 plugin residency の実テストは NotRun。[.NET Native AOT libraries](https://learn.microsoft.com/dotnet/core/deploying/native-aot/libraries)を参照。

## 4. Compiled XAML: Page を構築できても resource load 成功とは限らない

### E10: 外部 UserControl/Page の ms-appx resource path

利用者は[microsoft-ui-xaml#6299](https://github.com/microsoft/microsoft-ui-xaml/issues/6299)を参照しました。app package/directory 外から UserControl を読み込むと InitializeComponent が XamlParseException、`ms-appx:///Plugin/PluginUserControl.xaml` の Cannot locate resource を throw します。最初に Page に変更しました（[49c73db](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/49c73db0d1663fbe059a4cd6a37768643a7c8f67)）が、実 plugin は `ms-appx:///TestPlugin.Native/PluginPage.xaml` の Cannot locate resource を引き続き報告しました。

原因は Page/UserControl 継承差ではなく resource resolution boundary です。compiler 生成 InitializeComponent は host package 相対 URI を使い、plugin DLL は外部 workspace に展開されます。LoadLibrary はその directory を host application resource root にしません。XBF は compile 後 binary XAML、PRI は resource index です。WinMD/metadata provider は type 情報を与えますが、URI が正しい XBF を見つけるようにはしません。

### E11: make_self は InitializeComponent を自動呼び出す。遅延 load は明示実装が必要

呼び出しの流れ: `make_self<implementation::PluginPage>()` は構築後に parameterless InitializeComponent がアクセス可能かを確認し、呼び出します。この時点では plugin context が Page に渡されていません。default constructor だけでは自動呼び出しを防げません。最初の修正 [153d43f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/153d43f5ac8a82636820009520bfed1c7934dbc7) は private using で base loader を隠しました。次に [aefd31d](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/aefd31d147c3fbef9129ee9c0e1dbb34bf0d46e5) が明示的な空 InitializeComponent hook に変更し breakpoint 前後の log を追加しました。

```cpp
void PluginPage::InitializeComponent()
{
    // plugin context がまだないため、生成 host-relative resource load を行わない。
}
```

構築後 InitializePluginView(context) は検証済み PackageDirectory を使い、path separator 変換と segment ごとの URI escape を行い、`ms-appx:///C:/.../views/PluginPage.xaml`（実際には deploy 済み XBF）を組み立て、`_contentLoaded` を設定し `Application::LoadComponent(*this, uri, ComponentResourceLocation::Application)` を呼びます。生成 Connect/GetBindingConnector は維持し、x:Bind、named element、Click code-behind を動かします。load 失敗後に部分初期化 object を再利用しないでください。

旧 Debug harness には Page load/display 成功報告があります。相対 URI は失敗確認済みです。完全な元 log は残っていないため、x:Bind/theme/template、複数 instance、URI、MSIX の全ケースが Pass と主張しないでください。再現時は InitializeComponent deferred、make_self returned、LoadComponent URI、LoadComponent returned successfully を確認し、実際に button を押します。現在の標準 template と Release/AOT は NotRun。

### E12: XAML metadata provider と control resource 初期化

NativePluginLoader.GetMetadataProvider は map 済み DLL の DllGetActivationFactory から runtimeclass factory を取得し、ActivateInstance、QI IXamlMetadataProvider を行い、一時 original reference を解放します。metadata provider は XAML type/member を解決し、resource path 問題とは区別します。

旧 code-based PrototypeApp は IXamlMetadataProvider を独自実装し、最初は plugin provider だけを列挙したため標準 WinUI controls provider と XamlControlsResources 初期化が不足しました。[2d05b8f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/2d05b8ff2b0d2668ccfd4e39fba239660cd89ffb) で platform metadata と control resource が追加され、後に標準 template が手書き startup を置き換えました（E15）。

App.xaml.cs は現在、生成 AddOtherProvider で外部 provider を登録しますが実験扱いです。provider は常駐し、同名/別 path conflict は拒否します。生成 API の利用可否、schema cache、複数 component resource は Windows 実測が必要です。private global resource hook や host install directory への injection はしません。production app は compiled mode を拒否します。

## 5. C# Native AOT: dynamic projection、Binding、async

### E13: CsWinRT1034 / runtime type cast

XamlReader.Load は Object/projection object を返し、FindName が返す具体 runtimeclass が AOT static analysis で使われたと認識されない場合があります。過去の Publish で CsWinRT1034 が出て、runtime view creation でも cast 問題がありました。JIT はより多くの type を動的解決できますが、JIT 成功は AOT 成功を示しません。

[153d43f](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/153d43f5ac8a82636820009520bfed1c7934dbc7) は host ParseXaml に DynamicWindowsRuntimeCast(typeof(UIElement)、plugin CreateViewCore に実 target である StackPanel/Button/TextBlock/TextBox 等を付与します。`as` と具体的な exception message で失敗 element を特定します。この attribute は必要な runtime cast type を CsWinRT generator に伝えるもので、任意 CLR cast の代替ではなく、欠けた XAML file も解決しません。

旧 Debug には C# UI load の報告がありますが、現在の四組は NotRun。新 SampleViewModel は GeneratedBindableCustomProperty、partial、INotifyPropertyChanged を使い、SampleCommand は ICommand を実装します。BindingPage.hxaml は実 Binding、TwoWay、UpdateSourceTrigger による独立 runtime 間 CCW を検証します。これは検証例であり、一般的な AOT Binding support が確認済みという意味ではありません。event-based view と Binding view を別々にテストしてください。

### E14: Expected UI STA — UI thread に入っても await 後に UI thread とは限らない

実際の現象: C# AOT Exercise ABI の async chain で Expected UI STA が発生しました。host DispatcherQueue は native Windows thread に属しますが、host .NET と plugin Native AOT の `SynchronizationContext.Current` は別 runtime の managed state です。host 側に context を設定しても、plugin が同じ OS UI thread に入った時に plugin 側 Current が設定されるとは限りません。

初回 ABI callback だけ DispatcherQueueSynchronizationContext を設定しても連続 await は保証されません。Post callback が native dispatcher から plugin に戻る際、plugin 側 Current を再設定する必要があります。そうしないと次の await が null を捕捉し、ThreadPool continuation で context にアクセスする場合があります。

[6b7d0d7](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/6b7d0d7ab147f482c199814c550c8aa6e32c45e3) は HutaoPlugin.cs UiCall に PluginUiSynchronizationContext を実装しました。各 Post は queue.TryEnqueue を通し、callback 内で RunWithContext(this, ...) を行い finally で以前の context を戻します。Send は同期 cross-thread dispatch を拒否します。SDK adapter は lifecycle、view factory、command、action を包みます。外部 WinUI event は PluginContext.RunOnUiAsync を使います。これは呼び出し元が既に UI にいる前提で、worker→UI 切替 API ではありません。worker は以前 CaptureDispatcher した PluginDispatcher を使用します。

最小 regression idea:

```csharp
PluginDispatcher dispatcher = Context.CaptureDispatcher();
await Task.Yield();
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("first yield");
await Task.Yield();
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("second yield");
await counter.SetValueAsync(counter.Value + 1);
if (!dispatcher.HasThreadAccess) throw new InvalidOperationException("setting continuation");
```

さらに Task.Run 内は HasThreadAccess=false、dispatcher.InvokeAsync callback は true、元 command の await 後も true、最終 dialog 完了を検証します。CheckThread を削除したり、ConfigureAwait(false) を強制したり、UI で同期 Wait/Result を使ったり、command 全体を Task.Run に入れたりしないでください。修正後の完全な Windows async regression は NotRun であり、解決済みと証明されていません。

## 6. PrototypeHost: Debug 起動成功は Publish 起動成功を意味しない

### E15: JIT/AOT publish 起動 FailFast、PRI、通常の XAML startup 経路

旧手書き Program.cs は Application.Start を直接呼び、標準 App.xaml 生成初期化を使わず Application/Window を手動構築しました。Debug harness は動作しましたが、後に二つの standalone publish host で startup FailFast が報告されました。XAML stowed exception/fail-fast（0xC000027B / 0xC0000602）などがありましたが、これらは最終 wrapper/exit signal で、resources.pri が根因だと単独で断定できません。

[53e19ef](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/53e19efdc50d0dceedd90f16714aa7a58f31b151) は PRI publish flow 用 EnableMsixTooling（unpackaged のまま）を有効にし、OnLaunched の元 exception を `%LOCALAPPDATA%/Snap.Hutao.Plugin.SDK.Tests/startup-error.txt` に記録します。その後ユーザーが標準 template [dde7938](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/dde7938dd4c410ce945cde48768240b0db5df499) を導入。[e90a4ad](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e90a4ad83d7ab67f31f672dc22c017d1c2417cc6) は旧 logic を App.xaml/MainWindow/MainPage に移し、重複 entry、template が意図せず上書きした .NET 10/ARM64/floating package version を削除しました。その後 ResolveReferences、GenerateProjectPriFile、publish copy/validation を補完しました。

現在の PrototypeHost は WindowsPackageType=None、WindowsAppSDKSelfContained=true を使い、WinUI 自身に startup code を生成させます。plugin DLL は Windows App Runtime を再初期化しません。二つの実 publish directory の resources.pri、EXE type、WinUI dependency、XAML resource、startup log を確認します。WinDbg で stowed exception の内部 HRESULT/message を調べ、RaiseFailFastException stack だけに頼らないでください。App.OnLaunched より前に失敗した場合、startup-error.txt が作られないことがあります。

再現時は[Testing](PluginSDK2-Testing.md)に従い JitRelease と NativeAot を別々に publish して、空 host を起動後 package を読み込みます。旧 Publish は Fail、新 template の JIT/AOT は NotRun。PRI 欠落は重要な確認点ですが唯一の原因と証明されていません。

## 7. Production host、package 管理、release、未解決項目

[e90a4ad](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/e90a4ad83d7ab67f31f672dc22c017d1c2417cc6) は独立 Host project を削除し、loader/session/context/settings store/residency を production Service/Plugin に移しました。PrototypeHost は Compile Link で core source を再利用します。その後 install、navigation、setting edit、command、update、local SDK distribution を復元しました。PrototypeHost では production management transaction と main app の window/DI lifecycle は対象外です。

重要な設計と regression risk:

| 決定 | 理由と検証 |
|---|---|
| 固定 ABI と二言語 projection のみ | host CLR type に依存しない。ABI 変更には互換性テストが必要 |
| package hash と展開 allowlist | 誤 load、破損、path conflict 防止。security sandbox ではない。Test-Packaging.ps1 に negative case あり、未実行 |
| host precompiled PluginHostPage で UIElement を表示 | 未知 plugin type の Frame.Navigate を避ける。複数 plugin navigation/back/cleanup を検証 |
| module residency と論理 disable | FreeLibrary は危険。失敗、enable/disable 反復、callback、object leak を検証 |
| setting を独立 JSON file に保存 | 同 ID/同型の旧 setting 維持。background atomic write 後に cache 更新。I/O failure/shutdown race を検証 |
| update stage、restart 後に明示 apply | map 済み DLL を置換しない。新 version 成功まで backup 維持。crash/transaction 中断は fault injection が必要 |
| C++ core と compiled example を分離 | resource 実験で基本 ABI を止めない。現在は同一 DLL が manifest PluginId で処理選択 |
| v1 migration と SDK 配布 | 旧 managed DLL は load しない。setting を残して再install。NuGet は development dependency で未公開 |

### 現在の検証表（00ebfee 時点）

| Case | 過去の証拠 | 現在の HEAD |
|---|---|---|
| Debug x64 solution | 6 succeeded, 0 failed | NotRun |
| C# Native AOT Release Publish | Get-FileHash 修正後成功、warning あり | NotRun |
| C++/C# 旧 Debug harness UI | 表示成功報告あり | NotRun |
| C++ compiled 外部 Page | 相対 URI Fail、明示遅延方式は成功報告あり | NotRun / experimental |
| C# command の連続 await | Expected UI STA Fail、修正 commit 済み | NotRun |
| 旧 JIT/AOT publish host | Startup FailFast | NotRun（標準 template） |
| 四つの Release ABI 組み合わせ | 完全実測なし | NotRun |
| C# AOT Binding / TwoWay / ICommand | 新 example | NotRun |
| production app MSIX/unpackaged、update/rollback、shutdown、fault injection | source integration | NotRun |
| 外部 template、NuGet 配布、package negative、reference count/performance baseline | source/script | NotRun |

以後の記録には commit、Windows build、VS/MSVC/SDK version、configuration、host publish path、package hash、完全な最初の error、最小再現、修正 commit、検証 command/result を含めてください。build、native mapping、ABI、XAML resource、type projection、threading のどの段階かを特定してから修正を選びます。すべてを AOT のせいにしたり、Debug 成功だけで production verification を省略したりしないでください。

## 8. 追加 migration note

[cf77cd8](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/cf77cd8eaf28baf540d53282eee9f21ca36536b8) は既存 Island game extension を復元し、承認 manifest declaration、active snapshot、使用前 hash check に変更しました。任意 process-control API は追加していません。[b03b634](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/commit/b03b6349fa426ffcb30970f0c9beec3ecdf12cef) は再利用可能な PluginXaml.hpp URI helper、template Build-Plugin.ps1、C# event await 修正、package negative case を提供します。Windows 全体 regression は NotRun。v1 EmbeddedResource/XamlReader.Load、navigation 挿入、game library declaration 移行は[Migration](PluginSDK2-Migration.md)、PRI/XBF の違いと未完成の global resource integration は[XAML](PluginSDK2-Xaml.md)を参照します。

### E16: 標準 PrototypeHost の compile error CS0103: AddOtherProvider がない

AddOtherProvider は Application の public API ではなく、XAML compiler が条件付き生成する App partial member です。上流 [CSharpAppPass1.tt](https://github.com/microsoft/microsoft-ui-xaml/blob/main/src/XamlCompiler/BuildTasks/Microsoft/Xaml/XamlCompiler/CodeGenerators/CSharpAppPass1.tt#L90-L99) は `!ProjectInfo.GenerateProviderCode && !ProjectInfo.EnableTypeInfoReflection` の場合に生成します。Pass2 の `_AddOtherProvider` forwarding implementation も同じ条件です。`DoNotGenerateOtherProviders` は GenerateProviderCode=false にします。PrototypeHost project は `EnableTypeInfoReflection=false` と `XamlCodeGenerationControlFlags=DoNotGenerateOtherProviders` を明示し、App.InitializeComponent 前に AddOtherProvider を呼んで `Microsoft.UI.Xaml.XamlTypeInfo.XamlControlsXamlMetaDataProvider` を登録します。OtherProviders の自動生成を止めた後、platform control provider を戻さないと標準 App.xaml の XamlControlsResources が解決できない可能性があります。plugin provider は後から RegisterMetadataProvider で追加します。生成 file を編集せず reflection も使いません。Microsoft [#5318](https://github.com/microsoft/microsoft-ui-xaml/issues/5318)を参照。CS0103 は実際に確認済みですが、修正後の Windows Debug/Release/JIT/AOT Publish は NotRun。PrototypeHost obj/bin を clean して build し直し、生成 App.g.i.cs の AddOtherProvider declaration、XamlTypeInfo.g.cs の `_AddOtherProvider` implementation、空 host 起動、外部 Page load を確認します。この修正は PRI resource mapping 統合の証明ではありません。

### E17: C++ Core が誤って compiled Page に入る

log で Core が Creating Page / LoadComponent URI を実行しており、compiled 専用 code に runtime が入ったことが分かりました。以前は二 package が TestPlugin.Native.dll を共有し、PluginId で factory を選択していました。古い DLL、誤 package、混合 build configuration が原因候補ですが、breakpoint/hash で根因は証明されていません。後にユーザーが Core 正常を確認しました。sample coupling 解消のため `d8979f7` で別 project/DLL 化、`cb53dcb` で samples/CppCore と samples/CppCompiled に分割、`f7bbe39` で標準 `.xaml` と旧 `.hxaml` input compatibility を追加しました。PrototypeHost sample button は bare DLL fallback をやめ、package ID/mode/entry/hash/viewId を記録します。Pack-Samples は build configuration を明示必須とし、Build-Samples は build/package を行います。検証済みの外部 Page/XBF URI mechanism は変更せず、production host で compiled mode を有効にもしていません。分割後の positive 6組と通常 IL DLL test は NotRun。旧 Debug Core 成功は新 project compile の検証になりません。

### E18: .hxaml compatibility と bare DLL の追加 precheck を削除

SDK 2.0 は backward compatibility を要求しません。LoadXaml は `.xaml` のみ受け入れ、検証済み manifest path check を維持します。package size category も `.xaml` のみ扱います。通常 C# IL DLL の JIT/AOT PrototypeHost での実挙動確認のため、f7bbe39 が追加した bare DLL/shared loader PE precheck（ValidateNativeEntry）を取り消しました。production `.hutao` の native PE/CorHeader check と trust confirmation は維持します。bare DLL は LoadLibraryExW に直接入り、mapping 成功後に HutaoPluginCreate export を探します。Windows 実 error code は NotRun。通常 C# plugin support の追加ではありません。

### E19: 標準 .xaml 移行後に C# AOT LoadXaml が拒否

2026-11-27 の実 log では C# OnInstall/OnLoad 完了後、CreateViewCore から LoadXaml を呼ぶと拡張子または検証済み file list check で UnauthorizedAccessException が発生し、XamlReader は呼ばれませんでした。現在の source と Pack-Samples は `views/PluginPage.xaml` を使用します。実 request/manifest を使い旧 DLL/package、resource manifest のない bare DLL path と切り分けます。二つの check は分割され、path、plugin ID、宣言 XAML を記録します。Build-Samples は旧 C# publish output/package を clean し、publish output を明示して CSharpAot のみ再build できます。共通 NativePluginLoader は CsWin32 P/Invoke を使い、production app と PrototypeHost が同じ必要な Win32 call を生成します。ABI、residency、search flag、bare DLL 診断 path は変更しません。修正後 Windows 検証 NotRun。

### E20: 通常 C# IL DLL の実 load 結果と VS-first workflow

JIT/AOT host の両方で `managed-fixture/TestPlugin.Aot.dll` を load できないとユーザーが報告しました。AOT log は EntryPointNotFoundException: HutaoPluginCreate / Win32 127 を明記します。LoadLibraryExW の mapping は成功しましたが、通常 Build の UnmanagedCallersOnly は metadata にすぎず、Native AOT Publish が native export を生成します。managed plugin loader は追加されていません。既存 `.hutao` PE validation と bare DLL diagnostic behavior は維持します。

日常 flow を簡素化: Build-Samples.ps1 を削除。VS Build Solution が contract と C++ DLL を自動生成し、C# は VS NativeAot Publish profile を使用。三 sample は必要に応じ Pack-Samples、外部二 template は Pack-Plugin のみ（build なし）、C# template に Publish profile を追加。Generate-Contracts は内部で引き続き自動実行。distribution/negative-case script は日常作業用ではありません。plugin compiled XAML は引き続き物理 XBF に依存し、PRI-only は未検証だったため、成功済み外部 URI 方式は変更しませんでした。新 VS flow の Windows 検証 NotRun。

### E21: 物理 XBF から PRI 埋め込み resource へ

旧 absolute URI 方式は Page を読み込めましたが XBF を重複 deploy し、custom URI が必要でした。`43dd0ce` は標準生成 InitializeComponent、DisableEmbeddedXbf=false、component PRI packaging、PrototypeHost ResourceManagerRequested + ResourceNotFound routing に移行しました。上流 MRT ResourceMap.cpp は TryGetValueWithContext failure でも ResourceNotFound が発生することを示します。WinUI ModernResourceProvider.cpp は Files/ path を検索し、MRTResource.cpp は EmbeddedData を読み込みます。独立 ResourceManager/Context を使い qualifier をコピーします。host PRI の改変、sealed ResourceMap 実装、private hook はしません。同名 PRI 必須と standalone XBF 拒否を package に追加し、negative case と実 hit log も追加。ResourceMap.TryGetSubtree は callback を通らず、x:Uid と完全な qualifier behavior は未検証です。旧 Debug Pass は PRI-only Pass ではありません。新 path は当時 NotRun。production host は引き続き compiled を拒否し、C# compiled は未実装。

### E22: PRI-only C++ の実測成功と production host integration

2026-11-27 のユーザー報告: TestPlugin.Native.hutao（SHA256 `585dd2390d3d29a887caf2ffffde072d620b0c9764f9e8c16b96fd9dfae030dc`）で Generated InitializeComponent returned、Last embedded resource が Files/TestPlugin.Native/PluginPage.xbf、Click 二回、worker UI callback、async round trip、Exercise ABI 完了。PRI-only 項目は Pass、host publish mode は不明です。commit c95e27c は PluginPriResources を production Service/Plugin に移し、PrototypeHost Compile Link から再利用。production App は GeneratedConstructor の PreConstruct 段階で ResourceManagerRequested に subscribe し、App.PluginXaml.cs は IXamlMetadataProvider を明示実装して生成 provider の依存検索を再利用し plugin provider 検索を追加します。DoNotGenerateOtherProviders を使わず、第三者 control provider list も hard-code しません。上流 CSharpTypeInfoPass2.tt では単独 XamlMetaDataProvider が pass1/pass2 両方で生成され、App の public forwarding method は pass2 のみで生成されます。そのため明示 interface forward は単独生成 provider を使います。XamlProjectName は元 project 名の sanitize 結果 Snap_Hutao_Remastered に固定。enable/startup/update の compiled gate を削除しました。新 production compile/runtime は NotRun。C# compiled が未実装なので loose/IPluginUi は維持します。E16/E21 は当時の記録です。以降は本項目と現行 API/XAML guide を基準にしてください。

## C# First の追加 architecture decision

新しい business contract は CsWinRT 2.3.1 C# Authoring → WinMD → unified consumer projection を使います。検証済み core ABI を維持し、WinRT 型規則に合わない main application 全体の public API と generator stage dependency conflict を避けます。[Authoring architecture/verification](PluginSDK2-Authoring.md)を参照。SourceGeneration PR #2 は XAML/AOT analysis と source generation 用で、WinMD authoring の代替ではありません。現在の Windows 実測 NotRun。

## E16: CsWinRT 2.3.1 Authoring + WinMDOnly で WinRT.Module が欠落

実 Windows build（production app Debug / win-x64 / PublishAot=true）が Services.Authoring project で `ExportsType.g.cs(16,20): error CS0234: The type or namespace name 'Module' does not exist in the namespace 'WinRT'` を報告しました。local SourceGeneration test package の生成と restore は成功済み。error は Authoring compile 中に起き、main project/Native AOT native compile は未開始でした。

[Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L183-L190) は WinMDOnly mode で GenerateSources を skip しますが、[Execute](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L539-L551) は CsWinRTComponent=true の場合 ExportsType.g.cs を生成し、`global::WinRT.Module.GetActivationFactory` を呼びます。その Module は通常 `cswinrt.exe -component` が生成します。修正は CsWinRTGenerateWinMDOnly と CompilerVisibleProperty を削除し、完全な Authoring を残したうえで ReferenceOutputAssembly=false の build dependency から WinMD のみを使うことです。Module を手書きしたり、dependency を upgrade したり、AOT diagnostic を無効化したりしないでください。元 failure は観測済み、修正後 Windows build は NotRun。
