# Архитектура SDK 2.0 и модель разработки

## 1. Что такое плагин

Плагин Snap Hutao — это нативная DLL x64, загружаемая в процесс host. Это не отдельное WinUI Application и не библиотека классов C#, загружаемая через reflection. DLL можно создать на C++ или C# Native AOT (Ahead-of-Time, предварительная компиляция в машинный код). Host распознаёт только публичный WinRT ABI (Application Binary Interface: соглашения вызова и расположение интерфейсов), а не типы реализации C++ или CLR-типы C#. Плагин и host совместно используют нативные объекты WinUI в Windows, UI-поток и права процесса, но независимые модули Native AOT не разделяют состояние managed runtime.

```mermaid
flowchart TD
    IDL["HutaoPlugin.idl: core lifecycle contract"] --> MIDL["MIDL compiler"]
    MIDL --> WM["Contracts.winmd"]
    AUTH["C# business interfaces: contracts/Services"] --> AW["CsWinRT Authoring → Services.winmd"]
    WM --> CPP["C++/WinRT projection"]
    AW --> CPP
    AW --> CS
    WM --> CS["CsWinRT C# projection"]
    CS --> SDK["C# SDK facade"]
    CPP --> CP["C++ plugin Link"]
    SDK --> AP["C# plugin Native AOT Publish"]
    CP --> DLL["Native x64 DLL"]
    AP --> DLL
    DLL --> PACK["PluginPack: DLL + resources + manifest"]
    PACK --> ZIP[".hutao"]
    ZIP --> HOST["Snap Hutao / PrototypeHost"]
    HOST --> ABI["HutaoPluginCreate → IHutaoPlugin"]
    CS --> HOST
```

Стрелки показывают build artifacts или связи использования. Они не означают, что host запускает MIDL, NuGet или другие build tools во время работы.

Новые business API создаются по подходу **C# First**: CsWinRT Authoring формирует Services.winmd из C# interfaces, затем consumer projections создаются вместе с core Contracts.winmd. Плагины получают доступ к реальным services host через GetService. Первый service ищет путь к игре. См. [Архитектура, разработка и совместная проверка Authoring](PluginSDK2-Authoring.md). Core IDL пока не переносится.

## 2. Распространение SDK и шаблоны проектов Visual Studio

Для компиляции C# plugin compiler должен распознавать `HutaoPlugin`, `PluginContext`, `IPluginContext` и другие типы. C# projection и helper для разработки распространяются как NuGet packages, которые author плагина подключает через PackageReference. Компилировать или ссылаться на приложение Snap Hutao не требуется. Native AOT компилирует managed code плагина в его собственную native DLL. Для установки и работы `.hutao` не нужен NuGet client, SDK nupkg, исходники host или дополнительная managed SDK DLL. NuGet служит для распространения и разрешения зависимостей, а не является runtime плагина или системой hot-reload.

| Компонент | Содержимое | Пользователи |
|---|---|---|
| Snap.Hutao.Plugin.Projection.nupkg | Проекции interfaces, созданные CsWinRT, и helper marshaling PluginAbi | C# SDK; исходники host получают эквивалентный code из того же projection project |
| Snap.Hutao.Plugin.SDK.nupkg | C# SDK и projection dependency, шаблоны `tools/VisualStudio/`, native contracts и headers в `tools/native/` | Подключается C# project; author C# и C++ могут получить отсюда VS templates |
| native/include + native/metadata | HutaoPlugin.hpp, C ABI header, WinMD, IDL | Author C++ plugin; C++ не зависит от двух C# packages выше |
| PluginPack.exe | Создание ZIP, hashes файлов, проверка manifest и PE | Разработчики обоих языков |
| PrototypeHost.exe | Запуск, отображение и отладка реальных DLL плагинов | Разработчики обоих языков; опционально |
| .hutao | Native DLL, ресурсы плагина и manifest | Конечные пользователи |

SDK facade не меняет WinRT ABI. Например, C# `Context.Settings.Register("Counter", 0, "Counter")` вызывает публичный `IPluginSettings.RegisterInt32`, который фактически реализует host; NuGet package сам не хранит настройки host. `PluginExport.Create<T>` оборачивает обычный C# class author в WinRT object, реализующий IHutaoPlugin. Author C++ может реализовать IHutaoPlugin напрямую без C# facade.

