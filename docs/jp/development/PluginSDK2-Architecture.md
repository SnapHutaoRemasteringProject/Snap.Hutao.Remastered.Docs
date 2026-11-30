# SDK 2.0 アーキテクチャと開発モデル

## 1. プラグインとは

Snap Hutao のプラグインは、ホストプロセスに読み込まれる x64 ネイティブ DLL です。独立した WinUI Application でも、reflection で読み込む C# class library でもありません。C++ と C# Native AOT（Ahead-of-Time、機械語への事前コンパイル）のどちらでも DLL を生成できます。ホストが認識するのは公開 WinRT ABI（Application Binary Interface、呼び出し規約と interface の配置）のみで、プラグインの C++ 実装型や C# CLR 型は認識しません。プラグインとホストは Windows のネイティブ WinUI オブジェクト、UI thread、プロセス権限を共有しますが、独立した Native AOT module は managed runtime の状態を共有しません。

```mermaid
flowchart TD
    IDL["HutaoPlugin.idl: core lifecycle contract"] --> MIDL["MIDL compiler"]
    MIDL --> WM["Contracts.winmd"]
    AUTH["C# business interfaces: contracts/Services"] --> AW["CsWinRT Authoring → Services.winmd"]
    WM --> CPP["C++/WinRT projection"]
    AW --> CPP
    AW --> CS
    WM --> CS["CsWinRT C# projection"]
    CS --> SDK["C# SDK facade"]
    CPP --> CP["C++ plugin Link"]
    SDK --> AP["C# plugin Native AOT Publish"]
    CP --> DLL["Native x64 DLL"]
    AP --> DLL
    DLL --> PACK["PluginPack: DLL + resources + manifest"]
    PACK --> ZIP[".hutao"]
    ZIP --> HOST["Snap Hutao / PrototypeHost"]
    HOST --> ABI["HutaoPluginCreate → IHutaoPlugin"]
    CS --> HOST
```

図中の矢印は build artifact または利用関係を示します。ホストが実行時に MIDL、NuGet、その他の build tool を起動するという意味ではありません。

新しい business API は **C# First** で作ります。CsWinRT Authoring が C# interface から Services.winmd を生成し、core Contracts.winmd と一緒に consumer 向け projection を生成します。プラグインは GetService 経由で実際のホスト service にアクセスします。最初の service は game path の検索です。[Authoring の設計・開発・共同検証](PluginSDK2-Authoring.md)を参照してください。現時点で core IDL は移行しません。

## 2. SDK 配布と Visual Studio project template

C# プラグインのコンパイルでは、`HutaoPlugin`、`PluginContext`、`IPluginContext` などを compiler が認識できる必要があります。C# projection と開発 helper は NuGet package として配布するため、plugin author は PackageReference で参照できます。Snap Hutao application をコンパイルしたり参照したりする必要はありません。Native AOT は plugin の managed code を plugin 自身の native DLL にコンパイルします。.hutao のインストールと実行時に NuGet client、SDK nupkg、host source、追加の managed SDK DLL は不要です。NuGet は配布と依存解決の仕組みであり、plugin runtime や hot-reload 機能ではありません。

| Component | 内容 | 利用者 |
|---|---|---|
| Snap.Hutao.Plugin.Projection.nupkg | CsWinRT が生成した interface projection と PluginAbi marshaling helper | C# SDK。host source は同じ projection project から同等コードを取得 |
| Snap.Hutao.Plugin.SDK.nupkg | C# SDK と projection dependency、`tools/VisualStudio/` template、`tools/native/` の native contract/header | C# project が参照。C# と C++ の author が VS template を取得可能 |
| native/include + native/metadata | HutaoPlugin.hpp、C ABI header、WinMD、IDL | C++ plugin author。C++ は上記 C# package に依存しない |
| PluginPack.exe | ZIP 生成、file hash、manifest、PE 検証 | 両言語の developer |
| PrototypeHost.exe | 実際の plugin DLL を実行・表示・debug | 両言語の developer。任意 |
| .hutao | Native DLL、plugin resource、manifest | 最終利用者 |

SDK facade は WinRT ABI を変更しません。たとえば C# `Context.Settings.Register("Counter", 0, "Counter")` は公開 `IPluginSettings.RegisterInt32` を呼び、実装はホストが行います。NuGet package 自身がホスト設定を保存するわけではありません。`PluginExport.Create<T>` は author の通常の C# class を IHutaoPlugin 実装 WinRT object として包みます。C++ author は C# facade を使わず IHutaoPlugin を直接実装できます。

