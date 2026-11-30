# Snap Hutao Plugin SDK 2.0: начало работы

Руководство предназначено для source SDK 2.0 и локального preview distribution: x64 Windows, .NET 11, Windows App SDK 2.6.6-experimental, CsWinRT 2.3.1, C++/WinRT 3.0.260818.1 и Windows SDK 10.0.28000.0. Используйте фактические версии из Directory.Packages.props repository. Не обновляйте WinAppSDK отдельно и не переключайте architecture ради обхода проблем ABI. `2.0.0-preview.1` — пример локальной сборки, не публичный выпуск package.

Для доступа к реальным business services Hutao, а не только создания собственного UI, прочитайте [C# First Authoring и вызов business service](PluginSDK2-Authoring.md). Новый IHutaoGamePathService доступен как в C# SDK, так и в C++ WinMD.

## 0. Кратчайший путь: добавить navigation item из первого plugin

Нужен только SDK distribution, не всё приложение. Ниже предполагается, что он распакован в `C:\HutaoSdk`; если distribution нет, создайте его из repository по разделу 2.

### Создание plugin через Visual Studio Create a new project

1. Откройте `nuget/Snap.Hutao.Plugin.SDK.<version>.nupkg` как ZIP и извлеките нужный template ZIP из `tools/VisualStudio/`. `Snap.Hutao.Plugin.CSharp.zip` — C# Native AOT; `Snap.Hutao.Plugin.Cpp.zip` — традиционный C++/WinRT header mode; `Snap.Hutao.Plugin.CppModules.zip` — C++/WinRT 3.0 named module. Без изменений скопируйте ZIP в каталог пользовательских project templates Visual Studio. По умолчанию это `Documents/Visual Studio <version>/Templates/ProjectTemplates`.
2. Перезапустите Visual Studio и найдите **Snap Hutao Plugin** в Create a new project. Имя проекта используется для DLL filename и default ID manifest. ID поддерживает только ASCII буквы, цифры, точки, подчёркивания и дефисы. Перед выпуском замените sample ID и author в `manifest.template.json`.
3. C# template ссылается на SDK той же версии, что и template. Настройте package source для SDK и Projection packages. Выполняйте Publish с включённым профилем `NativeAot`. Для C++ template установите `HutaoNativeSdkRoot` в `tools/native`, извлечённый из того же NuGet package, либо в `native` полной дистрибуции. В каталоге должны быть `include` и `metadata`. Оба C++ template требуют workload C++ desktop development и версию Windows SDK, указанную в project. Named module template использует VS 2026 18.7, toolset v145 и C++/WinRT 3.0 для генерации и импорта модулей `winrt.*`. Header mode использует соответствующие WinRT projection через `#include`.
4. В каталоге проекта запустите `Pack-Plugin.ps1` и укажите в `-SdkDirectory` полную SDK distribution с `PluginPack/PluginPack.exe`.

Visual Studio сканирует пользовательский template directory; VSIX (расширение Visual Studio) не нужен. NuGet dependency проекта восстанавливаются после его создания, поэтому ZIP шаблона необходимо скопировать вручную.

### Копирование исходного template

**C#:** Скопируйте `templates/CSharpPlugin` в `C:\MyPlugin`. В Visual Studio откройте Tools → NuGet Package Manager → Package Manager Settings → Package Sources и добавьте `C:\HutaoSdk\nuget` (сохраните источники, необходимые Windows App SDK). Откройте MyPlugin.csproj, щёлкните правой кнопкой по проекту → Publish → NativeAot → Publish. Результат: `publish/MyPlugin.dll` и `publish/MyPlugin.pri`. Затем в каталоге проекта выполните:

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

**C++:** Скопируйте `templates/CppPlugin` в `C:\MyNativePlugin`. В MyNativePlugin.vcxproj установите HutaoNativeSdkRoot в `C:\HutaoSdk\native`, выберите Release | x64 и выполните Build. Затем выполните:

```powershell
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk -Configuration Release
```

Эти packaging scripts используют уже готовые build outputs и не вызывают dotnet publish или MSBuild. Ожидаемые packages: `artifacts/MyPlugin.hutao` и `artifacts/MyNativePlugin.hutao`. В PrototypeHost укажите путь package → Inspect and load → trust → нажмите кнопку view. Production app создаёт реальный navigation item после install. Скрипт сохраняет необязательный каталог `resources/`. C# Page компилируется при build, одноимённый PRI разворачивается вместе с DLL. После изменения native DLL перезапустите host целиком. C# обязательно требует Native AOT Publish; обычный Build подходит только для проверки компиляции. О старых плагинах см. [Migration](PluginSDK2-Migration.md), об UI — [XAML Guide](PluginSDK2-Xaml.md).

Примеры source находятся в `samples/`, общие contracts — в `contracts/`, SDK projects — в `libraries/`.

## 1. Понимание границы build/runtime

Host — уже запущенный WinUI 3 `Snap Hutao Remastered.exe`. Плагин — native DLL Windows. Host отображает DLL с помощью LoadLibraryExW и вызывает Cdecl export `HutaoPluginCreate`, получая WinRT interface IHutaoPlugin. Для C# plugin необходим Native AOT (предварительная компиляция в машинный код); обычная managed DLL от `dotnet build` не является устанавливаемой plugin entry point. C++ linker MSVC создаёт native DLL напрямую. Ни одному языку не нужна host assembly как compile reference.

SDK — не host: он предоставляет contracts и helper implementation; PrototypeHost — лёгкое standalone тестовое приложение; PluginPack упаковывает и проверяет; production host отвечает за trust, постоянное хранение package, enable/disable, update, UI и settings.

```text
C# plugin source → SDK NuGet + CsWinRT projection → XAML compile + Native AOT publish → native DLL + component PRI
C++ plugin source → Contracts.winmd + C++/WinRT → Link → native DLL
native DLL + manifest + resources → PluginPack → .hutao
.hutao → проверка/распаковка/загрузка host → IHutaoPlugin → реальный WinRT UI и host services
```

NuGet распространяет compile-time SDK/projection dependency для C# developer. Это не runtime loader; конечным пользователям не нужно устанавливать NuGet packages. Внутри repository NuGet можно заменить ProjectReference. Внешним проектам рекомендуется local feed или будущий public feed. C++ использует тот же WinMD, а не C# SDK NuGet. Направление зависимостей, ABI flow и обязанности projects описаны в [Architecture](PluginSDK2-Architecture.md); проблемы build/runtime — в [Engineering Notes](PluginSDK2-EngineeringNotes.md).

## 2. Toolchain и получение SDK

В Windows установите Visual Studio 2026, Desktop development with C++, компоненты C++ WinUI development, Windows SDK 10.0.28000.0, .NET 11 SDK и PowerShell 7. Для C# Native AOT publish также нужны C++ linker tools. Откройте Developer PowerShell for VS, чтобы MSVC tools были доступны.

### Создание SDK distribution из application repository

Выполните в Developer PowerShell из корня repository. Если output для той же версии уже существует, выберите другой preview version, чтобы не смешивать сборки.

```powershell
pwsh -File .\src\Snap.Hutao.Plugin.SDK\build\Build-Sdk.ps1 -Version 2.0.0-preview.1 -IncludePrototypeHost
```

Скрипт запускает `dotnet pack` отдельно для Projection и SDK и передаёт одинаковый `-Version`. Projection строит C# projections для WinRT contracts. SDK package ссылается на эту версию Projection, содержит MSBuild rules для compiled C# plugin в `build/Snap.Hutao.Plugin.SDK.targets`, три VS template в `tools/VisualStudio/` и WinMD/header для C++ в `tools/native/`. Затем публикует `PluginPack.exe`, копирует документацию и исходные template.

Структура output из `src/Snap.Hutao.Plugin.SDK`:

```text
artifacts/sdk/2.0.0-preview.1/
  nuget/
    Snap.Hutao.Plugin.SDK.2.0.0-preview.1.nupkg
    Snap.Hutao.Plugin.Projection.2.0.0-preview.1.nupkg
  native/include/HutaoPlugin.hpp
  native/include/HutaoPluginAbi.h
  native/metadata/Snap.Hutao.Plugin.Contracts.winmd
  native/metadata/Snap.Hutao.Plugin.Services.winmd
  native/metadata/HutaoPlugin.idl
  Snap.Hutao.Plugin.Native.2.0.0-preview.1.zip
  PluginPack/PluginPack.exe
  PrototypeHost/                     # создан с -IncludePrototypeHost
  templates/                         # project templates для внешних repository
  docs/                              # документация в package
```

`Build-Sdk.ps1` записывает только в локальный distribution directory. Author плагина восстанавливает две development dependency из `nuget/`, компилирует и использует PluginPack для создания `.hutao`, устанавливаемого пользователем. C++ напрямую использует WinMD (Windows metadata), а C++/WinRT генерирует из него header или module.

### Добавление distribution directory как package source

Если distribution уже создан, используйте его без клонирования repository. В Visual Studio откройте Tools → NuGet Package Manager → Package Manager Settings → Package Sources и добавьте `C:\HutaoSdk\nuget`, например под именем HutaoPluginSDK. Аналогичная команда:

```powershell
dotnet nuget add source C:\HutaoSdk\nuget --name HutaoPluginSDK
```

Сохраните nuget.org и источники для получения preview Windows App SDK. Projects с Central Package Management должны объявлять версии в собственном Directory.Packages.props и настраивать packageSourceMapping для фактических feeds; не используйте floating versions в reproducible build.

## 3. Создание C# plugin с нуля

Начните с VS template или скопируйте `templates/CSharpPlugin`. В `PluginPage.xaml` измените текст кнопки, сохранив `x:Class` и `x:Name`. WinUI compiler использует первое для связи Page с partial class в `PluginPage.xaml.cs`, а второе — для доступа к button из C#. Затем найдите строки в `Plugin.cs`:

```csharp
Context.RegisterView("main", CreateView);
Context.RegisterNavigationItem("main", "My Plugin", "\uE74C", "main");
```

Первая регистрирует page factory как `main`; вторая сообщает host, какой factory вызвать при нажатии navigation item. `new PluginPage()` внутри factory вызывает InitializeComponent и загружает скомпилированную страницу. Используйте cleanup callback PluginView для снятия подписок на events при закрытии страницы. Полный код и build flow — в [Tutorial compiled-page для C#](PluginSDK2-Xaml.md#c-compiled-pages).

Выполните в Developer PowerShell или выберите профиль `NativeAot` в VS:

```powershell
dotnet publish .\MyPlugin.csproj -c Release -p:Platform=x64 -p:PublishProfile=NativeAot -r win-x64
pwsh -File .\Pack-Plugin.ps1 -SdkDirectory C:\HutaoSdk
```

Для VS template замените `MyPlugin.csproj` фактическим именем файла проекта. Убедитесь, что `publish/` содержит одноимённые `.dll` и `.pri`. Native AOT публикует DLL как машинный код; PRI (Package Resource Index) хранит XBF, созданный компилятором XAML. Командой `dumpbin /exports .\publish\MyPlugin.dll` проверьте `HutaoPluginCreate` и `DllGetActivationFactory`. В PrototypeHost загрузите `artifacts/MyPlugin.hutao`, выберите страницу и нажмите кнопку; должно появиться уведомление плагина.

## 4. Создание C++/WinRT plugin с нуля

Используйте `templates/CppPlugin` из distribution или создайте в VS x64 C++ DLL project; WinUI Application для programmatic UI не нужна. Настройки toolchain смотрите в `samples/CppCore/TestPlugin.Native.Core.vcxproj`. Копируемый source template по умолчанию использует headers; для named modules выберите соответствующий VS project template. При переносе template задайте MSBuild property HutaoNativeSdkRoot в `native` directory SDK distribution.

Основные настройки: CppWinRT NuGet package, Windows App SDK NuGet package, Windows SDK, windowsapp.lib, Reference/HintPath на contract WinMD и SDK include path. C++/WinRT projection generator создаёт `winrt/Snap.Hutao.Plugin.Contracts.h` из WinMD. Для обычного header mode XamlGeneratedWorkaround.h не нужен; он используется только в экспериментальном проекте repository с compile-time XAML и C++20 modules.

Два C++ VS templates используют source `MyNativePlugin.vcxproj`. При packaging это отдельные projects: `CppWinRTBuildModule=false` для header template, `true` — для module template.

| Вариант | Поведение MSBuild | Entry в `MyPlugin.cpp` |
|---|---|---|
| Header | C++/WinRT создаёт headers | `#include <winrt/Microsoft.UI.Xaml.Controls.h>` |
| Named module | C++/WinRT создаёт/компилирует module interfaces, включает STL modules и macro `WINRT_IMPORT_MODULE` | `import winrt.Microsoft.UI.Xaml.Controls;` |

Обе projection используют один WinMD и plugin ABI (binary interface). Для module template нужны VS 2026 18.7 и v145. После копирования source при смене mode очистите intermediate в `obj` перед сборкой, чтобы не использовать старые generated files.

Минимальный export:

```cpp
#include <windows.h>
#include <winrt/Windows.Foundation.h>
#include <winrt/Microsoft.UI.Xaml.h>
#include <winrt/Microsoft.UI.Xaml.Controls.h>
#include <winrt/Snap.Hutao.Plugin.Contracts.h>
#include "HutaoPlugin.hpp"

using namespace winrt;
using namespace Snap::Hutao::Plugin::Contracts;

struct MyPlugin : implements<MyPlugin, IHutaoPlugin>
{
    void OnLoad(IPluginContext const& context)
    {
        context.Log(NotificationKind::Information, L"Loaded");
    }

    void OnInstall() {}
    void OnEnable() {}
    void OnDisable() {}
    void OnUninstall() {}
};

extern "C" __declspec(dllexport) HRESULT __cdecl HutaoPluginCreate(uint32_t abiMajor, ::IInspectable** result)
{
    return hutao::plugin::create<MyPlugin>(abiMajor, result);
}
```

Полный пример programmatic Button и IPluginViewFactory находится в `templates/CppPlugin/MyPlugin.cpp`. Для plugin только с lifecycle задайте manifest `ui.mode` как none и удалите ненужные navigation/xaml capabilities.

В VS установите HutaoNativeSdkRoot в MyNativePlugin.vcxproj равным `C:\HutaoSdk\native`, выберите Release | x64 и выполните Build. Результат — `bin/Release/MyNativePlugin.dll`. При необходимости проверьте entry через `dumpbin /exports` в Developer PowerShell.

Разработчики C++ modules могут изучить `samples/CppCore/ModuleCommand.cpp` и WinRTModules.h. Не редактируйте generated `.g.h`/`.g.cpp`: генератор перезапишет их. Release DLL должна удовлетворять зависимостям VC runtime целевой машины. Debug CRT DLL предназначены для локальной отладки, не для release package.

## 5. Создание manifest и package .hutao

Используйте schemaVersion 2 из [Package Format Reference](PluginSDK2-Packages.md). C# template уже содержит manifest с `ui.mode: compiled` и page metadata provider. Выберите уникальный plugin ID; он не должен совпадать с ID других плагинов. ID — не имя DLL, а путь entry задаётся `runtime.entry`.

Для ежедневной работы используйте `Pack-Plugin.ps1` из раздела 0. Ручная последовательность ниже нужна только для нестандартной структуры package; если script подходит, повторять её не нужно.

```powershell
New-Item -ItemType Directory -Force .\stage\bin\x64 | Out-Null
Copy-Item .\publish\MyPlugin.dll, .\publish\MyPlugin.pri .\stage\bin\x64
& C:\HutaoSdk\PluginPack\PluginPack.exe pack .\manifest.template.json .\stage .\MyPlugin.hutao
& C:\HutaoSdk\PluginPack\PluginPack.exe verify .\MyPlugin.hutao
```

Для C++ замените entry на `bin\Release\MyNativePlugin.dll` и согласуйте относительные staging paths с manifest. Копируйте только собственные dependencies/resources плагина. Не копируйте host, полный набор DLL Windows App SDK или обычный managed Build output от Native AOT.

Packager формирует список files SHA256 в root manifest, проверяет ZIP paths и native PE DLL. Не изменяйте package после упаковки: любое изменение byte требует повторной упаковки и подтверждения trust. Template Pack-Plugin.ps1 уже выполняет эти действия; собственный packaging script писать не нужно. V2 не создаёт package после обычного C# Build, так как его output не является Native AOT Publish output.

## 6. Отладка, быстрая итерация и установка

PrototypeHost — обычное приложение WinUI 3. Запустите его из SDK distribution или выберите startup project в repository. Он не зависит от database, login, game service и window структуры Snap Hutao; он ссылается на source session, loader, ABI context и settings store production host. PrototypeHost принимает test packages и явно доверенные development DLL; production app принимает только `.hutao` / `.hutaodisabled`. По возможности тестируйте упакованный `.hutao`, чтобы не терять resource и dependency.

```powershell
& C:\HutaoSdk\PrototypeHost\PrototypeHost.exe (Resolve-Path .\MyPlugin.hutao).Path
```

Командная строка передаёт только путь и не пропускает подтверждение. Нажмите Inspect and load, подтвердите ID/version/hash, выберите view из dropdown и проверьте его. В своём plugin выберите любой зарегистрированный command в Plugin command dropdown и нажмите Run command; Exercise ABI из repository TestPlugin — только один regression command. Production plugin manager тоже может запускать зарегистрированные команды. Подключите VS debugger к процессу: Native для C++, Native для C# Native AOT вместе с соответствующим PDB publish. Обычный C# managed debugger не может отлаживать AOT DLL как обычный IL module. Храните PDB отдельно; обычно в user package они не входят.

Обновление DLL: полностью закрыть PrototypeHost → пересобрать/publish → очистить и пересобрать staging → заново упаковать → запустить новый процесс. Disable/re-enable проверяет lifecycle того же mapped module, а не reload. Loose XAML можно изменить, переупаковать и проверить после restart. VS XAML Hot Reload применим только к поддерживаемым debug projects и compiled resources; hot-replace произвольной сторонней Native AOT DLL не гарантируется.

В production app: открыть plugin management → установить `.hutao` → проверить trust dialog → enable → нажать новую navigation item. Settings page читает зарегистрированные plugin settings, command button запускает зарегистрированные commands. Установка `.hutaodisabled` только сохраняет package и не выполняет code. Compiled-XAML package можно установить и включить (component DLL + одноимённый PRI). C# compiled templates и samples подключены к этому пути, но publish/install/open page всё ещё требуется проверить на Windows.

## 7. Что дальше

- UI, settings, threading и callbacks: [API Reference](PluginSDK2-API.md).
- Версии, packages, security и update: [Package Format Reference](PluginSDK2-Packages.md).
- Процедуры тестирования для maintainer: [Verification and Migration](PluginSDK2-Testing.md).
