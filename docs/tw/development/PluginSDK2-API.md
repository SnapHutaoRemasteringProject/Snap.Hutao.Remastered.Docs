---
title: "API 參考"
description: "本節介紹 `Snap.Hutao.Plugin.Contracts` 的公用介面、C# SDK 包裝及業務服務。介面簽章以 IDL 和 SDK 原始碼為準。"
order: 13
---

# API 參考

本節介紹 `Snap.Hutao.Plugin.Contracts` 的公用介面、C# SDK 包裝及業務服務。介面簽章以 IDL 和 SDK 原始碼為準。

## 概觀

| 成員 | 描述 |
| --- | --- |
| [IPluginAction](#ipluginaction) | 在 UI 發送器上執行同步操作。 |
| [IPluginCommand](#iplugincommand) | 執行已註冊命令。 |
| [IPluginView](#ipluginview) | 提供 UIElement 與檢視關閉回呼。 |
| [IPluginViewFactory](#ipluginviewfactory) | 依檢視 ID 建立新檢視。 |
| [IPluginRegistration](#ipluginregistration) | 撤銷註冊或訂閱。 |
| [IPluginSettingObserver](#ipluginsettingobserver) | 接收已儲存設定的變更。 |
| [IPluginSettings](#ipluginsettings) | 註冊、讀取、非同步寫入、重設及訂閱設定。 |
| [IPluginNotifications](#ipluginnotifications) | 顯示主機通知。 |
| [IPluginDispatcher](#iplugindispatcher) | 查詢執行緒存取權限並發送操作。 |
| [IPluginDialogs](#iplugindialogs) | 顯示訊息對話方塊並回傳選擇結果。 |
| [IPluginContributions](#iplugincontributions) | 註冊命令、導覽項目和檢視處理站。 |
| [IPluginUi](#ipluginui) | 載入或剖析鬆散 XAML。 |
| [IPluginContext](#iplugincontext) | 提供外掛程式中繼資料、目錄及主機服務。 |
| [IHutaoPlugin](#ihutaoplugin) | 定義外掛程式執行個體的生命週期。 |

## HutaoPluginCreate

進入點接收 ABI major 與輸出指標。成功回傳 HRESULT `S_OK`，輸出持有一個參考的 IInspectable；主機以 QueryInterface 取得 IHutaoPlugin 並負責釋放參考。C++ 使用 `hutao::plugin::create<T>`，C# 使用 `PluginExport.Create<T>`；輔助進入點將失敗轉為 HRESULT。

```cpp
HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, IInspectable** plugin);
```


## IPluginAction

在 UI 發送器上執行同步操作。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d451`

```cpp
interface IPluginAction
{
    void Invoke();
}
```

`Invoke` 在發送器執行緒同步執行。回呼傳回後 `IPluginDispatcher.InvokeAsync` 完成；跨 apartment 的回呼使用 agile 實作。

## IPluginCommand

執行已註冊命令。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d452`

```cpp
interface IPluginCommand
{
    Windows.Foundation.IAsyncAction ExecuteAsync(String commandId);
}
```

`commandId` 為註冊時的區域 ID；`ExecuteAsync` 回傳代表完整命令的 IAsyncAction。主機等候作業並於關閉階段追蹤工作。

## IPluginView

提供 UIElement 與檢視關閉回呼。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d453`

```cpp
interface IPluginView
{
    Microsoft.UI.Xaml.UIElement Element { get; };
    void OnClosing();
}
```

`Element` 回傳獨立視覺樹的 UIElement。`OnClosing` 在移除控制項前執行，解除事件、釋放觀察者並取消頁面工作。

## IPluginViewFactory

依檢視 ID 建立新檢視。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d454`

```cpp
interface IPluginViewFactory
{
    IPluginView CreateView(String viewId);
}
```

## IPluginRegistration

撤銷註冊或訂閱。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d455`

```cpp
interface IPluginRegistration
{
    void Revoke();
}
```

`Revoke` 於 UI STA 撤銷註冊；重複呼叫保持撤銷狀態。C# 對應 IDisposable.Dispose。

## IPluginSettingObserver

接收已儲存設定的變更。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d456`

```cpp
interface IPluginSettingObserver
{
    void OnChanged(String name);
}
```

## IPluginSettings

註冊、讀取、非同步寫入、重設及訂閱設定。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d457`

```cpp
interface IPluginSettings
{
    void RegisterInt32(String name, Int32 defaultValue, String description);
    void RegisterBoolean(String name, Boolean defaultValue, String description);
    void RegisterString(String name, String defaultValue, String description);
    Int32 GetInt32(String name);
    Boolean GetBoolean(String name);
    String GetString(String name);
    Windows.Foundation.IAsyncAction SetInt32Async(String name, Int32 newValue);
    Windows.Foundation.IAsyncAction SetBooleanAsync(String name, Boolean newValue);
    Windows.Foundation.IAsyncAction SetStringAsync(String name, String newValue);
    Windows.Foundation.IAsyncAction ResetAsync(String name);
    IPluginRegistration Subscribe(IPluginSettingObserver observer);
}
```

Register 的 `name` 為區域索引鍵，`defaultValue` 為預設值，`description` 顯示於設定管理頁。Get 回傳快取；SetAsync 於使用中工作階段儲存並通知；ResetAsync 還原預設值；Subscribe 回傳撤銷控制代碼。

## IPluginNotifications

顯示主機通知。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d458`

```cpp
interface IPluginNotifications
{
    void Show(NotificationKind kind, String message);
}
```

`kind` 決定層級，`message` 為顯示文字。需要 notifications；啟用過程暫存通知，成功後顯示。

## IPluginDispatcher

查詢執行緒存取權限並發送操作。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d459`

```cpp
interface IPluginDispatcher
{
    Boolean HasThreadAccess { get; };
    Windows.Foundation.IAsyncAction InvokeAsync(IPluginAction action);
}
```

`HasThreadAccess` 表示目前執行緒的 UI 存取權限。先在 UI 取得發送器，再於背景呼叫 `InvokeAsync(action)`；完成代表 action 執行完成。

## IPluginDialogs

顯示訊息對話方塊並回傳選擇結果。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45a`

```cpp
interface IPluginDialogs
{
    Windows.Foundation.IAsyncOperation<DialogResult> ShowMessageAsync(String title, String message, String primaryText, String secondaryText);
}
```

`title`、`message` 為標題與本文，`primaryText`、`secondaryText` 為按鈕文字。結果為 Primary、Secondary 或 None。需要 dialogs、使用中 UI 工作階段與可用 XamlRoot；每個外掛程式同時顯示一個 SDK 對話方塊。

## IPluginContributions

註冊命令、導覽項目和檢視處理站。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45b`

```cpp
interface IPluginContributions
{
    IPluginRegistration RegisterCommand(String commandId, String title, IPluginCommand command);
    IPluginRegistration RegisterNavigationItem(String itemId, String title, String iconGlyph, String viewId);
    IPluginRegistration RegisterView(String viewId, IPluginViewFactory factory);
}
```

註冊於 OnLoad 或 OnEnable。`viewId` 參照同一外掛程式的處理站；itemId、commandId 各自唯一。區域 ID 長度 1–64，首字元為 ASCII 字母或數字，其餘可用字母、數字、點、底線及連字號；不區分大小寫。標題 1–128 字元，iconGlyph 為一個 Unicode scalar 或空字串。

## IPluginUi

載入或剖析鬆散 XAML。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45c`

```cpp
interface IPluginUi
{
    Microsoft.UI.Xaml.UIElement LoadXaml(String relativePath);
    Microsoft.UI.Xaml.UIElement ParseXaml(String markup);
}
```

需要 xaml 功能及 loose 模式。LoadXaml 讀取資訊清單登錄的相對 `.xaml` 路徑，ParseXaml 剖析字串（最大 1 MiB）。回傳可掛載 UIElement。

## IPluginContext

提供外掛程式中繼資料、目錄及主機服務。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45d`

```cpp
interface IPluginContext
{
    String PluginId { get; };
    String PluginName { get; };
    String PluginVersion { get; };
    String PackageDirectory { get; };
    String DataDirectory { get; };
    UInt32 AbiMajor { get; };
    UInt32 ApiMinor { get; };
    IPluginSettings Settings { get; };
    IPluginNotifications Notifications { get; };
    IPluginDispatcher Dispatcher { get; };
    IPluginDialogs Dialogs { get; };
    IPluginContributions Contributions { get; };
    IPluginUi Ui { get; };
    void Log(NotificationKind severity, String message);
    Object GetService(Guid serviceId);
}
```

`AbiMajor` 與 `ApiMinor` 回傳 1 和 0。`GetService(serviceId)` 查詢公用 IID，回傳實作物件或 null；服務呼叫仍經功能、執行緒及工作階段檢查。`Log` 寫入主機記錄，獨立於 notifications 功能。

## IHutaoPlugin

定義外掛程式執行個體的生命週期。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45e`

```cpp
interface IHutaoPlugin
{
    void OnLoad(IPluginContext context);
    void OnInstall();
    void OnEnable();
    void OnDisable();
    void OnUninstall();
}
```

## NotificationKind / DialogResult

```cpp
enum NotificationKind { Information = 0, Success = 1, Warning = 2, Error = 3 };
enum DialogResult { None = 0, Primary = 1, Secondary = 2 };
```

## IHutaoGamePathService
`IHutaoGamePathService.LocateAsync()` 需要 `game-path` 功能和使用中 UI 工作階段。回傳定位路徑；空字串表示未找到。呼叫可能更新主機路徑設定。C# 使用強型別 `Context.GamePath`，C++ 依 IID 查詢及轉換。未知或目前無法使用的服務回傳 null。PrototypeHost 提供測試路徑，正式應用程式使用實際服務。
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

## PluginContext (C#)

| 成員 | WinRT |
| --- | --- |
| `PluginId / PluginName / PluginVersion / PackageDirectory / DataDirectory / ApiMinor` | `IPluginContext` |
| `Settings / PluginSetting<T>` | `IPluginSettings` |
| `Log(kind, message)` | `IPluginContext.Log` |
| `Notify(kind, message)` | `IPluginNotifications.Show` |
| `ShowMessageAsync(title, message, primaryText, secondaryText)` | `IPluginDialogs.ShowMessageAsync` |
| `RegisterView / RegisterNavigationItem / RegisterCommand` | `IPluginContributions` |
| `LoadXaml / ParseXaml` | `IPluginUi` |
| `CaptureDispatcher / InvokeAsync / RunOnUiAsync / HasThreadAccess` | `IPluginDispatcher` |
| `GamePath` | `IPluginContext.GetService` |


## 備註

設定支援 `Int32`、`Boolean`、`String`。於 OnLoad 註冊；於使用中工作階段寫入與重設。設定儲存於 `Plugins/<id>/<name>.json`，名稱不區分大小寫，型別相符時沿用既有值。每個外掛程式最多 128 個設定、32 個觀察者、16 個檢視、16 個導覽項目、64 個命令。

生命週期由主機 UI STA（單執行緒 Apartment）呼叫。`OnLoad` 成功後可執行 `OnInstall`，接著呼叫 `OnEnable`。停用時主機撤銷貢獻；DLL 對應保留至處理程序結束。解除安裝已停用套件時移除套件檔案。檢視處理站依導覽要求建立 UI，離開時主機呼叫 `OnClosing` 再移除控制項樹狀結構。

在 UI 執行緒取得 `CaptureDispatcher()`（C++ 為 `context.Dispatcher()`），將發送器保存至背景工作。背景處理一般資料，透過 `InvokeAsync` 在 UI 執行回呼。C# WinUI 非同步事件使用 `RunOnUiAsync` 建立外掛程式執行階段的同步內容；由 UI 執行緒進入。主機與 Native AOT 外掛程式各有 Managed 執行階段和同步內容。

外掛程式以主機處理程序權限執行原生程式碼。功能宣告用於 SDK 服務授權檢查；檔案雜湊用於完整性驗證。安裝來自可信任發行者的套件。以 `PackageDirectory` 讀取資源，以 `DataDirectory` 保存私人持續性檔案。

## 原始碼

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs)
- [`contracts/Services/IHutaoGamePathService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs)

## 另請參閱

- [外掛程式架構](./PluginSDK2-Architecture.md)
- [新增外掛程式功能](./PluginSDK2-Cookbook.md)
- [外掛程式套件格式](./PluginSDK2-Packages.md)
- [定義主機服務](./PluginSDK2-Authoring.md)
