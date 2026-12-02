---
title: "Устранение неполадок"
description: "Диагностируйте проблемы сборки, загрузки, потоков и ресурсов. Начните с первой конкретной ошибки и повторите соответствующий тест после исправления."
dir:
  order: 19
---

# Устранение неполадок

Диагностируйте проблемы сборки, загрузки, потоков и ресурсов. Начните с первой конкретной ошибки и повторите соответствующий тест после исправления.

## Обзор

### MSB3073 / MIDL

Проверьте первую ошибку Exec, Windows SDK, cl.exe, восстановленные WinMD и project.assets.json.

### NU1507

Настройте packageSourceMapping для фактических источников пакетов.

### CsWinRT1028 / 1034

Используйте partial для ABI-типов и DynamicWindowsRuntimeCast для динамических приведений WinRT.

### C3779

Подключите или импортируйте проекцию, определяющую член, например ButtonBase из Controls.Primitives.

### 0x8001010E / RPC_E_WRONG_THREAD

Получите диспетчер через `CaptureDispatcher()` (C++: `context.Dispatcher()`) в UI-потоке перед фоновой работой. Обрабатывайте обычные данные в рабочем потоке, выполняйте UI-обработчики через `InvokeAsync`. В асинхронных событиях WinUI C# вызывайте `RunOnUiAsync` из UI-потока для установки контекста синхронизации плагина. У приложения и Native AOT плагина отдельные управляемые среды и контексты синхронизации.

### DLL load / export

Используйте Native AOT публикацию C# или C++ x64; проверьте PE, экспорт HutaoPluginCreate и зависимости DLL.

### XAML / PRI

Проверьте имя DLL/PRI, metadataProvider, URI компонента и XBF EmbeddedData.

### Binding

В C# AOT `{Binding}` получает свойства ViewModel через сгенерированный ICustomPropertyProvider. Объявите partial ViewModel, добавьте `[WinRT.GeneratedBindableCustomProperty]` и реализуйте INotifyPropertyChanged. x:Bind генерирует код при компиляции. Для ресурсов используйте абсолютные пути на основе PackageDirectory или URI компонента для компилированных ресурсов.

## Примеры


```powershell
dotnet publish .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -tl:off -v:normal
```


## Исходный код

- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)
- [`samples/CppCompiled`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/samples/CppCompiled)

## См. также

- [Справочник API](./PluginSDK2-API.md)
- [Разработка страниц XAML](./PluginSDK2-Xaml.md)
- [Сборка и тестирование плагинов](./PluginSDK2-Testing.md)
