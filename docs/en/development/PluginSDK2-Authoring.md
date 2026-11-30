# SDK 2.0: C# First Business-Service Authoring (Native AOT First)

## Architecture and purpose

Services in the Snap Hutao application run in its own DI container. Plugins consume projections of public WinRT interfaces; they do not reference and recompile the application's business implementation. **C# First** means that new business ABIs are defined by C# interfaces, CsWinRT Authoring generates WinMD, and then CsWinRT / C++/WinRT generate ABI code for consumers. It does not export every public method through runtime reflection or automatically share CLR objects.

```mermaid
flowchart LR
  A["C# interfaces contracts/Services"] --> B["CsWinRT Authoring"]
  B --> C["Services.winmd"]
  D["Existing core IDL"] --> E["MIDL → Contracts.winmd"]
  C --> F["Unified C# Projection"]
  E --> F
  C --> G["C++/WinRT"]
  E --> G
  F --> H["Application / C# Native AOT plugin"]
  G --> I["C++ plugin"]
  H --> J["GetService(IID) → real application DI service"]
  I --> J
```

The existing HutaoPluginCreate export, 14 core interfaces, and their IIDs remain unchanged. New business contracts are no longer handwritten in IDL. The production application continues to implement business logic; the Authoring project only compiles public contracts. This is the build boundary that prevents dependency cycles and keeps application implementation out of plugins.

## Why not turn on CsWinRTComponent for the whole application?

CsWinRT 2.3.1 Authoring is a component generator that scans public APIs, not a proxy generator that automatically selects every CLR method marked with an arbitrary attribute. The current application service `Service/Game/IGameService.cs` includes signatures such as `ValueTask<ValueResult<bool,string>>`, `Func<string,Task<ValueResult<bool,string?>>>`, `GameAccount`, and `IAdvancedCollectionView<GameAccount>`. These cannot be used as-is in a WinRT ABI. Existing XAML types, public generics, DI, and other generated code would also need review. Suppressing diagnostics cannot make these types valid ABI types.

Public contracts live in a separate Authoring project. It uses the full component-generation pipeline to produce WinMD while the application continues to implement the services. This boundary lets Projection consume the contracts first and then be referenced by the application. Generating contracts inside the application would make Projection depend on the application while the application depends on Projection, creating a project-reference cycle.

When adding a service, first define a WinRT-compatible interface in `contracts/Services` and assign a stable IID (interface identifier), then rebuild Projection, and finally implement authorization and dispatch in the application's `PluginHostContext`. For example, an asynchronous method returning a string uses `IAsyncOperation<string>`; the host adapts its existing async service to that WinRT interface internally. The interface signature and host implementation can evolve independently.

### Reproduce diagnostics from Authoring the whole application

Set CsWinRT's built-in `CsWinRTComponent` to `true` on the command line to reproduce the whole-application experiment. The application project enables diagnostic logging and supplies existing `Contracts.winmd` and `Services.winmd` as inputs for resolving interface references. MSBuild normally passes `-p` properties to project references; the application uses `GlobalPropertiesToRemove` so the switch applies only to itself. The independent contract project continues generating WinMD using its own settings.

```powershell
$project = '.\src\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj'
dotnet build $project -c Debug -p:Platform=x64 -p:CsWinRTComponent=true -tl:off -bl:authoring.binlog
```

