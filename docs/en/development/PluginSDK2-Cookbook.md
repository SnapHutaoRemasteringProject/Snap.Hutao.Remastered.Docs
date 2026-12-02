---
title: "Add plugin features"
description: "Extend the template plugin with a counter setting, a navigation item, a command, and a notification. Each capability in the manifest corresponds to a host API."
dir:
  order: 12
---

# Add plugin features

Extend the template plugin with a counter setting, a navigation item, a command, and a notification. Each capability in the manifest corresponds to a host API.

## Overview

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

## Steps

Keep the remaining template fields and set capabilities to the following array. `navigation` enables pages and menu items, `commands` enables management-page commands, and `settings` enables persistent settings.
```json
["navigation", "settings", "commands", "notifications", "dialogs"]
```

In the C# template's `Plugin.cs`, retain `Exports`, using directives, and namespace, and replace the `MyPlugin` class with this implementation. A setting name is unique within a plugin. Completion of SetValueAsync updates storage and the cached value and notifies subscribers.
```csharp
public sealed class MyPlugin : HutaoPlugin
{
    private PluginSetting<int> counter = null!;

    public override void OnLoad(PluginContext context)
    {
        counter = context.Settings.Register("Counter", 0, "Number of clicks");
    }

    public override void OnEnable()
    {
        Context.RegisterView("counter", CreateView);
        Context.RegisterNavigationItem("counter-nav", "Counter", "\uE74C", "counter");
        Context.RegisterCommand("increment", "Increment", async () =>
        {
            await counter.SetValueAsync(counter.Value + 1);
            Context.Notify(NotificationKind.Success, "Counter updated");
        });
        Context.RegisterCommand("reset", "Reset", async () =>
        {
            if (await Context.ShowMessageAsync("Counter", "Reset to zero?") == DialogResult.Primary)
            {
                await counter.ResetAsync();
            }
        });
    }

    private PluginView CreateView()
    {
        PluginPage page = new();
        void Refresh() => page.ActionButton.Content = counter.Value.ToString();
        Refresh();
        IDisposable subscription = counter.Subscribe(Refresh);
        return new(page, subscription.Dispose);
    }
}
```

Run Increment to refresh the counter displayed on the page. PluginView disposes the subscription when the page closes. Reset waits for the dialog result and restores the default on Primary. In C++, call RegisterInt32 in OnLoad, register IPluginCommand and IPluginViewFactory in OnEnable, retain IPluginRegistration handles, and revoke them in OnDisable.

## Examples


```cpp
void OnLoad(IPluginContext const& value)
{
    context = value;
    context.Settings().RegisterInt32(L"Counter", 0, L"Number of clicks");
}

void OnEnable()
{
    auto contributions = context.Contributions();
    viewRegistration = contributions.RegisterView(L"counter", get_strong().as<IPluginViewFactory>());
    navigationRegistration = contributions.RegisterNavigationItem(L"counter-nav", L"Counter", L"\uE74C", L"counter");
}
```

Settings support Int32, Boolean, and String. Register during OnLoad; write and reset during an active session. Values are stored in `Plugins/<id>/<name>.json`; names are case-insensitive and matching types reuse existing values. Per-plugin limits are 128 settings, 32 observers, 16 views, 16 navigation items, and 64 commands.

IHutaoGamePathService.LocateAsync requires game-path and an active UI session. It returns the located path; an empty string indicates that no path was located. A call can update the host path configuration. C# uses the typed Context.GamePath; C++ queries by IID and casts. Unknown or unavailable services return null. PrototypeHost supplies a fixture path; the application uses the real service.

## Source

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCore`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCore)

## See also

- [API reference](./PluginSDK2-API.md)
- [Plugin package format](./PluginSDK2-Packages.md)
- [Develop XAML pages](./PluginSDK2-Xaml.md)
