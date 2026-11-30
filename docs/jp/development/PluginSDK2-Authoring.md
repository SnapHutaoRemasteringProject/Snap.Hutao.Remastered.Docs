# SDK 2.0: C# First business service の Authoring（Native AOT 優先）

## アーキテクチャと目的

Snap Hutao application の service は独自の DI container 内で実行されます。plugin は公開 WinRT interface の projection のみを利用し、application の business implementation を参照して再コンパイルしません。**C# First** とは、新しい business ABI を C# interface で定義し、CsWinRT Authoring が WinMD を生成した後、CsWinRT / C++/WinRT が consumer 用 ABI code を生成する方式です。runtime reflection ですべての public method を export したり、CLR object を自動共有したりする方式ではありません。

```mermaid
flowchart LR
  A["C# interface contracts/Services"] --> B["CsWinRT Authoring"]
  B --> C["Services.winmd"]
  D["既存 core IDL"] --> E["MIDL → Contracts.winmd"]
  C --> F["統合 C# Projection"]
  E --> F
  C --> G["C++/WinRT"]
  E --> G
  F --> H["Application / C# Native AOT plugin"]
  G --> I["C++ plugin"]
  H --> J["GetService(IID) → application の実 DI service"]
  I --> J
```

既存 HutaoPluginCreate、14 個の core interface、IID は変更しません。新しい business contract は IDL に手書きしません。production main project は business logic を引き続き実装し、Authoring project は公開 contract のみをコンパイルします。この build 境界により依存循環と application implementation の plugin への混入を防ぎます。

## なぜ application 全体で CsWinRTComponent を有効にしないのか？

CsWinRT 2.3.1 Authoring は public API を走査する component generator であり、任意の attribute が付いた CLR method をすべて自動選択する proxy generator ではありません。現在の application の `Service/Game/IGameService.cs` には `ValueTask<ValueResult<bool,string>>`、`Func<string,Task<ValueResult<bool,string?>>>`、`GameAccount`、`IAdvancedCollectionView<GameAccount>` などの signature が含まれます。これらはそのまま WinRT ABI にはできません。既存 XAML type、public generic、DI、その他の生成 code も確認が必要です。診断を suppression しても、これらの型を有効な ABI 型にはできません。

公開 contract は独立した Authoring project に置きます。完全な component generation pipeline で WinMD を生成し、application 側は business service を実装し続けます。この境界なら Projection が contract を先に読み、その後 application が Projection を参照できます。contract を application 内で生成すると、Projection が application に依存する一方で application も Projection に依存し、project reference の循環が発生します。

service を追加する際は、まず `contracts/Services` に WinRT で表現できる interface を定義し、安定した IID（interface identifier）を割り当てます。次に Projection を rebuild し、最後に application の `PluginHostContext` で認可と dispatch を実装します。たとえば string を返す async method は `IAsyncOperation<string>` を使い、host 内部で既存 async service を WinRT interface に adapter します。interface signature と host implementation は個別に進化できます。

### application 全体の Authoring 診断を再現する

CsWinRT 標準の `CsWinRTComponent` を command line から `true` にすると、application 全体の実験を再現できます。application project は診断 log を有効にし、既存の `Contracts.winmd` と `Services.winmd` を入力として渡して interface reference を解決します。MSBuild は通常 `-p` property を project reference にも渡すため、application は `GlobalPropertiesToRemove` を使って option が application のみに適用されるようにします。独立 contract project は自身の設定で引き続き WinMD を生成します。

```powershell
$project = '.\src\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj'
dotnet build $project -c Debug -p:Platform=x64 -p:CsWinRTComponent=true -tl:off -bl:authoring.binlog
```