Search `authoring.binlog` for CsWinRT diagnostics. CsWinRT 2.3.1 stops the Authoring run when a public declaration violates WinRT rules; it does not emit a partial WinMD containing only valid interfaces. For types such as `ValueTask<ValueResult<...>>`, define a WinRT-compatible service interface first, then adapt the existing return type inside the host. Consumer-side `CsWinRTIncludes` only limits the namespaces for which projections are generated; it cannot change the public declarations scanned by the component generator. The independent Authoring project also encountered a WinMD-only mode issue where `ExportsType.g.cs` was generated without its dependency `WinRT.Module`; see the build mechanism below. A successful migration of the application requires public interfaces to pass scanning, generated WinMD to be consumable, and both regular and Native AOT builds to pass Windows verification. See [CsWinRT 2.3.1 generator implementation](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L151-L189) and [SourceGeneration #1](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/issues/1).

## First real service: IHutaoGamePathService

Source: `src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs`.

```csharp
[Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
public interface IHutaoGamePathService
{
    IAsyncOperation<string> LocateAsync();
}
```

- The IID is fixed; do not change the method order of existing interfaces. Add a new interface and IID for future incompatible extensions.
- `LocateAsync` uses the application's existing `IGameService.GetGamePathAsync()` (which internally calls `IGamePathService.SilentLocateGamePathAsync()`). It returns the path when found and an empty string otherwise; exceptions propagate through HRESULT / the WinRT async object. It may synchronize the located game path with application settings, so it is not a strictly read-only query.
- Packages must declare the `"game-path"` capability. The host checks that capability when returning the object and on every call. Calls also require the Active phase and UI STA. Async work participates in session DrainAsync. A plugin cannot bypass checks after shutdown by caching the interface. This is not an OS security sandbox.
- PrototypeHost does not reference the application's game service. It provides an explicit synthetic fixture path through the same async interface; production DI must be verified in the actual application.

C# plugin:

```csharp
Context.RegisterCommand("locate", "Locate game", async () =>
{
    var service = Context.GamePath;
    if (service is null) return; // Not authorized, old host, or service unavailable
    string path = await service.LocateAsync();
    // A non-empty path means the location succeeded.
});
```

C++/WinRT (header mode):

```cpp
#include <winrt/Snap.Hutao.Plugin.Services.h>

using namespace winrt::Snap::Hutao::Plugin::Services;

auto service = context.GetService(winrt::guid_of<IHutaoGamePathService>()).try_as<IHutaoGamePathService>();
if (service)
{
    auto path = co_await service.LocateAsync();
}
```

Module mode uses `import winrt.Snap.Hutao.Plugin.Services;`; see samples/CppCore. Do not call this service directly from a worker; use the existing dispatcher to return to the UI. The C# facade converts a concrete interface rather than using reflection to discover arbitrary service types. No new runtimeclass activation or DllGetActivationFactory is needed to create the game service.

## Build mechanism and AOT

The Authoring project sets `CsWinRTComponent=true` and uses the full component-generation pipeline; it does not enable `CsWinRTGenerateWinMDOnly`. In CsWinRT 2.3.1, enabling both generates `ExportsType.g.cs` but skips its required `WinRT.Module`, resulting in CS0234. Disable `CsWinRTGenerateProjection` and `CsWinRTAotExportsEnabled`. Although component code is generated, consumers use only its WinMD; they do not link or activate the Authoring assembly. See [Engineering Notes](PluginSDK2-EngineeringNotes.md). Source references: [Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs), [Helper.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Helper.cs), and [Authoring.targets](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/nuget/Microsoft.Windows.CsWinRT.Authoring.targets).

Projection references the Authoring project with `ReferenceOutputAssembly=false`; generated `Services.winmd` goes to `artifacts/metadata` and joins the existing `Contracts.winmd` as CsWinRTInputs. Both namespaces are included in CsWinRTIncludes. The application and C# plugins consume Projection only; C++ Core and external C++ templates reference the two WinMD files. Build-Sdk.ps1 distributes Services.winmd with the native SDK. The C# NuGet projection DLL includes the new interface and adds no runtime dependency on the Authoring DLL.

When generating `Contracts.winmd`, MIDL (the interface-definition compiler) first uses the Windows SDK version specified by the project's `TargetPlatformVersion`, currently 10.0.26100.0. If that version is incomplete, the build selects a newer installed complete version. The MIDL tools, `Windows.winmd`, and headers always come from the same SDK. Build output records the selected version.

The application's PluginHostContext is a source-visible partial type that directly implements the generated interface. The CsWinRT 2.x AOT optimizer can analyze its CCW (the wrapper exposing a managed object to COM) and closed `IAsyncOperation<string>` ABI. If using OptIn rather than Auto, add required metadata such as GeneratedWinRTExposedType to the original declaration according to diagnostics; do not add attributes only to output from another Roslyn generator. There is no runtime reflection scan, handwritten vtable, or extra .NET runtime. Native AOT publishing must still be checked for analyzer warnings and async/COM reference-lifetime behavior.

## How the application consumes SourceGeneration

[SourceGeneration PR #2](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/pull/2) has been merged. The application restores [version 1.3.19](https://www.nuget.org/packages/Snap.Hutao.Remastered.SourceGeneration/1.3.19) from the normal NuGet source; the version is in the repository-root `Directory.Packages.props`. This Roslyn source generator creates dependency properties, binding-related code, and diagnostics for C# types. CsWinRT in the independent Authoring project compiles Windows Runtime contracts to WinMD.

If compilation reports `SHSGAOT`, locate the original type declaration from the diagnostic. Roslyn's two source generators read the same input declarations; do not assume one generator sees a property just generated by another in the same compilation. Put opt-in metadata required by WinRT AOT on the input source according to the diagnostic. The [source-generator verification guide](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/blob/main/docs/developer-validation.md) explains running tests, checking generated files, and confirming the version actually restored by the application.

## Local verification (not yet run on Windows)

1. From the SDK root, run the commands below and confirm both WinMD files, Projection-generated source, and the fixed IID for IHutaoGamePathService.
```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64 -tl:off
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64 -tl:off
Get-ChildItem .\artifacts\metadata\*.winmd
```
2. Rebuild the SDK solution in VS Release x64, publish CSharpAot NativeAot, and run `Pack-Samples.ps1 -Configuration Release`.
3. Start both JIT and Native AOT PrototypeHost builds, load CppCore and CSharpAot packages, and run the Exercise C# First service command. Expect a non-empty fixture path, a success log, and correct UI-thread access after await.
4. Install the same packages in both production application configurations and run the command. Set breakpoints in `PluginService.LocateGamePathAsync` and `IGameService.GetGamePathAsync` to verify the existing DI service is reached. An empty string when the path is not configured or cannot be located is also a valid business result.
5. Remove `game-path` from the manifest and repackage; GetService should return null, and a previously acquired interface should still reject calls. Test calls during shutdown and from a worker thread, the original HRESULT, repeated calls, and disable/re-enable.
6. Check the SDK package and external templates; the Authoring implementation DLL must not become a runtime dependency. Verify that WinMD/IID match across builds and languages. Record each result as Pass/Fail/NotRun; passing generator tests does not prove the Windows ABI works.

Only the first real C# First business service and its consumption path have been implemented and committed. Other Hutao business capabilities have not been migrated; the old core IDL remains. Windows build, AOT publish, all four combinations, production service, negative cases, and external distribution are all NotRun.
