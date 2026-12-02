---
title: "Переход с SDK 1.x"
description: "SDK 2.0 переводит модель загрузки управляемых сборок SDK 1.x на собственные DLL и контракты WinRT. Перенесите бизнес-логику, ресурсы и данные в новый шаблон."
dir:
  order: 16
---

# Переход с SDK 1.x

SDK 2.0 переводит модель загрузки управляемых сборок SDK 1.x на собственные DLL и контракты WinRT. Перенесите бизнес-логику, ресурсы и данные в новый шаблон.

## Действия

Создайте проект из шаблона SDK 2.0, сохраните ID, имена и типы настроек. Перенесите логику и ресурсы, замените обращения к приложению по таблице. C# публикуется как Native AOT DLL (`NativeLib=Shared`), C++ создаёт DLL линкером.

| SDK 1.x | SDK 2.0 |
| --- | --- |
| `PluginMain / AssemblyLoadContext` | `HutaoPluginCreate + IHutaoPlugin` |
| `ProjectReference / IServiceProvider` | `SDK projection / IPluginContext.GetService` |
| `GenerateHutaoPlugin` | `Build / NativeAot Publish + Pack-Plugin.ps1` |
| `PluginSetting<T> / IPluginService` | `Context.Settings.Register + PluginSetting<T>` |
| `MainView / NavigationViewItem / Harmony` | `RegisterView + RegisterNavigationItem` |
| `PluginScopedPage / .hxaml` | `PluginView / .xaml / LoadXaml` |
| `IMessenger / InfoBarMessage` | `Context.Notify` |
| `ITaskContext` | `CaptureDispatcher / InvokeAsync / RunOnUiAsync` |
| `inject/` | `manifest.gameLibraries + game-libraries` |
| `C# dynamic scripts` | `Native AOT / C++ plugin` |
| `ALC unload` | `Disable + restart` |


## Примеры


```csharp
private PluginSetting<int> counter = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Counter setting");
}

public override void OnEnable()
{
    Context.RegisterCommand("increment", "Increment", async () =>
    {
        await counter.SetValueAsync(counter.Value + 1);
        Context.Notify(NotificationKind.Success, "Counter updated");
    });
}
```

Удалите старый плагин, сохранив `Plugins/<id>`. Установите новый пакет с тем же ID, проверьте настройки, страницы, команды и уведомления, затем отключение, повторное включение и перезапуск. Функции, зависевшие от внутренних реализаций, переработайте на открытых контрактах; для нового сервиса используйте руководство по службам.

## Исходный код

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## См. также

- [Создание первого плагина](./PluginSDK2-GettingStarted.md)
- [Добавление функций плагина](./PluginSDK2-Cookbook.md)
- [Формат пакета плагина](./PluginSDK2-Packages.md)
