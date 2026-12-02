---
title: "API リファレンス"
description: "ここでは `Snap.Hutao.Plugin.Contracts` のパブリック インターフェイス、C# SDK ラッパー、ホスト サービスについて説明します。シグネチャは IDL と SDK ソースで定義されます。"
order: 13
---

# API リファレンス

ここでは `Snap.Hutao.Plugin.Contracts` のパブリック インターフェイス、C# SDK ラッパー、ホスト サービスについて説明します。シグネチャは IDL と SDK ソースで定義されます。

## 概要

| メンバー | 説明 |
| --- | --- |
| [IPluginAction](#ipluginaction) | UI ディスパッチャーで同期操作を実行します。 |
| [IPluginCommand](#iplugincommand) | 登録済みコマンドを実行します。 |
| [IPluginView](#ipluginview) | UIElement とビュー終了コールバックを提供します。 |
| [IPluginViewFactory](#ipluginviewfactory) | ID でビューを生成します。 |
| [IPluginRegistration](#ipluginregistration) | 登録または購読を解除します。 |
| [IPluginSettingObserver](#ipluginsettingobserver) | 永続設定の変更を受信します。 |
| [IPluginSettings](#ipluginsettings) | 設定の登録、読み取り、書き込み、リセット、監視。 |
| [IPluginNotifications](#ipluginnotifications) | ホスト通知を表示します。 |
| [IPluginDispatcher](#iplugindispatcher) | スレッド アクセスを確認し、操作をディスパッチします。 |
| [IPluginDialogs](#iplugindialogs) | メッセージ ダイアログを表示し、選択結果を返します。 |
| [IPluginContributions](#iplugincontributions) | コマンド、ナビゲーション項目、ビュー ファクトリを登録します。 |
| [IPluginUi](#ipluginui) | ルース XAML を読み込みまたは解析します。 |
| [IPluginContext](#iplugincontext) | プラグインのメタデータ、ディレクトリ、ホスト サービスを提供します。 |
| [IHutaoPlugin](#ihutaoplugin) | プラグイン インスタンスのライフサイクルを定義します。 |

## HutaoPluginCreate

エントリは ABI major と出力ポインターを受け取ります。成功時は HRESULT S_OK と所有参照 1 つの IInspectable を返し、ホストが IHutaoPlugin を取得して参照を解放します。C++ は hutao::plugin::create&lt;T&gt;、C# は PluginExport.Create&lt;T&gt; を使用し、失敗を HRESULT に変換します。

```cpp
HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, IInspectable** plugin);
```


## IPluginAction

UI ディスパッチャーで同期操作を実行します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d451`

```cpp
interface IPluginAction
{
    void Invoke();
}
```

Invoke はディスパッチャー スレッドで同期実行します。戻ると InvokeAsync が完了します。アパートメント間のコールバックは agile 実装を使用します。

## IPluginCommand

登録済みコマンドを実行します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d452`

```cpp
interface IPluginCommand
{
    Windows.Foundation.IAsyncAction ExecuteAsync(String commandId);
}
```

commandId は登録済みローカル ID、ExecuteAsync はコマンド全体の IAsyncAction を返します。ホストは待機し、終了時に実行中の処理を追跡します。

## IPluginView

UIElement とビュー終了コールバックを提供します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d453`

```cpp
interface IPluginView
{
    Microsoft.UI.Xaml.UIElement Element { get; };
    void OnClosing();
}
```

Element は独立したビジュアル ツリーの UIElement を返します。OnClosing は取り外し前に実行し、購読解除、監視解除、ページ処理のキャンセルを行います。

## IPluginViewFactory

ID でビューを生成します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d454`

```cpp
interface IPluginViewFactory
{
    IPluginView CreateView(String viewId);
}
```

## IPluginRegistration

登録または購読を解除します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d455`

```cpp
interface IPluginRegistration
{
    void Revoke();
}
```

Revoke は UI STA で登録を解除し、冪等です。C# では IDisposable.Dispose に対応します。

## IPluginSettingObserver

永続設定の変更を受信します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d456`

```cpp
interface IPluginSettingObserver
{
    void OnChanged(String name);
}
```

## IPluginSettings

設定の登録、読み取り、書き込み、リセット、監視。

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

Register の name はローカル キー、defaultValue は既定値、description は設定管理ページに表示されます。Get はキャッシュ値、SetAsync はアクティブ セッションで保存と通知、ResetAsync は既定値復元、Subscribe は解除ハンドルを返します。

## IPluginNotifications

ホスト通知を表示します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d458`

```cpp
interface IPluginNotifications
{
    void Show(NotificationKind kind, String message);
}
```

kind は通知レベル、message は表示文字列です。notifications が必要で、有効化中はバッファーに保持して成功後に表示します。

## IPluginDispatcher

スレッド アクセスを確認し、操作をディスパッチします。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d459`

```cpp
interface IPluginDispatcher
{
    Boolean HasThreadAccess { get; };
    Windows.Foundation.IAsyncAction InvokeAsync(IPluginAction action);
}
```

HasThreadAccess は現在スレッドの UI アクセスを示します。UI でディスパッチャーを取得し、ワーカーから InvokeAsync(action) を呼び出します。完了は action の終了を示します。

## IPluginDialogs

メッセージ ダイアログを表示し、選択結果を返します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45a`

```cpp
interface IPluginDialogs
{
    Windows.Foundation.IAsyncOperation<DialogResult> ShowMessageAsync(String title, String message, String primaryText, String secondaryText);
}
```

title と message は内容、primaryText と secondaryText はボタン文字列です。結果は Primary、Secondary、None。dialogs、アクティブ UI セッション、XamlRoot が必要で、同時に 1 ダイアログを表示します。

## IPluginContributions

コマンド、ナビゲーション項目、ビュー ファクトリを登録します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45b`

```cpp
interface IPluginContributions
{
    IPluginRegistration RegisterCommand(String commandId, String title, IPluginCommand command);
    IPluginRegistration RegisterNavigationItem(String itemId, String title, String iconGlyph, String viewId);
    IPluginRegistration RegisterView(String viewId, IPluginViewFactory factory);
}
```

OnLoad または OnEnable で登録します。viewId は同一プラグインのファクトリ、itemId と commandId は各集合で一意です。ローカル ID は大文字小文字を区別せず 1–64 文字、先頭は ASCII 英数字、残りは英数字、ピリオド、アンダースコア、ハイフンです。タイトルは 1–128 文字、iconGlyph は Unicode スカラー 1 つまたは空文字列です。

## IPluginUi

ルース XAML を読み込みまたは解析します。

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45c`

```cpp
interface IPluginUi
{
    Microsoft.UI.Xaml.UIElement LoadXaml(String relativePath);
    Microsoft.UI.Xaml.UIElement ParseXaml(String markup);
}
```

xaml と loose モードが必要です。LoadXaml はマニフェストに記載された相対 `.xaml` パス、ParseXaml は最大 1 MiB のマークアップを解析します。ホスト可能な UIElement を返します。

## IPluginContext

プラグインのメタデータ、ディレクトリ、ホスト サービスを提供します。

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

AbiMajor と ApiMinor は 1 と 0 を返します。GetService(serviceId) は公開 IID の実装または null を返し、呼び出し時に機能、スレッド、セッションを確認します。Log は notifications とは独立して診断を記録します。

## IHutaoPlugin

プラグイン インスタンスのライフサイクルを定義します。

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
IHutaoGamePathService.LocateAsync は game-path とアクティブな UI セッションを必要とします。検出されたパスを返し、空文字列は未検出を示します。ホストのパス設定が更新される場合があります。C# は Context.GamePath、C++ は IID による取得とキャストを使用します。不明または利用できないサービスは null を返します。PrototypeHost はテスト用パス、本体は実際のサービスを使用します。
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

| メンバー | WinRT |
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


## 解説

設定は Int32、Boolean、String をサポートします。OnLoad で登録し、アクティブ セッションで書き込み・リセットします。`Plugins/<id>/<name>.json` に保存され、名前は大文字小文字を区別せず、型が一致する既存値を再利用します。上限は設定 128、オブザーバー 32、ビュー 16、ナビゲーション項目 16、コマンド 64 です。

ホストは UI シングルスレッド アパートメント (STA) でライフサイクルを実行します。OnLoad の成功後に必要に応じて OnInstall、続いて OnEnable を呼び出します。無効化で拡張を解除し、DLL はプロセス終了までマップされたままです。無効なパッケージのアンインストールではファイルを削除します。ナビゲーション時にビューを生成し、離れる際に OnClosing を呼び出してツリーを切り離します。

UI スレッドで `CaptureDispatcher()`（C++ は `context.Dispatcher()`）を取得してからバックグラウンド処理を開始します。ワーカーで通常のデータを処理し、`InvokeAsync` で UI コールバックを実行します。C# の WinUI 非同期イベントでは UI スレッドから `RunOnUiAsync` を呼び出して同期コンテキストを設定します。ホストと Native AOT プラグインは別々のマネージド ランタイムと同期コンテキストを持ちます。

プラグインはホスト プロセスの権限でネイティブ コードを実行します。機能宣言は SDK サービスの認可に、ダイジェストは整合性検証に使用されます。信頼できる発行元のパッケージを使用してください。`PackageDirectory` からリソースを読み、`DataDirectory` に永続データを保存します。

## ソース コード

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs)
- [`contracts/Services/IHutaoGamePathService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs)

## 関連項目

- [プラグインのアーキテクチャ](./PluginSDK2-Architecture.md)
- [プラグインに機能を追加する](./PluginSDK2-Cookbook.md)
- [プラグイン パッケージ形式](./PluginSDK2-Packages.md)
- [ホスト サービスを定義する](./PluginSDK2-Authoring.md)