`authoring.binlog` で CsWinRT diagnostic を検索します。CsWinRT 2.3.1 は公開宣言が WinRT rule に合わない場合 Authoring 全体を停止し、有効な interface だけの部分的 WinMD は出力しません。`ValueTask<ValueResult<...>>` のような型には、まず WinRT 互換 service interface を定義し、host 内部で既存 return type を adapter します。consumer 側の `CsWinRTIncludes` は projection 対象 namespace を制限するだけで、component generator が走査する公開宣言は変更しません。独立 Authoring project では WinMD-only mode が `ExportsType.g.cs` を生成する一方、依存する `WinRT.Module` が欠ける問題もありました。以下の build 機構を参照してください。application の移行が成功する条件は、公開 interface の走査成功、生成 WinMD の consumer からの参照成功、通常 build と Native AOT の両方が Windows 検証に合格することです。[CsWinRT 2.3.1 generator implementation](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L151-L189) と [SourceGeneration #1](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/issues/1) を参照してください。

## 最初の実 service: IHutaoGamePathService

Source: `src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs`。

```csharp
[Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
public interface IHutaoGamePathService
{
    IAsyncOperation<string> LocateAsync();
}
```

- IID は固定です。既存 interface の method 順を変更しないでください。将来互換性のない拡張を行う場合は新しい interface と IID を使用します。
- `LocateAsync` は既存 application service `IGameService.GetGamePathAsync()`（内部で `IGamePathService.SilentLocateGamePathAsync()` を呼び出す）を利用します。見つかれば path、見つからなければ空文字列を返します。exception は HRESULT/WinRT async object 経由で伝播します。検出した game path を application 設定と同期する場合があるため、純粋な read-only query ではありません。
- package は `"game-path"` capability を宣言する必要があります。host は object 取得時と各呼び出し時に capability を確認します。呼び出しには Active phase と UI STA も必要です。async task は session DrainAsync に含まれます。interface を cache しても shutdown 後の検証を迂回できません。これは OS security sandbox ではありません。
- PrototypeHost は application の game service を参照せず、同じ async interface を介した明示的な synthetic fixture path を提供します。production DI の検証は実際の application で行う必要があります。

C# plugin:

```csharp
Context.RegisterCommand("locate", "Locate game", async () =>
{
    var service = Context.GamePath;
    if (service is null) return; // 未認可、旧 host、または service なし
    string path = await service.LocateAsync();
    // 空でなければ path 検索成功
});
```

C++/WinRT（header mode）:

```cpp
#include <winrt/Snap.Hutao.Plugin.Services.h>

using namespace winrt::Snap::Hutao::Plugin::Services;

auto service = context.GetService(winrt::guid_of<IHutaoGamePathService>()).try_as<IHutaoGamePathService>();
if (service)
{
    auto path = co_await service.LocateAsync();
}
```

Module mode では `import winrt.Snap.Hutao.Plugin.Services;` を使います。samples/CppCore を参照してください。worker からこの service を直接呼ばず、既存 dispatcher で UI に戻ってください。C# facade は具体 interface を変換し、reflection で任意 service type を動的検索しません。game service の作成に新しい runtimeclass activation や DllGetActivationFactory は不要です。

## Build 機構と AOT

Authoring project は `CsWinRTComponent=true` を設定し、完全な component generation pipeline を使います。`CsWinRTGenerateWinMDOnly` は有効化しません。CsWinRT 2.3.1 で両方を有効にすると `ExportsType.g.cs` は生成されるものの、依存する `WinRT.Module` が生成されず CS0234 になります。`CsWinRTGenerateProjection` と `CsWinRTAotExportsEnabled` を無効にします。component code は生成されますが、consumer が使うのは WinMD のみで、Authoring assembly を link/activate しません。[Engineering Notes](PluginSDK2-EngineeringNotes.md)を参照してください。Source reference: [Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs)、[Helper.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Helper.cs)、[Authoring.targets](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/nuget/Microsoft.Windows.CsWinRT.Authoring.targets)。

Projection は `ReferenceOutputAssembly=false` で Authoring project を参照します。生成された `Services.winmd` は `artifacts/metadata` に置かれ、既存 `Contracts.winmd` とともに CsWinRTInputs になります。両 namespace は CsWinRTIncludes に追加されます。application と C# plugin は Projection のみを利用し、C++ Core と外部 C++ template は二つの WinMD を参照します。Build-Sdk.ps1 は Services.winmd を native SDK とともに配布します。C# NuGet projection DLL は新 interface を含み、Authoring DLL への runtime dependency は増えません。

`Contracts.winmd` 生成時、MIDL（interface definition をコンパイルする tool）は最初に project の `TargetPlatformVersion` に指定された Windows SDK（現在 10.0.26100.0）を使用します。その version が不完全なら、インストール済みのより新しい完全な version を選びます。MIDL tool、`Windows.winmd`、header は必ず同一 SDK から取得します。選択された version は build output に記録されます。

application の PluginHostContext は source-visible な partial type で、生成 interface を直接実装します。CsWinRT 2.x AOT optimizer は CCW（managed object を COM に公開する wrapper）と closed `IAsyncOperation<string>` ABI を解析できます。Auto ではなく OptIn を使う場合は、diagnostic に応じて GeneratedWinRTExposedType などの metadata を元の宣言に追加します。別 Roslyn generator の出力にのみ attribute を追加しないでください。runtime reflection scan、手書き vtable、追加 .NET runtime はありません。Native AOT publish では analyzer warning と async/COM reference lifetime を引き続き確認してください。

## application による SourceGeneration の利用

[SourceGeneration PR #2](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/pull/2) は merge 済みです。application は通常の NuGet source から [1.3.19](https://www.nuget.org/packages/Snap.Hutao.Remastered.SourceGeneration/1.3.19) を復元し、version は repository root の `Directory.Packages.props` にあります。この Roslyn source generator は C# type の dependency property、binding 関連 code、diagnostic を生成します。Windows Runtime contract を WinMD にコンパイルする作業は、独立した Authoring project の CsWinRT が行います。

コンパイルで `SHSGAOT` が出たら diagnostic から元の型宣言を探します。二つの Roslyn source generator は同じ入力宣言を読みます。一方が同じ compilation 内で他方の生成したばかりの property を認識するとは限りません。WinRT AOT の opt-in metadata は diagnostic に従って入力 source に置いてください。[Source generator verification guide](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/blob/main/docs/developer-validation.md)では、test 実行、生成 file 確認、application が実際に復元した version の確認方法を説明しています。

## Local verification（Windows では未実行）

1. SDK root で次を実行し、WinMD 二つ、Projection 生成 source、IHutaoGamePathService の固定 IID を確認します。
```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64 -tl:off
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64 -tl:off
Get-ChildItem .\artifacts\metadata\*.winmd
```
2. VS で SDK solution Release x64 を rebuild し、CSharpAot NativeAot を publish、`Pack-Samples.ps1 -Configuration Release` を実行します。
3. JIT と Native AOT の PrototypeHost を起動し、CppCore と CSharpAot package を読み込み、Exercise C# First service command を実行します。fixture path が空でなく、成功 log が出て、await 後の UI thread access が正しいことを確認します。
4. production application の二つの build configuration で同じ package を install して command を実行します。`PluginService.LocateGamePathAsync` と `IGameService.GetGamePathAsync` に breakpoint を置き、既存 DI service が使われていることを確認します。path 未設定/未検出時の空文字列も正常な business result です。
5. manifest から game-path を削除して再packageすると、GetService は null になるはずです。QI で interface を取得済みでも呼び出しは拒否されなければなりません。shutdown 中や worker thread からの呼び出し、元 HRESULT、複数回呼び出し、disable/re-enable も試します。
6. SDK package と外部 template を確認し、Authoring implementation DLL が runtime dependency になっていないことを確認します。build/言語間で WinMD/IID が同一であることも検証します。各結果を Pass/Fail/NotRun として記録してください。generator test の成功だけから Windows ABI の成功を推定しないでください。

現在実装および commit 済みなのは、最初の実 C# First business service とその利用経路だけです。Hutao の他の business capability はまだ移行しておらず、旧 core IDL は維持されています。Windows build、AOT publish、四つの組み合わせ、production service、negative case、外部配布はすべて NotRun です。
