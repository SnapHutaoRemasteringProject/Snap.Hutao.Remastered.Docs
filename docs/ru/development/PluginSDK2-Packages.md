---
title: "Формат пакета плагина"
description: "Пакет `.hutao` — это ZIP-архив. Корневой `manifest.json` содержит идентификатор, версию, среду выполнения, возможности и контрольные суммы SHA-256 файлов."
dir:
  order: 14
---

# Формат пакета плагина

Пакет `.hutao` — это ZIP-архив. Корневой `manifest.json` содержит идентификатор, версию, среду выполнения, возможности и контрольные суммы SHA-256 файлов.

## Примеры

Отредактируйте `manifest.template.json`. Упаковщик считывает каталог подготовки, формирует записи `files` (path, sha256) для обычных файлов и записывает `manifest.json` в корень архива. Ниже манифест шаблона C# с компилируемым XAML.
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

## Требования

| Член | Type / value | Описание |
| --- | --- | --- |
| `schemaVersion` | `2` | Версия формата манифеста. |
| `id` | `1–128 ASCII; [A-Za-z0-9][A-Za-z0-9._-]*` | Постоянный регистронезависимый ID. Применяются правила путей и имён устройств Windows. |
| `name` | `1–128` | Отображаемое имя. |
| `version` | `major / minor / patch: Int32 ≥ 0` | Версия выпуска плагина. |
| `author` | `1–16 × 1–128` | Массив имён авторов. |
| `description` | `String ≤ 4096` | Описание плагина. |
| `iconPath` | `relative path` | Необязательный файл значка. |
| `api` | `major: 1, minMinor: 0` | Версия ABI приложения. |
| `minHostVersion` | `major.minor.patch` | Минимальная версия приложения. |
| `runtime` | `winrt-native / x64 / bin/x64/*.dll` | Тип среды, архитектура и входная DLL. |
| `ui.mode` | `none / programmatic / loose / compiled` | Режим построения страниц. |
| `ui.metadataProvider` | `runtimeclass name` | Полное имя поставщика метаданных WinRT для compiled. |
| `capabilities` | `String[]` | Набор запрашиваемых возможностей SDK. |
| `gameLibraries` | `inject/*.dll (≤16)` | Объявленные игровые библиотеки с возможностью game-libraries. |
| `files` | `{ path, sha256 }[]` | Список файлов упаковщика; SHA-256 содержит 64 строчные шестнадцатеричные цифры. |

| Возможность | WinRT | C# |
| --- | --- | --- |
| `settings` | `IPluginSettings` | `Context.Settings` |
| `notifications` | `IPluginNotifications` | `Context.Notify` |
| `navigation` | `IPluginContributions.RegisterView / RegisterNavigationItem` | `Context.RegisterView / RegisterNavigationItem` |
| `commands` | `IPluginContributions.RegisterCommand` | `Context.RegisterCommand` |
| `dialogs` | `IPluginDialogs` | `Context.ShowMessageAsync` |
| `xaml` | `IPluginUi` | `Context.LoadXaml / ParseXaml` |
| `game-path` | `IHutaoGamePathService` | `Context.GamePath` |
| `game-libraries` | `manifest.gameLibraries` | `manifest.gameLibraries` |

Используйте относительные пути с `/` и собственную PE DLL x64. Максимум 1024 символа пути, 255 на сегмент. Лимиты: ZIP 256 МиБ, запись 256 МиБ, общий размер 512 МиБ, 4096 записей, манифест 256 КиБ, XAML 1 МиБ, значок 4 МиБ. Для compiled поместите одноимённый PRI рядом с DLL.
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


## Замечания

При установке активируемого пакета приложение проверяет манифест, хеши и ABI, затем запрашивает доверие. `.hutao` означает намерение включить, `.hutaodisabled` — отключить. Обновление с тем же ID и большей версией сначала подготавливается, применяется после перезапуска; резервная копия удаляется после успешного включения. Откат восстанавливает старый пакет отключённым; снова подтвердите доверие и включите. Удаление по умолчанию сохраняет настройки и `data/` в `Plugins/<id>`.

Плагины исполняют собственный код с правами процесса приложения. Декларации возможностей используются для авторизации API, хеши — для проверки целостности. Устанавливайте пакеты доверенных издателей. Читайте ресурсы из `PackageDirectory`, сохраняйте личные данные в `DataDirectory`.

## Исходный код

- [`libraries/Snap.Hutao.Plugin.Packaging`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging)
- [`tools/PluginPack`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tools/PluginPack)

## См. также

- [Создание первого плагина](./PluginSDK2-GettingStarted.md)
- [Справочник API](./PluginSDK2-API.md)
- [Переход с SDK 1.x](./PluginSDK2-Migration.md)
