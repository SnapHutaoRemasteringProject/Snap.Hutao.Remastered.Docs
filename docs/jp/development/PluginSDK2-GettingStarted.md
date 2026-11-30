# Snap Hutao Plugin SDK 2.0: はじめに

このガイドは SDK 2.0 source とローカル preview 配布物を対象とします。環境は x64 Windows、.NET 11、Windows App SDK 2.6.6-experimental、CsWinRT 2.3.1、C++/WinRT 3.0.260818.1、Windows SDK 10.0.28000.0 です。repository の Directory.Packages.props にある実際の version を使用してください。ABI の問題を回避するために WinAppSDK を単独 upgrade したり、別 architecture に切り替えたりしないでください。`2.0.0-preview.1` はローカル build の例であり、公開 package のリリースを示すものではありません。

UI を作るだけでなく実際の Hutao business service にアクセスする場合は、[C# First Authoring と business service 呼び出し](PluginSDK2-Authoring.md)を読んでください。新しい IHutaoGamePathService は C# SDK と C++ WinMD の両方で提供されています。

## 0. 最短手順: 最初の plugin で navigation item を表示

SDK 配布物だけあればよく、アプリ全体は不要です。以下では `C:\HutaoSdk` に展開済みとします。未作成の場合は、section 2 の手順で repository から生成します。

### Visual Studio の Create a new project から plugin を作る

1. `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` を ZIP として開き、`tools/VisualStudio/` 下の必要な template ZIP を取り出します。`Snap.Hutao.Plugin.CSharp.zip` は C# Native AOT、`Snap.Hutao.Plugin.Cpp.zip` は従来型 C++/WinRT header 版、`Snap.Hutao.Plugin.CppModules.zip` は C++/WinRT 3.0 named module 版です。ZIP を変更せず Visual Studio の user project template directory にコピーします。default は `Documents/Visual Studio <version>/Templates/ProjectTemplates` です。
2. Visual Studio を再起動し、Create a new project で **Snap Hutao Plugin** を検索します。project 名は DLL filename と manifest の default ID に使用されます。ID は ASCII 英字、数字、dot、underscore、hyphen のみです。リリース前に `manifest.template.json` のサンプル ID と author を変更してください。
3. C# template は同じ version の SDK を参照します。SDK と Projection の両 package source を設定し、付属の `NativeAot` profile で publish します。C++ template は同じ NuGet package から取り出した `tools/native`、または完全配布物の `native` に `HutaoNativeSdkRoot` を設定します。この directory には `include` と `metadata` が必要です。C++ template はどちらも C++ desktop development workload と project 指定の Windows SDK が必要です。Named module 版は VS 2026 18.7、v145 toolset、C++/WinRT 3.0 を使って `winrt.*` module を生成/import します。Header 版は同じ WinRT projection を `#include` で使います。
4. project directory で `Pack-Plugin.ps1` を実行し、`PluginPack/PluginPack.exe` を含む完全な SDK 配布 directory を `-SdkDirectory` に渡します。

Visual Studio は user template directory を scan するため、VSIX（Visual Studio extension）は不要です。NuGet project dependency は project 作成後に restore されるため、template ZIP 自体は手動コピーします。

### Source template をコピーする

**C#:** `templates/CSharpPlugin` を `C:\MyPlugin` にコピーします。Visual Studio で Tools → NuGet Package Manager → Package Manager Settings → Package Sources を開き、`C:\HutaoSdk\nuget` を追加します（Windows App SDK に必要な source は残してください）。MyPlugin.csproj を開き、project を右クリック → Publish → NativeAot → Publish。`publish/MyPlugin.dll` と `publish/MyPlugin.pri` が出力されます。project directory で次を実行します。

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

**C++:** `templates/CppPlugin` を `C:\MyNativePlugin` にコピーします。MyNativePlugin.vcxproj の HutaoNativeSdkRoot を `C:\HutaoSdk\native` に設定し、Release | x64 を選択して Build します。その後、project directory で次を実行します。

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

これらの packaging script は既存の build output を使用し、dotnet publish や MSBuild は呼び出しません。期待する package は `artifacts/MyPlugin.hutao` と `artifacts/MyNativePlugin.hutao` です。PrototypeHost に package path を入力 → Inspect and load → trust → view button をクリックします。production application は install 後に実際の navigation item を作ります。script は任意の `resources/` directory を保持します。C# Page は build 時に compile され、同名 PRI が DLL とともに deploy されます。native DLL を変更したら host 全体を再起動します。C# は Native AOT Publish が必須で、通常の Build は compile check にすぎません。旧 plugin は[Migration](PluginSDK2-Migration.md)、UI は[XAML ガイド](PluginSDK2-Xaml.md)を参照してください。

サンプル source は `samples/`、共有 contract は `contracts/`、SDK project は `libraries/` にあります。

## 1. Build と runtime の境界を理解する

Host は既に起動済みの WinUI 3 `Snap Hutao Remastered.exe` です。plugin は native Windows DLL です。host は LoadLibraryExW で DLL を map し、Cdecl の `HutaoPluginCreate` export を呼んで IHutaoPlugin WinRT interface を取得します。C# plugin には Native AOT（機械語への事前コンパイル）が必要です。通常の `dotnet build` が作る managed DLL は install 可能な plugin entry point ではありません。C++ は MSVC linker で native DLL を生成します。どちらの言語も compile reference として host assembly を必要としません。

SDK は host ではありません。SDK は contract/helper implementation を提供します。PrototypeHost は軽量な standalone test app、PluginPack は packaging と検証 tool、production host は trust、package 永続化、enable/disable、update、UI、setting を担当します。

```text
C# plugin source → SDK NuGet + CsWinRT projection → XAML compile + Native AOT publish → native DLL + component PRI
C++ plugin source → Contracts.winmd + C++/WinRT → Link → native DLL
native DLL + manifest + resources → PluginPack → .hutao
.hutao → host validation/extract/load → IHutaoPlugin → 実際の WinRT UI と host service
```

NuGet は C# developer 用の compile-time SDK/projection dependency を配布します。runtime loader ではないため、最終利用者は NuGet package を install しません。repository 内では ProjectReference を NuGet の代わりに使えます。外部 project には local feed または将来の public feed を推奨します。C++ は同じ WinMD を使用し、C# SDK NuGet は使いません。依存方向、ABI 呼び出し、各 project の責務は[Architecture](PluginSDK2-Architecture.md)、build/runtime 問題は[Engineering Notes](PluginSDK2-EngineeringNotes.md)を参照してください。

## 2. Toolchain と SDK の取得

Windows に Visual Studio 2026、Desktop development with C++、C++ WinUI development component、Windows SDK 10.0.28000.0、.NET 11 SDK、PowerShell 7 を install します。C# Native AOT publish にも C++ linker tool が必要です。MSVC tool を利用できるよう Developer PowerShell for VS を開いてください。

### Application repository から SDK 配布物を build

repository root の Developer PowerShell で実行します。同じ version の output が既にある場合、build 混在を避けるため別 preview version を使います。

```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

script は Projection と SDK project で個別に `dotnet pack` を実行し、両方に同じ `-Version` を渡します。Projection は WinRT contract を使うための C# projection を build します。SDK package はその Projection version を参照し、compiled C# plugin 用 MSBuild rule を `build/Snap.Hutao.Plugin.SDK.targets` に、VS template 三つを `tools/VisualStudio/` に、C++ 用 WinMD/header を `tools/native/` に含めます。その後 `PluginPack.exe` を publish し、document と source template をコピーします。

`src/Snap.Hutao.Plugin.SDK` から見た output 構成例:

```text
artifacts/sdk/2.0.0-preview.1/
  nuget/
    Snap.Hutao.Plugin.SDK.2.0.0-preview.1.nupkg
    Snap.Hutao.Plugin.Projection.2.0.0-preview.1.nupkg
  native/include/HutaoPlugin.hpp
  native/include/HutaoPluginAbi.h
  native/metadata/Snap.Hutao.Plugin.Contracts.winmd
  native/metadata/Snap.Hutao.Plugin.Services.winmd
  native/metadata/HutaoPlugin.idl
  Snap.Hutao.Plugin.Native.2.0.0-preview.1.zip
  PluginPack/PluginPack.exe
  PrototypeHost/                     # -IncludePrototypeHost を指定した場合
  templates/                         # repository 外用 project template
  docs/                              # package に同梱する document
```

`Build-Sdk.ps1` は local 配布 directory にだけ書き込みます。plugin author は `nuget/` から二つの development dependency を restore して compile し、PluginPack で user install 用 `.hutao` package を作ります。C++ は WinMD（Windows metadata）を直接使い、C++/WinRT が header または module を生成します。

### 配布 directory を package source に追加

配布物が既にある場合はそのまま使用でき、repository clone は不要です。Visual Studio の Tools → NuGet Package Manager → Package Manager Settings → Package Sources で `C:\HutaoSdk\nuget` を追加します。名前は HutaoPluginSDK などに設定できます。CLI の対応コマンド:

```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
```

nuget.org と preview Windows App SDK package に必要な source は残してください。Central Package Management 使用 project は各自の Directory.Packages.props で version を宣言し、実際の feed に合わせて packageSourceMapping を設定します。再現可能な build では floating version を使わないでください。

## 3. C# plugin を一から作成

VS template から開始するか `templates/CSharpPlugin` をコピーします。`PluginPage.xaml` の button text は変更できますが `x:Class` と `x:Name` は維持します。WinUI compiler は前者で Page と `PluginPage.xaml.cs` の partial class を関連付け、後者で C# から button にアクセスできるようにします。次に `Plugin.cs` の以下の行を探します。

```csharp
Context.RegisterView("main", CreateView);
Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
```

1行目は page factory を `main` として登録します。2行目は利用者が navigation item をクリックした際に呼び出す page factory を host に伝えます。factory 内の `new PluginPage()` は InitializeComponent を実行して compile 済み page を読み込みます。page を閉じるときは PluginView の cleanup callback で event subscription を解除します。コードと build chain 全体は[C# compiled-page tutorial](PluginSDK2-Xaml.md#c-compiled-page)を参照してください。

Developer PowerShell で実行するか、VS で project の `NativeAot` publish profile を選びます。

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

VS template から作成した場合は `MyPlugin.csproj` を実際の file 名に置き換えます。`publish/` に同名 `.dll` と `.pri` の両方があることを確認します。Native AOT は DLL を機械語に publish し、PRI（Package Resource Index）は XAML compile で作られた XBF を保存します。`dumpbin /exports .\publish\MyPlugin.dll` で `HutaoPluginCreate` と `DllGetActivationFactory` を確認します。PrototypeHost で `artifacts/MyPlugin.hutao` を読み込み、page を選んで button を押します。plugin の notification が表示されるはずです。

## 4. C++/WinRT plugin を一から作成

配布物の `templates/CppPlugin` を使うか、VS で x64 C++ DLL project を作成します。programmatic UI のために WinUI Application を作る必要はありません。toolchain 設定は `samples/CppCore/TestPlugin.Native.Core.vcxproj` を参照してください。コピーした source template の default は header です。named module を使う場合、VS project template から module 版を選びます。template を移動する際は MSBuild property HutaoNativeSdkRoot を SDK 配布物の `native` directory に設定してください。

主な設定は CppWinRT NuGet package、Windows App SDK NuGet package、Windows SDK、windowsapp.lib、contract WinMD の Reference/HintPath、SDK include path です。C++/WinRT projection generator は WinMD から `winrt/Snap.Hutao.Plugin.Contracts.h` を生成します。通常の header mode では XamlGeneratedWorkaround.h は不要です。これは repository の実験 project で compile-time XAML と C++20 module を組み合わせる場合に限って使います。

二つの VS C++ template は `MyNativePlugin.vcxproj` source を共有します。pack 時は独立 project を書き出し、header template では `CppWinRTBuildModule=false`、module template では `true` にします。

| Option | MSBuild の動作 | `MyPlugin.cpp` の entry |
|---|---|---|
| Header | C++/WinRT が header を生成 | `#include <winrt/Microsoft.UI.Xaml.Controls.h>` |
| Named module | C++/WinRT が module interface を生成/compile。STL module と `WINRT_IMPORT_MODULE` macro を有効化 | `import winrt.Microsoft.UI.Xaml.Controls;` |

両 projection は同じ WinMD と plugin ABI（binary interface）を使います。module template には VS 2026 18.7 と v145 が必要です。source をコピー後に mode を切り替える場合、旧 mode の生成 file を再利用しないよう `obj` intermediate を clean してから再 build します。

最小 export:

```cpp
#include <windows.h>
#include <winrt/Windows.Foundation.h>
#include <winrt/Microsoft.UI.Xaml.h>
#include <winrt/Microsoft.UI.Xaml.Controls.h>
#include <winrt/Snap.Hutao.Plugin.Contracts.h>
#include "HutaoPlugin.hpp"

using namespace winrt;
using namespace Snap::Hutao::Plugin::Contracts;

struct MyPlugin : implements<MyPlugin, IHutaoPlugin>
{
    void OnLoad(IPluginContext const& context)
    {
        context.Log(NotificationKind::Information, L"Loaded");
    }

    void OnInstall() {}
    void OnEnable() {}
    void OnDisable() {}
    void OnUninstall() {}
};

extern "C" __declspec(dllexport) HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, ::IInspectable** result)
{
    return hutao::plugin::create<MyPlugin>(abiMajor, result);
}
```

programmatic Button と IPluginViewFactory の完全例は `templates/CppPlugin/MyPlugin.cpp` にあります。lifecycle のみの plugin では manifest の `ui.mode` を none にし、未使用の navigation / xaml capability を削除してください。

VS で MyNativePlugin.vcxproj の HutaoNativeSdkRoot を `C:\HutaoSdk\native` に設定し、Release | x64 を選択して右クリック Build。出力は `bin/Release/MyNativePlugin.dll` です。必要に応じ Developer PowerShell から `dumpbin /exports` で entry point を確認します。

C++ module 開発者は `samples/CppCore/ModuleCommand.cpp` と WinRTModules.h を参照してください。生成された `.g.h` / `.g.cpp` は再生成時に上書きされるため編集しないでください。Release DLL は target machine の VC runtime dependency を満たす必要があります。Debug CRT DLL はローカル debugging 用であり、リリース package には含めません。

## 5. Manifest と .hutao package を作成

[Package Format Reference](PluginSDK2-Packages.md) の schemaVersion 2 を使います。C# template には `ui.mode: compiled` と page metadata provider を宣言する manifest が含まれます。他 plugin と重複しない ID を選択してください。ID は DLL filename ではなく、entry path は `runtime.entry` が決めます。

日常作業では section 0 の `Pack-Plugin.ps1` を使います。以下の手動手順は独自 package layout 向けであり、script が使える場合は繰り返す必要はありません。

```powershell
New-Item -ItemType Directory -Force .\stage\bin\x64 | Out-Null
Copy-Item .\publish\MyPlugin.dll, .\publish\MyPlugin.pri .\stage\bin\x64
& C:\HutaoSdk\PluginPack\PluginPack.exe pack .\manifest.template.json .\stage .\MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify .\MyPlugin.hutao
```

C++ は entry file を `bin\Release\MyNativePlugin.dll` にし、staging の相対 path を manifest と一致させます。plugin 自身の dependency と resource だけをコピーしてください。host、Windows App SDK の全 DLL、Native AOT の通常 managed Build output はコピーしないでください。

packager は root manifest の files SHA256 list を生成し、ZIP path と native PE DLL を検証します。pack 後の package を手で変更しないでください。byte が一つでも変われば再packageと trust 再確認が必要です。Template の Pack-Plugin.ps1 が処理をまとめているため、独自 packaging script は不要です。通常の C# Build output は Native AOT Publish output ではないため、V2 は Build 後に自動 package しません。

## 6. Debug、素早い反復、install

PrototypeHost は通常の WinUI 3 app です。SDK 配布物から起動するか repository で startup project にします。Snap Hutao の database、login、game service、window 構造には依存せず、production host の session、loader、ABI context、settings store source を link しています。test package と明示的に trust された開発 DLL を受け入れます。production app が受け入れるのは `.hutao` / `.hutaodisabled` のみです。resource/dependency 欠落を避けるため、可能なら package 済みの `.hutao` をテストします。

```powershell
& C:\HutaoSdk\PrototypeHost\PrototypeHost.exe (Resolve-Path .\MyPlugin.hutao).Path
```

command line は path を渡すだけで、確認を skip しません。Inspect and load を押し、ID/version/hash を確認し、dropdown から view を選んでテストします。自分の plugin では Plugin command dropdown から登録済み command を選び Run command。repository の TestPlugin にある Exercise ABI は regression command の一つにすぎません。production plugin manager からも登録済み command を実行できます。VS debugger を process に attach します。C++ は Native、C# Native AOT は対応する publish PDB とともに Native を選択します。通常の C# managed debugger は AOT DLL を通常 IL module として debug できません。PDB は別保管し、通常 user package には入れません。

DLL を更新する手順: PrototypeHost を完全終了 → build/publish → staging を clean/rebuild → 再package → 新 process を起動。Disable/re-enable は map 済み同一 module の lifecycle を試すだけで、reload ではありません。loose XAML は編集、再package、再起動して確認できます。VS XAML Hot Reload は対応する debug project/compiled resource のみ対象で、任意の第三者 Native AOT DLL を hot-replace できる保証はありません。

production app: plugin manager を開く → `.hutao` install → trust dialog を確認 → enable → 追加された navigation をクリック。Setting page は plugin が登録した setting を読み込み、command button は登録 command を実行します。`.hutaodisabled` の install は package 保存だけで code を実行しません。compiled-XAML package（component DLL + 同名 PRI）は install/enable できます。C# compiled template/example はこの経路につながっていますが、publish、install、ページ表示は Windows 実機で未検証です。

## 7. 次の手順

- UI、setting、thread、callback: [API Reference](PluginSDK2-API.md)。
- version、package、security、update: [Package Format Reference](PluginSDK2-Packages.md)。
- maintainer の test 手順: [Verification and Migration](PluginSDK2-Testing.md)。
