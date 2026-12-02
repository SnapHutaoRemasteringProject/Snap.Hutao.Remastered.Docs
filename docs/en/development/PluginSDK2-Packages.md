---
title: "Plugin package format"
description: "A `.hutao` package is a ZIP archive. Its root `manifest.json` describes the plugin identity, version, runtime, capabilities, and SHA-256 file digests."
dir:
  order: 14
---

# Plugin package format

A `.hutao` package is a ZIP archive. Its root `manifest.json` describes the plugin identity, version, runtime, capabilities, and SHA-256 file digests.

## Examples

Edit `manifest.template.json`. The packer reads the staging directory, creates a `files` entry (path, sha256) for each regular file, and writes `manifest.json` at the package root. The following is the C# compiled XAML template manifest.
```json
{
  "schemaVersion": 2,
  "id": "Example.MyPlugin",
  "name": "My Plugin",
  "version": {
    "major": 1,
    "minor": 0,
    "patch": 0
  },
  "author": [
    "Example Author"
  ],
  "description": "Compiled WinUI XAML SDK2 template",
  "api": {
    "major": 1,
    "minMinor": 0
  },
  "minHostVersion": "1.0.0",
  "runtime": {
    "kind": "winrt-native",
    "architecture": "x64",
    "entry": "bin/x64/MyPlugin.dll"
  },
  "ui": {
    "mode": "compiled",
    "metadataProvider": "Example.MyPlugin.Plugin_XamlTypeInfo.XamlMetaDataProvider"
  },
  "capabilities": [
    "navigation",
    "notifications"
  ]
}
```

## Requirements

| Member | Type / value | Description |
| --- | --- | --- |
| `schemaVersion` | `2` | Manifest format version. |
| `id` | `1–128 ASCII; [A-Za-z0-9][A-Za-z0-9._-]*` | Stable, case-insensitive identity. Path and Windows device-name rules also apply. |
| `name` | `1–128` | Display name. |
| `version` | `major / minor / patch: Int32 ≥ 0` | Plugin release version. |
| `author` | `1–16 × 1–128` | Array of author names. |
| `description` | `String ≤ 4096` | Plugin description. |
| `iconPath` | `relative path` | Optional icon file. |
| `api` | `major: 1, minMinor: 0` | Host ABI version. |
| `minHostVersion` | `major.minor.patch` | Minimum host product version. |
| `runtime` | `winrt-native / x64 / bin/x64/*.dll` | Runtime kind, architecture, and entry DLL. |
| `ui.mode` | `none / programmatic / loose / compiled` | Page construction mode. |
| `ui.metadataProvider` | `runtimeclass name` | Fully qualified WinRT metadata provider required in compiled mode. |
| `capabilities` | `String[]` | Set of requested SDK capabilities. |
| `gameLibraries` | `inject/*.dll (≤16)` | Declared game extension libraries with the game-libraries capability. |
| `files` | `{ path, sha256 }[]` | Packer-generated file inventory; SHA-256 is 64 lowercase hexadecimal characters. |

| Capability | WinRT | C# |
| --- | --- | --- |
| `settings` | `IPluginSettings` | `Context.Settings` |
| `notifications` | `IPluginNotifications` | `Context.Notify` |
| `navigation` | `IPluginContributions.RegisterView / RegisterNavigationItem` | `Context.RegisterView / RegisterNavigationItem` |
| `commands` | `IPluginContributions.RegisterCommand` | `Context.RegisterCommand` |
| `dialogs` | `IPluginDialogs` | `Context.ShowMessageAsync` |
| `xaml` | `IPluginUi` | `Context.LoadXaml / ParseXaml` |
| `game-path` | `IHutaoGamePathService` | `Context.GamePath` |
| `game-libraries` | `manifest.gameLibraries` | `manifest.gameLibraries` |

Use slash-separated relative staging paths and an x64 native PE DLL as the entry. Paths are limited to 1024 characters and segments to 255. Limits: ZIP 256 MiB, single entry 256 MiB, total expanded size 512 MiB, 4096 entries, manifest 256 KiB, XAML 1 MiB, icon 4 MiB. For compiled mode place the matching PRI beside the entry DLL.
```text
stage/
  bin/x64/MyPlugin.dll
  bin/x64/MyPlugin.pri
  assets/icon.png
```

```powershell
& C:\HutaoSdk\PluginPack\PluginPack.exe pack manifest.template.json stage MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify MyPlugin.hutao
```


## Remarks

On installing an enabled package, the host validates the manifest, digests, and ABI and prompts for trust. `.hutao` represents enable intent and `.hutaodisabled` disable intent. Updates use the same ID and a higher version, stage the new package, apply it after restart, and remove the backup after successful enabling. Rollback restores the older package in a disabled state; confirm trust and enable it again. Uninstall retains settings and `data/` under `Plugins/<id>` by default.

Plugins execute native code with host process privileges. Capability declarations authorize SDK service calls; file digests verify integrity. Install packages from publishers you trust. Read packaged resources from `PackageDirectory` and store persistent private files in `DataDirectory`.

## Source

- [`libraries/Snap.Hutao.Plugin.Packaging`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging)
- [`tools/PluginPack`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tools/PluginPack)

## See also

- [Create your first plugin](./PluginSDK2-GettingStarted.md)
- [API reference](./PluginSDK2-API.md)
- [Migrate from SDK 1.x](./PluginSDK2-Migration.md)