開発方式は三つあります。repository 内の例は ProjectReference、外部 project は local/public NuGet feed を推奨します。二つの projection/SDK managed DLL を手動参照し、対応する依存関係と AOT analyzer をすべて管理する方法もありますが、推奨しません。pack 可能な project を二つ維持する価値はありますが、NuGet.org への公開は ABI や plugin install の前提条件ではありません。Build-Sdk.ps1 は現在 local 配布物だけを作り、公開も repository 外での検証も済んでいません。同名の旧 v1 NuGet 1.0.0 は build-only package で、主に MSBuild target による自動 packaging を行います。v2 と混在させないでください。

### Visual Studio で plugin project を作成

`Build-Sdk.ps1` で配布物を生成したら、`nuget/` の `Snap.Hutao.Plugin.SDK.<version>.nupkg` を開きます。`tools/VisualStudio/` に三つの project template ZIP があります。

| Template ZIP | 作成される project |
|---|---|
| `Snap.Hutao.Plugin.CSharp.zip` | C# Native AOT。対応 SDK NuGet version を参照し、compiled XAML と同名 component PRI を使用 |
| `Snap.Hutao.Plugin.Cpp.zip` | 従来型 C++/WinRT。`#include` で生成 header を使用 |
| `Snap.Hutao.Plugin.CppModules.zip` | C++/WinRT 3.0 named module。`import` で生成 module を使用 |

必要な ZIP を変更せず Visual Studio の user project-template directory にコピーし、VS を再起動して Create a new project で **Snap Hutao Plugin** を検索します。VSIX（Visual Studio extension）は不要です。C++ template は同じ WinMD interface contract を使い、`CppWinRTBuildModule` によって projection 方式を選択します。build、import、package 手順の詳細は[SDK で最初の plugin を作成](PluginSDK2-GettingStarted.md)を参照してください。

## 3. Runtime 呼び出しの流れ

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host
    participant D as Native plugin DLL
    participant A as Host IPluginContext
    U->>H: .hutao を install/enable、SHA256 を確認
    H->>H: Verify / ExtractApproved
    H->>D: LoadLibraryExW + GetExport
    H->>D: HutaoPluginCreate(1, result)
    D-->>H: IInspectable (owned reference 1つ)
    H->>D: QueryInterface(IHutaoPlugin)
    H->>D: OnLoad(context)
    D->>A: Register setting / Log
    H->>D: OnInstall (初回)
    H->>D: OnEnable
    D->>A: RegisterView / RegisterNavigationItem / RegisterCommand
    H->>H: contribution を検証して Active を commit
    U->>H: plugin navigation をクリック
    H->>D: IPluginViewFactory.CreateView
    D-->>H: IPluginView.Element
    H->>H: PluginHostPage.ContentControl が view を表示
    U->>H: disable または uninstall
    H->>D: OnClosing / OnDisable (uninstall 時 OnUninstall)
    H->>H: contribution を revoke。DLL はプロセス常駐
