---
title: "Определение служб приложения"
description: "Приложение предоставляет службы через открытые интерфейсы WinRT. Сопровождающие определяют интерфейс в отдельном проекте C# Authoring и реализуют разрешение по идентификатору IID."
dir:
  order: 17
---

# Определение служб приложения

Приложение предоставляет службы через открытые интерфейсы WinRT. Сопровождающие определяют интерфейс в отдельном проекте C# Authoring и реализуют разрешение по идентификатору IID.

## Действия

В `contracts/Services` задайте совместимую с WinRT сигнатуру и постоянный GUID. CsWinRT Authoring создаёт Services.winmd, Projection использует его вместе с Contracts.winmd. Приложение разрешает реализацию по IID в PluginHostContext.GetService(Guid), проверяет возможность, сеанс и поток при вызове и преобразует результаты служб в открытые типы. При расширении существующего интерфейса используйте новый интерфейс и IID.


```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64
```

## IHutaoGamePathService

IHutaoGamePathService.LocateAsync требует game-path и активного UI-сеанса. Возвращает найденный путь; пустая строка означает отсутствие результата. Вызов может обновить конфигурацию пути. C# использует Context.GamePath, C++ — запрос по IID и приведение. Неизвестная или недоступная служба возвращает null. PrototypeHost предоставляет тестовый путь, приложение — реальную службу.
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


## Замечания

Получите диспетчер через `CaptureDispatcher()` (C++: `context.Dispatcher()`) в UI-потоке перед фоновой работой. Обрабатывайте обычные данные в рабочем потоке, выполняйте UI-обработчики через `InvokeAsync`. В асинхронных событиях WinUI C# вызывайте `RunOnUiAsync` из UI-потока для установки контекста синхронизации плагина. У приложения и Native AOT плагина отдельные управляемые среды и контексты синхронизации.

## Исходный код

- [`contracts/Services`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services)
- [`libraries/Snap.Hutao.Plugin.Projection`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection)

## См. также

- [Архитектура плагинов](./PluginSDK2-Architecture.md)
- [Справочник API](./PluginSDK2-API.md)
- [Сборка и тестирование плагинов](./PluginSDK2-Testing.md)
