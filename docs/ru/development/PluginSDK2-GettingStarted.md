---
title: "Создание первого плагина"
description: "Создайте плагин из шаблона Visual Studio, опубликуйте собственную DLL x64, упакуйте её в `.hutao` и откройте страницу в Snap Hutao Remastered."
dir:
  order: 10
---

# Создание первого плагина

Создайте плагин из шаблона Visual Studio, опубликуйте собственную DLL x64, упакуйте её в `.hutao` и откройте страницу в Snap Hutao Remastered.

## Предварительные требования

Установите Visual Studio 2026, рабочую нагрузку «Разработка классических приложений на C++», .NET 11 SDK, Windows SDK и PowerShell 7. Шаблон именованных модулей C++ использует VS 18.7, v145 и C++/WinRT 3.0. Используйте версии зависимостей из шаблона SDK.

## Действия

В корне репозитория соберите локальный дистрибутив SDK. `2.0.0-preview.1` — пример версии локального пакета; подставьте свою версию. Скопируйте результат в `C:\HutaoSdk`.
```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

1. Откройте `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` как ZIP и извлеките шаблоны из `tools/VisualStudio/`.
2. Скопируйте `Snap.Hutao.Plugin.CSharp.zip`, `Snap.Hutao.Plugin.Cpp.zip` или `Snap.Hutao.Plugin.CppModules.zip` в папку пользовательских шаблонов проектов Visual Studio.
3. Перезапустите Visual Studio, найдите **Snap Hutao Plugin** и выберите C# Native AOT, C++/WinRT Headers или Modules.
4. Задайте постоянный `id`, имя, автора и версию в `manifest.template.json`.

### C#

Добавьте локальный источник NuGet для `Snap.Hutao.Plugin.SDK` и `Snap.Hutao.Plugin.Projection`. Профиль NativeAot создаёт собственную общую библиотеку. Выполните команды в каталоге проекта.
```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

### C++

Укажите `HutaoNativeSdkRoot` равным `C:\HutaoSdk\native` (с каталогами `include` и `metadata`). Соберите Release | x64 в Visual Studio и запустите упаковку. Шаблоны заголовков и модулей используют одинаковые WinMD.
```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

Найдите `.hutao` в `artifacts/`, установите на странице управления плагинами и подтвердите доверие. Включите плагин, откройте My Plugin и нажмите кнопку. После изменения DLL пересоберите или опубликуйте её, упакуйте и перезапустите приложение.

## Примеры


```csharp
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;
using Microsoft.UI.Xaml;
using Snap.Hutao.Plugin.Contracts;
using Snap.Hutao.Plugin.SDK;

namespace Example.MyPlugin;

public static unsafe class Exports
{
    [UnmanagedCallersOnly(EntryPoint = "HutaoPluginCreate", CallConvs = [typeof(CallConvCdecl)])]
    public static int Create(uint abiMajor, nint* result) => PluginExport.Create<MyPlugin>(abiMajor, result);
}

public sealed class MyPlugin : HutaoPlugin
{
    public override void OnLoad(PluginContext context) => context.Log(NotificationKind.Information, "Loaded");

    public override void OnEnable()
    {
        Context.RegisterView("main", CreateView);
        Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
    }

    private PluginView CreateView()
    {
        PluginPage page = new();
        void Click(object sender, RoutedEventArgs args) => Context.Notify(NotificationKind.Success, "Hello from plugin");
        page.ActionButton.Click += Click;
        return new(page, () => page.ActionButton.Click -= Click);
    }
}
```


## Исходный код

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## См. также

- [Архитектура плагинов](./PluginSDK2-Architecture.md)
- [Добавление функций плагина](./PluginSDK2-Cookbook.md)
- [Формат пакета плагина](./PluginSDK2-Packages.md)
- [Сборка и тестирование плагинов](./PluginSDK2-Testing.md)