```

- IInspectable は WinRT object の基底 interface です。QueryInterface は IID（interface GUID）で interface を取得し、runtime reflection は使いません。HRESULT は ABI 越しの結果コードで、language projection が失敗を exception に変換します。C# の CCW（COM Callable Wrapper）と RCW（Runtime Callable Wrapper）はそれぞれ managed implementation を COM に公開し、native object を managed 側に projection します。reference は ABI の AddRef/Release 規則に従います。CLR object の address や C++ implementation pointer を境界越しに直接渡さないでください。
- IPluginContext、Settings、Contributions などはホストが作成します。プラグインは interface 経由で実際の host service を呼びます。host は自身の navigation、notification、setting system を使用し、内部 IServiceProvider を第三者に公開しません。
- UI STA は Single-Threaded Apartment です。control 操作と lifecycle callback は host UI thread で実行されます。background work は capture 済み IPluginDispatcher で UI に戻します。二つの .NET runtime が同じ OS thread にあっても SynchronizationContext.Current は共有されません。
- plugin を disable しても DLL は unload されません。Native AOT DLL は安全に FreeLibrary できません。C++ にも同じ常駐方針を適用し、稼働中の COM vtable、callback、XAML type、object reference が unmap 済み code を指さないようにします。build し直した DLL を置き換えるには host を再起動してください。

## 4. Source の責務と依存方向

Path は `src/` からの相対です。

| Path | 責務 |
|---|---|
| Snap.Hutao.Plugin.SDK/contracts | Core HutaoPlugin.idl、HutaoPluginAbi.h |
| Snap.Hutao.Plugin.SDK/contracts/Services | C# First business contract。Services.winmd を生成 |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection | GenerateHutaoContracts → CsWinRTGenerateProjection。PluginAbi |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK | C# facade と adapter。host は参照しない |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK.Native | C++ entry-point helper header |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging | 独立 package validation library。DLL はロードしない |
| Snap.Hutao.Plugin.SDK/tools/PluginPack | Packaging を使用する CLI |
| Snap.Hutao.Plugin.SDK/tests/PrototypeHost | 標準 WinUI App.xaml、MainWindow、MainPage。core host source をリンク |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin | Production host: NativePluginLoader、PluginResidency、PluginSession、PluginHostContext、PluginPriResources、SettingStore、PluginService、PluginPackageStore |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/UI/Xaml/View/Page | PluginPage、PluginSettingPage、PluginHostPage。管理、setting 編集、view 表示 |

PrototypeHost は loader、residency、session、context、setting store の source を再利用しますが、production PluginService の install/update transaction やメインアプリの navigation logic は実行しません。独立した debug/ABI regression tool であり、本番 host の代替ではありません。Template は `templates/CSharpPlugin` と `templates/CppPlugin` にあります。`samples/CSharpAot`、`samples/CppCore`、`samples/CppCompiled` は単独の回帰例で、第三者 plugin の必須 dependency ではありません。

## 5. どのように開発するか

日常作業では VS Build / Publish（C# NativeAot profile）を使い、`Pack-Samples.ps1`（repository の例）または `Pack-Plugin.ps1`（外部 template）で `.hutao` を作成します。MIDL 生成は project が自動実行します。Build-Sdk.ps1 は SDK distributor 用、Test-Packaging.ps1 は maintainer 回帰用で、plugin author に実行を求めません。

SDK source root は責務ごとに分かれています。`contracts`（IDL/ABI）、`libraries`（再利用 library）、`samples`（単独実行例）、`templates`（外部 project の起点）、`tools`（CLI）、`tests`（test host）、`build`（build script）です。CppCore と CppCompiled は別 DLL で、ID によって XBF の読み込み可否を選ぶ設計ではありません。

既存の game extension library は承認済み package の `gameLibraries` declaration を通じ、従来の Island launch service に渡します。process control 操作を plugin ABI から公開するわけではありません。旧コードとの完全な比較は[Migration](PluginSDK2-Migration.md)、XAML resource 境界と例は[XAML](PluginSDK2-Xaml.md)を参照してください。

| 目的 | 操作 |
|---|---|
| C# plugin を書く | C# Native AOT template を使い、SDK NuGet source を設定して x64 native DLL を publish |
| C++ plugin を書く | header または module template を使い、SDK WinMD/native header を指定して x64 DLL を build |
| UI を作る | code で control を作成するか、compiled XAML XBF を同名 component PRI に埋め込む。C# は template page から開始 |
| plugin を試す | staging 準備 → PluginPack pack → PrototypeHost Inspect and load → view/command 選択 |
| plugin code を変更する | test host を閉じて build/pack し直し、再起動。Disable/re-enable は lifecycle だけの検証 |
| user 向けに公開する | `.hutao` を配布。production plugin manager で source と hash を確認後にユーザーが承認 |
| host API を拡張する | 直接 internal business type を参照せず、ABI/IID、capability、threading、ownership、version、test を設計・レビュー |

C++ compiled Page は component DLL + embedded PRI を使います。PrototypeHost の初期化、Click、async ABI について成功したユーザーテスト報告があります。Production app に同じ PluginPriResources が統合され、enable/startup/update は compiled package を拒否しなくなりました。新しい production build/runtime は未検証です。App は既存 control library の XAML compiler 自動 provider discovery を保持し、IXamlMetadataProvider を明示実装して生成 provider の後に plugin provider を調べます。C# template/sample は同名 component PRI と metadata provider による compiled XAML を使用します。既存 V2 loose package は引き続き従来 ABI を使用します。コマンドは[Getting Started](PluginSDK2-GettingStarted.md)、interface は[API](PluginSDK2-API.md)、package rule は[Packages](PluginSDK2-Packages.md)、過去の問題は[Engineering Notes](PluginSDK2-EngineeringNotes.md)、検証証拠は[Testing](PluginSDK2-Testing.md)を参照してください。