Есть три подхода к разработке: примеры внутри repository используют ProjectReference; для внешних проектов рекомендуются local или public NuGet feed; можно также вручную ссылаться на обе managed DLL projection/SDK и самостоятельно управлять всеми согласованными зависимостями и AOT analyzer, но этот способ не рекомендуется. Два упаковываемых project полезно сохранять, но публикация на NuGet.org не является условием работоспособности ABI или установки плагина. Сейчас Build-Sdk.ps1 создаёт только локальный distribution; публичной публикации и проверки вне repository не было. Старый v1 NuGet 1.0.0 с тем же именем — build-only package, который в основном автоматически упаковывал через MSBuild targets; смешивать его с v2 нельзя.

### Создание проекта плагина в Visual Studio

После создания distribution через `Build-Sdk.ps1` откройте `Snap.Hutao.Plugin.SDK.<version>.nupkg` в `nuget/`. В `tools/VisualStudio/` находятся три ZIP-шаблона:

| Template ZIP | Создаваемый проект |
|---|---|
| `Snap.Hutao.Plugin.CSharp.zip` | C# Native AOT, ссылка на соответствующую версию SDK NuGet, compiled XAML и одноимённый component PRI |
| `Snap.Hutao.Plugin.Cpp.zip` | Традиционный C++/WinRT, generated headers через `#include` |
| `Snap.Hutao.Plugin.CppModules.zip` | Именованные модули C++/WinRT 3.0 через `import` |

Скопируйте нужный ZIP без изменений в каталог пользовательских шаблонов проектов Visual Studio, перезапустите VS и найдите **Snap Hutao Plugin** в Create a new project. VSIX (расширение Visual Studio) не требуется. Оба C++ template используют один WinMD interface contract; режим проекции выбирается параметром `CppWinRTBuildModule`. Полные шаги build/import/packaging приведены в [Создайте первый плагин с SDK](PluginSDK2-GettingStarted.md).

## 3. Цепочка вызовов runtime

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant H as Host
    participant D as Native plugin DLL
    participant A as Host IPluginContext
    U->>H: Установить/включить .hutao, подтвердить SHA256
    H->>H: Verify / ExtractApproved
    H->>D: LoadLibraryExW + GetExport
    H->>D: HutaoPluginCreate(1, result)
    D-->>H: IInspectable (одна owned reference)
    H->>D: QueryInterface(IHutaoPlugin)
    H->>D: OnLoad(context)
    D->>A: Register setting / Log
    H->>D: OnInstall (первый раз)
    H->>D: OnEnable
    D->>A: RegisterView / RegisterNavigationItem / RegisterCommand
    H->>H: Проверка contribution и commit Active
    U->>H: Нажать навигацию плагина
    H->>D: IPluginViewFactory.CreateView
    D-->>H: IPluginView.Element
    H->>H: PluginHostPage.ContentControl отображает view
    U->>H: Отключить или удалить
    H->>D: OnClosing / OnDisable (при uninstall также OnUninstall)
    H->>H: Отозвать contribution; DLL остаётся в процессе
