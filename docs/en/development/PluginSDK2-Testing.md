---
title: "Build and test plugins"
description: "Use PrototypeHost to verify ABI calls, pages, and lifecycle, then test real services and UI integration in Snap Hutao Remastered."
dir:
  order: 18
---

# Build and test plugins

Use PrototypeHost to verify ABI calls, pages, and lifecycle, then test real services and UI integration in Snap Hutao Remastered.

## Steps

Open `Snap.Hutao.Plugin.SDK.slnx` from the SDK root, select Debug | x64, and build the solution. Publish Samples/TestPlugin.Aot using the NativeAot profile, then run the packaging command below. Set PrototypeHost as startup project, press F5, select a sample package, and choose Inspect and load.
```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

Run the following cases for CSharpAot, CppCore, and CppCompiled. Publish PrototypeHost with JitRelease and NativeAot, and test both regular .NET and Native AOT application builds.

| Member | Description |
| --- | --- |
| Load / enable | Navigation and commands appear after trust; success is logged. |
| Views | Open, close, and reopen; event subscriptions are released with the view. |
| Settings | Read, write, reset, observe updates, and read persisted values after restart. |
| Commands / ABI | Execute commands, accept or cancel dialogs, verify notifications and dispatch. |
| Disable / uninstall | Contributions disappear, return on re-enable; uninstall retains user data. |
| Update / rollback | Stage a higher version with same ID, restart, apply, enable; test rollback and digests. |
| Game path | PrototypeHost returns its fixture; the application returns a real path or empty string. |


## Examples


```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```


## Source

- [`tests/PrototypeHost`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tests/PrototypeHost)
- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)

## See also

- [Create your first plugin](./PluginSDK2-GettingStarted.md)
- [Plugin package format](./PluginSDK2-Packages.md)
- [Troubleshoot plugins](./PluginSDK2-EngineeringNotes.md)
