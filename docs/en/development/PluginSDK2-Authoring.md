---
title: "Define host services"
description: "The host exposes business services through public WinRT interfaces. Maintainers define the interface in the separate C# Authoring project and implement and resolve it by its interface identifier (IID)."
dir:
  order: 17
---

# Define host services

The host exposes business services through public WinRT interfaces. Maintainers define the interface in the separate C# Authoring project and implement and resolve it by its interface identifier (IID).

## Steps

Declare a WinRT-compatible signature and assign a stable GUID in `contracts/Services`. CsWinRT Authoring generates Services.winmd; the Projection project consumes it with Contracts.winmd. The host resolves the implementation by IID in PluginHostContext.GetService(Guid), checks capability, session, and thread on invocation, and adapts existing business-service results to public types. Use a new interface and IID when extending an existing interface layout.


```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64
```

## IHutaoGamePathService

IHutaoGamePathService.LocateAsync requires game-path and an active UI session. It returns the located path; an empty string indicates that no path was located. A call can update the host path configuration. C# uses the typed Context.GamePath; C++ queries by IID and casts. Unknown or unavailable services return null. PrototypeHost supplies a fixture path; the application uses the real service.
```csharp
using System.Runtime.InteropServices;
using Windows.Foundation;

namespace Snap.Hutao.Plugin.Services
{
    // Public ABI. The host supplies a service instance; this is not an activatable class.
    [Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
    public interface IHutaoGamePathService
    {
        // Empty string means the host service cannot locate the game.
        // The operation may synchronize the host's detected game path.
        IAsyncOperation<string> LocateAsync();
    }
}
```

```csharp
Context.RegisterCommand("locate", "Locate game", async () =>
{
    var service = Context.GamePath;
    if (service is null) return;
    string path = await service.LocateAsync();
    Context.Log(NotificationKind.Information, path);
});
```

```cpp
using namespace winrt::Snap::Hutao::Plugin::Services;
auto service = context.GetService(winrt::guid_of<IHutaoGamePathService>()).try_as<IHutaoGamePathService>();
if (service)
{
    auto path = co_await service.LocateAsync();
}
```


## Remarks

Capture `CaptureDispatcher()` (C++: `context.Dispatcher()`) on the UI thread before starting background work. Process ordinary data on the worker and execute UI callbacks with `InvokeAsync`. For C# WinUI asynchronous events, enter `RunOnUiAsync` on the UI thread to install the plugin runtime's synchronization context. The host and a Native AOT plugin have separate managed runtimes and synchronization contexts.

## Source

- [`contracts/Services`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services)
- [`libraries/Snap.Hutao.Plugin.Projection`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection)

## See also

- [Plugin architecture](./PluginSDK2-Architecture.md)
- [API reference](./PluginSDK2-API.md)
- [Build and test plugins](./PluginSDK2-Testing.md)