```

- IInspectable — базовый интерфейс WinRT object. QueryInterface получает интерфейс по IID (GUID interface), а не через runtime reflection. HRESULT — код результата через ABI; языковые projection превращают ошибки в exceptions. C# CCW (COM Callable Wrapper) и RCW (Runtime Callable Wrapper) соответственно публикуют managed implementation для COM и проецируют native object в managed code. Reference следуют правилам AddRef/Release ABI. Не передавайте через границу напрямую адрес CLR object или pointer реализации C++.
- Host создаёт IPluginContext, Settings, Contributions и другие services. Плагины вызывают реальные services host через interfaces. Host использует собственные системы навигации, уведомлений и настроек и не раскрывает внутренний IServiceProvider сторонним разработчикам.
- UI STA означает Single-Threaded Apartment. Операции control и lifecycle callbacks выполняются в UI-потоке host. Фоновая работа возвращается в UI через захваченный IPluginDispatcher. SynchronizationContext.Current не разделяется между двумя .NET runtimes, даже на одном OS thread.
- Отключение не выгружает DLL. Native AOT DLL нельзя безопасно выгрузить через FreeLibrary. Та же политика residency действует для C++, чтобы живые COM vtable, callbacks, XAML types и object references не ссылались на unmapped code. Для замены пересобранной DLL перезапустите host.

## 4. Обязанности source и направление зависимостей

Пути относительно `src/`:

| Path | Обязанность |
|---|---|
| Snap.Hutao.Plugin.SDK/contracts | Core HutaoPlugin.idl и HutaoPluginAbi.h |
| Snap.Hutao.Plugin.SDK/contracts/Services | Business contracts C# First; создаёт Services.winmd |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection | GenerateHutaoContracts → CsWinRTGenerateProjection; PluginAbi |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK | C# facade и adapters; host не используется как reference |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.SDK.Native | Helper headers для C++ entry point |
| Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Packaging | Независимая library проверки package; DLL не загружает |
| Snap.Hutao.Plugin.SDK/tools/PluginPack | CLI, использующий Packaging |
| Snap.Hutao.Plugin.SDK/tests/PrototypeHost | Стандартные WinUI App.xaml, MainWindow, MainPage; подключает core host source |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/Service/Plugin | Production host: NativePluginLoader, PluginResidency, PluginSession, PluginHostContext, PluginPriResources, SettingStore, PluginService, PluginPackageStore |
| Snap.Hutao.Remastered/Snap.Hutao.Remastered/UI/Xaml/View/Page | PluginPage, PluginSettingPage, PluginHostPage; управление, редактирование настроек и отображение view |

PrototypeHost повторно использует исходный code loader/residency/session/context/settings store, но не запускает транзакции install/update production PluginService и логику навигации основного приложения. Это отдельный инструмент debugging и ABI regression, а не замена production host. Templates находятся в `templates/CSharpPlugin` и `templates/CppPlugin`; `samples/CSharpAot`, `samples/CppCore`, `samples/CppCompiled` — автономные regression examples, а не обязательные зависимости стороннего плагина.

## 5. Как разрабатывать?

Для повседневной работы используйте VS Build / Publish (профиль C# NativeAot), затем запустите `Pack-Samples.ps1` (примеры repository) или `Pack-Plugin.ps1` (внешний template), чтобы создать `.hutao`. MIDL генерируется автоматически проектом. Build-Sdk.ps1 предназначен только для распространителей SDK; Test-Packaging.ps1 — regression tool для maintainer и не требуется author плагинов.

Корень SDK source разделён по обязанностям: `contracts` (IDL/ABI), `libraries` (переиспользуемые библиотеки), `samples` (самостоятельные примеры), `templates` (стартовые проекты для внешнего использования), `tools` (CLI), `tests` (test host), `build` (build scripts). CppCore и CppCompiled — отдельные DLL; загрузка XBF больше не выбирается по ID.

Существующие game extension libraries передаются через `gameLibraries` одобренного package в существующий сервис запуска Island, а не через process-control операции ABI плагина. Сравнение старого code см. в [Migration](PluginSDK2-Migration.md), границы XAML resource и полные примеры — в [XAML](PluginSDK2-Xaml.md).

| Цель | Действие |
|---|---|
| Написать C# plugin | Использовать template C# Native AOT, настроить SDK NuGet source, publish native DLL x64 |
| Написать C++ plugin | Использовать header или module template, указать WinMD/native headers SDK, собрать DLL x64 |
| Создать UI | Создать controls кодом либо встроить compiled XAML XBF в одноимённый component PRI. C# можно начать со страницы template |
| Проверить plugin | Подготовить staging → PluginPack pack → PrototypeHost Inspect and load → выбрать view/command |
| Изменить код plugin | Закрыть test host, пересобрать/упаковать и перезапустить. Disable/re-enable проверяет только lifecycle |
| Выпустить пользователям | Распространить `.hutao`; пользователь проверяет источник и hash в production plugin manager и одобряет перед enable |
| Расширить host API | Сначала спроектировать/review ABI/IID, capability, threading, ownership, version и tests; не ссылаться напрямую на internal business type |

C++ compiled Page использует component DLL и embedded PRI. Есть успешные пользовательские сообщения об инициализации PrototypeHost, Click и async ABI. В production app подключён тот же PluginPriResources; enable/startup/update больше не отклоняют compiled package. Новая сборка и runtime production app ещё не проверены. App сохраняет автоматическое обнаружение provider для control libraries компилятором XAML; App явно реализует IXamlMetadataProvider и после generated provider ищет plugin provider. C# templates и examples используют compiled XAML через одноимённый component PRI и metadata provider. Существующие V2 loose packages продолжают использовать старый ABI. Команды — в [Getting Started](PluginSDK2-GettingStarted.md), interfaces — в [API](PluginSDK2-API.md), правила packages — в [Packages](PluginSDK2-Packages.md), исторические проблемы — в [Engineering Notes](PluginSDK2-EngineeringNotes.md), доказательства — в [Testing](PluginSDK2-Testing.md).
