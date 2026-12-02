---
title: "ホスト サービスを定義する"
description: "ホストは公開 WinRT インターフェイスを介してサービスを提供します。メンテナーは独立した C# Authoring プロジェクトでインターフェイスを定義し、IID (インターフェイス識別子) で解決します。"
dir:
  order: 17
---

# ホスト サービスを定義する

ホストは公開 WinRT インターフェイスを介してサービスを提供します。メンテナーは独立した C# Authoring プロジェクトでインターフェイスを定義し、IID (インターフェイス識別子) で解決します。

## 手順

`contracts/Services` で WinRT 互換のシグネチャと永続 GUID を定義します。CsWinRT Authoring が Services.winmd を生成し、Projection が Contracts.winmd と共に使用します。ホストは PluginHostContext.GetService(Guid) で IID を解決し、呼び出し時に機能、セッション、スレッドを検証して既存のサービスを公開型に変換します。レイアウトを拡張する際は新しいインターフェイスと IID を使用します。


```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64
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


## 解説

UI スレッドで `CaptureDispatcher()`（C++ は `context.Dispatcher()`）を取得してからバックグラウンド処理を開始します。ワーカーで通常のデータを処理し、`InvokeAsync` で UI コールバックを実行します。C# の WinUI 非同期イベントでは UI スレッドから `RunOnUiAsync` を呼び出して同期コンテキストを設定します。ホストと Native AOT プラグインは別々のマネージド ランタイムと同期コンテキストを持ちます。

## ソース コード

- [`contracts/Services`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services)
- [`libraries/Snap.Hutao.Plugin.Projection`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection)

## 関連項目

- [プラグインのアーキテクチャ](./PluginSDK2-Architecture.md)
- [API リファレンス](./PluginSDK2-API.md)
- [プラグインをビルドしてテストする](./PluginSDK2-Testing.md)
