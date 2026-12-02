---
title: "新增外掛程式功能"
description: "擴充範本外掛程式，新增計數器設定、導覽項目、命令和通知。每項功能皆透過資訊清單中的功能宣告與 SDK 介面對應。"
dir:
  order: 12
---

# 新增外掛程式功能

擴充範本外掛程式，新增計數器設定、導覽項目、命令和通知。每項功能皆透過資訊清單中的功能宣告與 SDK 介面對應。

## 概觀

| 功能 | WinRT | C# |
| --- | --- | --- |
| `settings` | `IPluginSettings` | `Context.Settings` |
| `notifications` | `IPluginNotifications` | `Context.Notify` |
| `navigation` | `IPluginContributions.RegisterView / RegisterNavigationItem` | `Context.RegisterView / RegisterNavigationItem` |
| `commands` | `IPluginContributions.RegisterCommand` | `Context.RegisterCommand` |
| `dialogs` | `IPluginDialogs` | `Context.ShowMessageAsync` |
| `xaml` | `IPluginUi` | `Context.LoadXaml / ParseXaml` |
| `game-path` | `IHutaoGamePathService` | `Context.GamePath` |
| `game-libraries` | `manifest.gameLibraries` | `manifest.gameLibraries` |

## 步驟

在範本資訊清單保留其他欄位，將 capabilities 設為下列陣列。`navigation` 對應頁面及功能表，`commands` 對應管理頁命令，`settings` 對應持續性設定。
```json
["navigation", "settings", "commands", "notifications", "dialogs"]
```

在 C# 範本 `Plugin.cs` 保留 `Exports`、using 和命名空間，將 `MyPlugin` 類別替換為下列實作。設定名稱在外掛程式內唯一；`SetValueAsync` 完成時更新持續性值與快取並通知訂閱者。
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

執行 Increment，頁面計數器隨設定變更更新；關閉頁面時 `PluginView` 釋放訂閱。Reset 命令等待對話方塊結果，使用者選擇 Primary 時還原預設值。C++ 在 `OnLoad` 呼叫 `RegisterInt32`，在 `OnEnable` 註冊 `IPluginCommand` 和 `IPluginViewFactory`，保存 `IPluginRegistration` 並於 `OnDisable` 撤銷。

## 範例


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

設定支援 `Int32`、`Boolean`、`String`。於 OnLoad 註冊；於使用中工作階段寫入與重設。設定儲存於 `Plugins/<id>/<name>.json`，名稱不區分大小寫，型別相符時沿用既有值。每個外掛程式最多 128 個設定、32 個觀察者、16 個檢視、16 個導覽項目、64 個命令。

`IHutaoGamePathService.LocateAsync()` 需要 `game-path` 功能和使用中 UI 工作階段。回傳定位路徑；空字串表示未找到。呼叫可能更新主機路徑設定。C# 使用強型別 `Context.GamePath`，C++ 依 IID 查詢及轉換。未知或目前無法使用的服務回傳 null。PrototypeHost 提供測試路徑，正式應用程式使用實際服務。

## 原始碼

- [`samples/CSharpAot`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CSharpAot)
- [`samples/CppCore`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCore)

## 另請參閱

- [API 參考](./PluginSDK2-API.md)
- [外掛程式套件格式](./PluginSDK2-Packages.md)
- [開發 XAML 頁面](./PluginSDK2-Xaml.md)
