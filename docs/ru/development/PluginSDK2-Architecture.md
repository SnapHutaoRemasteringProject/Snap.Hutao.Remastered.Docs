---
title: "Архитектура плагинов"
description: "SDK 2.0 использует Windows Runtime (WinRT) как двоичный интерфейс (ABI) между приложением и плагинами. Плагины C# Native AOT и C++/WinRT используют общий контракт и формат пакета."
dir:
  order: 11
---

# Архитектура плагинов

SDK 2.0 использует Windows Runtime (WinRT) как двоичный интерфейс (ABI) между приложением и плагинами. Плагины C# Native AOT и C++/WinRT используют общий контракт и формат пакета.

## Обзор

MIDL компилирует `HutaoPlugin.idl` в `Contracts.winmd`; CsWinRT Authoring создаёт `Services.winmd`. WinMD описывает интерфейсы, параметры и типы. CsWinRT создаёт проекцию C#, C++/WinRT — заголовки или модули. Native AOT заранее компилирует C# в собственную DLL. Приложение загружает DLL через `LoadLibraryExW` и получает `IHutaoPlugin` через `HutaoPluginCreate`.
```text
HutaoPlugin.idl → MIDL → Contracts.winmd
C# Authoring → Services.winmd
         ↓
CsWinRT / C++/WinRT → native DLL → PluginPack → .hutao
         ↓
Host → HutaoPluginCreate → IHutaoPlugin → IPluginContext
```

## Жизненный цикл

| Член | Описание |
| --- | --- |
| `OnLoad(context)` | Получает контекст, регистрирует значения по умолчанию и начальные расширения. |
| `OnInstall()` | Выполняется при первой установке хеша пакета; идемпотентно инициализирует данные. |
| `OnEnable()` | Регистрирует представления, навигацию и команды; после успеха они доступны. |
| `OnDisable()` | Отменяет расширения, подписки и операции, освобождает объекты сеанса. |
| `OnUninstall()` | Выполняется после OnDisable при удалении активного экземпляра; данные пользователя сохраняются по умолчанию. |

Методы жизненного цикла вызываются в однопоточном апартаменте (STA) интерфейса. После OnLoad при необходимости выполняется OnInstall, затем OnEnable. Отключение отменяет расширения; DLL остаётся отображённой до завершения процесса. Удаление отключённого пакета удаляет файл. При навигации вызывается фабрика представления, перед отсоединением дерева — OnClosing.

## Замечания

Получите диспетчер через `CaptureDispatcher()` (C++: `context.Dispatcher()`) в UI-потоке перед фоновой работой. Обрабатывайте обычные данные в рабочем потоке, выполняйте UI-обработчики через `InvokeAsync`. В асинхронных событиях WinUI C# вызывайте `RunOnUiAsync` из UI-потока для установки контекста синхронизации плагина. У приложения и Native AOT плагина отдельные управляемые среды и контексты синхронизации.

Плагины исполняют собственный код с правами процесса приложения. Декларации возможностей используются для авторизации API, хеши — для проверки целостности. Устанавливайте пакеты доверенных издателей. Читайте ресурсы из `PackageDirectory`, сохраняйте личные данные в `DataDirectory`.

## Исходный код

- [`contracts/HutaoPlugin.idl`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/contracts/HutaoPlugin.idl)
- [`libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK/HutaoPlugin.cs)

## См. также

- [Справочник API](./PluginSDK2-API.md)
- [Формат пакета плагина](./PluginSDK2-Packages.md)
- [Определение служб приложения](./PluginSDK2-Authoring.md)
