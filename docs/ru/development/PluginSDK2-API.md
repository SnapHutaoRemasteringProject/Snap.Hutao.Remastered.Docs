---
title: "Справочник API"
description: "В справочнике описаны открытые интерфейсы `Snap.Hutao.Plugin.Contracts`, их оболочки C# и службы приложения. Сигнатуры определены в IDL и исходном коде SDK."
order: 13
---

# Справочник API

В справочнике описаны открытые интерфейсы `Snap.Hutao.Plugin.Contracts`, их оболочки C# и службы приложения. Сигнатуры определены в IDL и исходном коде SDK.

## Обзор

| Член | Описание |
| --- | --- |
| [IPluginAction](#ipluginaction) | Выполняет синхронное действие в UI-диспетчере. |
| [IPluginCommand](#iplugincommand) | Выполняет зарегистрированную команду. |
| [IPluginView](#ipluginview) | Предоставляет UIElement и обработчик закрытия. |
| [IPluginViewFactory](#ipluginviewfactory) | Создаёт представление по ID. |
| [IPluginRegistration](#ipluginregistration) | Отзывает регистрацию или подписку. |
| [IPluginSettingObserver](#ipluginsettingobserver) | Получает уведомления об изменениях сохранённых настроек. |
| [IPluginSettings](#ipluginsettings) | Регистрирует, читает, записывает, сбрасывает и наблюдает настройки. |
| [IPluginNotifications](#ipluginnotifications) | Показывает уведомление приложения. |
| [IPluginDispatcher](#iplugindispatcher) | Проверяет доступ к потоку и диспетчеризует действия. |
| [IPluginDialogs](#iplugindialogs) | Показывает диалог и возвращает результат выбора. |
| [IPluginContributions](#iplugincontributions) | Регистрирует команды, навигацию и фабрики представлений. |
| [IPluginUi](#ipluginui) | Загружает или разбирает свободный XAML. |
| [IPluginContext](#iplugincontext) | Предоставляет метаданные, каталоги и службы приложения. |
| [IHutaoPlugin](#ihutaoplugin) | Определяет жизненный цикл экземпляра плагина. |

## HutaoPluginCreate

Вход принимает ABI major и выходной указатель. При успехе возвращает HRESULT S_OK и IInspectable с одной принадлежащей ссылкой; приложение запрашивает IHutaoPlugin и освобождает ссылку. C++ использует hutao::plugin::create&lt;T&gt;, C# — PluginExport.Create&lt;T&gt;; ошибки преобразуются в HRESULT.

```cpp
HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, IInspectable** plugin);
```


## IPluginAction

Выполняет синхронное действие в UI-диспетчере.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d451`

```cpp
interface IPluginAction
{
    void Invoke();
}
```

Invoke синхронно выполняется в потоке диспетчера. InvokeAsync завершается после возврата; для межапартаментных вызовов используйте agile-реализацию.

## IPluginCommand

Выполняет зарегистрированную команду.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d452`

```cpp
interface IPluginCommand
{
    Windows.Foundation.IAsyncAction ExecuteAsync(String commandId);
}
```

commandId — зарегистрированный локальный ID; ExecuteAsync возвращает IAsyncAction всей команды. Приложение ожидает завершения и отслеживает операции при закрытии.

## IPluginView

Предоставляет UIElement и обработчик закрытия.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d453`

```cpp
interface IPluginView
{
    Microsoft.UI.Xaml.UIElement Element { get; };
    void OnClosing();
}
```

Element возвращает UIElement с собственным деревом. OnClosing вызывается перед удалением; освободите события, наблюдателей и работу страницы.

## IPluginViewFactory

Создаёт представление по ID.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d454`

```cpp
interface IPluginViewFactory
{
    IPluginView CreateView(String viewId);
}
```

## IPluginRegistration

Отзывает регистрацию или подписку.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d455`

```cpp
interface IPluginRegistration
{
    void Revoke();
}
```

Revoke идемпотентно отзывает регистрацию в UI STA. Эквивалент C# — IDisposable.Dispose.

## IPluginSettingObserver

Получает уведомления об изменениях сохранённых настроек.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d456`

```cpp
interface IPluginSettingObserver
{
    void OnChanged(String name);
}
```

## IPluginSettings

Регистрирует, читает, записывает, сбрасывает и наблюдает настройки.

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

В Register name — локальный ключ, defaultValue — значение по умолчанию, description — описание в настройках. Get возвращает кеш, SetAsync сохраняет и уведомляет в активном сеансе, ResetAsync восстанавливает значение, Subscribe возвращает дескриптор подписки.

## IPluginNotifications

Показывает уведомление приложения.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d458`

```cpp
interface IPluginNotifications
{
    void Show(NotificationKind kind, String message);
}
```

kind определяет уровень, message — текст. Требуется notifications; во время активации сообщения буферизуются до успеха.

## IPluginDispatcher

Проверяет доступ к потоку и диспетчеризует действия.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d459`

```cpp
interface IPluginDispatcher
{
    Boolean HasThreadAccess { get; };
    Windows.Foundation.IAsyncAction InvokeAsync(IPluginAction action);
}
```

HasThreadAccess показывает доступ текущего потока к UI. Получите диспетчер на UI, затем вызовите InvokeAsync(action) из рабочего потока; завершение означает завершение действия.

## IPluginDialogs

Показывает диалог и возвращает результат выбора.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45a`

```cpp
interface IPluginDialogs
{
    Windows.Foundation.IAsyncOperation<DialogResult> ShowMessageAsync(String title, String message, String primaryText, String secondaryText);
}
```

title и message задают содержимое, primaryText и secondaryText — кнопки. Результат Primary, Secondary или None. Требуются dialogs, активный UI-сеанс и XamlRoot; один диалог SDK на плагин одновременно.

## IPluginContributions

Регистрирует команды, навигацию и фабрики представлений.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45b`

```cpp
interface IPluginContributions
{
    IPluginRegistration RegisterCommand(String commandId, String title, IPluginCommand command);
    IPluginRegistration RegisterNavigationItem(String itemId, String title, String iconGlyph, String viewId);
    IPluginRegistration RegisterView(String viewId, IPluginViewFactory factory);
}
```

Регистрируйте в OnLoad или OnEnable. viewId ссылается на фабрику того же плагина; itemId и commandId уникальны в своих множествах. Локальные ID регистронезависимы, 1–64 символа, начинаются с ASCII буквы или цифры; допустимы буквы, цифры, точки, подчёркивания и дефисы. Заголовок 1–128 символов, iconGlyph — один Unicode scalar или пустая строка.

## IPluginUi

Загружает или разбирает свободный XAML.

IID: `790c6149-9ca4-4ec0-a1f7-71cfbe03d45c`

```cpp
interface IPluginUi
{
    Microsoft.UI.Xaml.UIElement LoadXaml(String relativePath);
    Microsoft.UI.Xaml.UIElement ParseXaml(String markup);
}
```

Требуется xaml и режим loose. LoadXaml читает относительный `.xaml` из манифеста; ParseXaml разбирает разметку до 1 МиБ. Возвращает UIElement для размещения.

## IPluginContext

Предоставляет метаданные, каталоги и службы приложения.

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

AbiMajor и ApiMinor возвращают 1 и 0. GetService(serviceId) возвращает реализацию открытого IID или null; вызовы проверяют возможность, поток и сеанс. Log записывает диагностику независимо от notifications.

## IHutaoPlugin

Определяет жизненный цикл экземпляра плагина.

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

## PluginContext (C#)

| Член | WinRT |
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


## Замечания

Настройки поддерживают Int32, Boolean и String. Регистрация выполняется в OnLoad, запись и сброс — в активном сеансе. Значения хранятся в `Plugins/<id>/<name>.json`; имена регистронезависимы, значения совпадающего типа сохраняются. Лимиты: 128 настроек, 32 наблюдателя, 16 представлений, 16 элементов навигации, 64 команды.

Методы жизненного цикла вызываются в однопоточном апартаменте (STA) интерфейса. После OnLoad при необходимости выполняется OnInstall, затем OnEnable. Отключение отменяет расширения; DLL остаётся отображённой до завершения процесса. Удаление отключённого пакета удаляет файл. При навигации вызывается фабрика представления, перед отсоединением дерева — OnClosing.

Получите диспетчер через `CaptureDispatcher()` (C++: `context.Dispatcher()`) в UI-потоке перед фоновой работой. Обрабатывайте обычные данные в рабочем потоке, выполняйте UI-обработчики через `InvokeAsync`. В асинхронных событиях WinUI C# вызывайте `RunOnUiAsync` из UI-потока для установки контекста синхронизации плагина. У приложения и Native AOT плагина отдельные управляемые среды и контексты синхронизации.

Плагины исполняют собственный код с правами процесса приложения. Декларации возможностей используются для авторизации API, хеши — для проверки целостности. Устанавливайте пакеты доверенных издателей. Читайте ресурсы из `PackageDirectory`, сохраняйте личные данные в `DataDirectory`.

## Исходный код

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginContext.cs)
- [`libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/PluginSettings.cs)
- [`contracts/Services/IHutaoGamePathService.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs)

## См. также

- [Архитектура плагинов](./PluginSDK2-Architecture.md)
- [Добавление функций плагина](./PluginSDK2-Cookbook.md)
- [Формат пакета плагина](./PluginSDK2-Packages.md)
- [Определение служб приложения](./PluginSDK2-Authoring.md)
