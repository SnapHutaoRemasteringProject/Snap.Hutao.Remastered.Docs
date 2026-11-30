# Справочник API SDK 2.0

Справочник основан на HutaoPlugin.idl, C# PluginContext.cs / PluginSettings.cs / HutaoPlugin.cs и PluginHostContext.cs production host. Версия продукта SDK 2.0 отличается от ABI major 1 / minor 0. ABI — бинарный интерфейс DLL и host; при рефакторинге C# или C++ project нельзя менять существующие IID и порядок методов vtable.

Связи ABI, NuGet, host и plugin описаны в [Архитектуре и модели разработки](PluginSDK2-Architecture.md). Исторические проблемы threading, marshaling, XAML и build описаны в [Engineering Notes](PluginSDK2-EngineeringNotes.md).

Сравнение старого и нового API в code — в [Migration](PluginSDK2-Migration.md), полные UI-примеры и описание XBF/PRI — в [Руководстве по XAML](PluginSDK2-Xaml.md). Game extension libraries являются contribution, объявляемыми в [Packages](PluginSDK2-Packages.md); они не добавляют общий ABI управления процессами.

Новые business services определяются через C# Authoring; см. [Business API C# First](PluginSDK2-Authoring.md). C# `Context.GamePath` возвращает `IHutaoGamePathService?`; C++ использует `GetService(guid_of<IHutaoGamePathService>())`. `LocateAsync()` требует capability game-path и active UI STA, вызывает реальный service приложения и возвращает пустую строку, если путь не найден.

## 1. Lifecycle и threading

| Callback | Когда выполняется | Что делать |
|---|---|---|
| OnLoad(context) | Для каждого нового instance после успешного export | Сохранить context, зарегистрировать defaults, прочитать settings, писать log, зарегистрировать временные contribution; notification буферизуются до enable |
| OnInstall() | После первого успешного OnLoad, если hash package ещё не имеет marker завершённой установки | Инициализировать private data и выполнять idempotent migration; не регистрировать contribution |
| OnEnable() | После успешных OnLoad и необязательного OnInstall | Регистрировать view, navigation, command; host проверяет viewId и публикует после commit |
| OnDisable() | Disable, нормальное завершение или частичная ошибка enable | Revoke token, отписаться от events, отменить work, освободить object; не создавать view/dialog |
| OnUninstall() | Uninstall текущего active instance после OnDisable | Выполнить business cleanup; по умолчанию host сохраняет user data; uninstall disabled plugin не запускает DLL повторно |

Lifecycle callback — не Windows DLLMain. Host вызывает callbacks в основном UI STA (Single-Threaded Apartment). Marker успеха фиксируется после успешного OnInstall. При crash нельзя гарантировать exactly-once побочные эффекты file/network третьих сторон, поэтому install операции должны быть idempotent. Не выбрасывайте C++/CLR exceptions через native boundary. C++/WinRT и CsWinRT преобразуют ошибку в HRESULT; host записывает её и выполняет cleanup.

Lifecycle view: RegisterView только регистрирует factory. При navigation host вызывает CreateView(viewId), читает Element и помещает его в ContentControl. При уходе сначала вызывается OnClosing, затем элемент удаляется из visual tree. Одновременно в одной plugin session host может отображать не больше одного view. Не обращайтесь из OnLoad к ещё не существующему XamlRoot и не размещайте один UIElement у нескольких parent.

## 2. C# facade

`HutaoPlugin` — abstract class для наследования author плагина. `Context` доступен после начала OnLoad и не передаётся через ABI. `PluginExport.Create<T>(uint, nint*)` инициализирует ComWrappers plugin, создаёт T и export IHutaoPlugin; у T должен быть public parameterless constructor. DLL обязана export-ить HutaoPluginCreate. При успехе `result` — IInspectable с одной owned reference, которую освобождает host.

### PluginContext

| Member | Return / параметр | Ограничения и назначение |
|---|---|---|
| PluginId, PluginName, PluginVersion | string | Metadata manifest |
| PackageDirectory | string | Проверенная extracted workspace; считать read-only; не persistent storage |
| DataDirectory | string | Персональный persistent data directory плагина |
| ApiMinor | uint | Текущий host ABI minor = 0 |
| Settings | PluginSettings | Требуется capability settings |
| HasThreadAccess | bool | Доступен в UI callback; worker использует заранее захваченный dispatcher |
| Log(kind,message) | void | Log в UI STA; не требует notifications permission |
| Notify(kind,message) | void | Требует notifications; буферизуется при activation, отображается host в active состоянии |
| LoadXaml(relativePath) | UIElement | Требует xaml + loose; только `.xaml`, объявленный в manifest |
| ParseXaml(markup) | UIElement | Требует xaml + loose; разбирается host через XamlReader.Load; максимум 1 MiB |
| ShowMessageAsync(title,message,primaryText="OK",secondaryText="Cancel") | `Task<DialogResult>` | Требует dialogs и active состояния; XamlRoot предоставляет host; возвращает выбор пользователя |
| RegisterView(id,factory) | IDisposable | Требует navigation; регистрирует `Func<PluginView>`; viewId уникален в plugin |
| RegisterNavigationItem(id,title,iconGlyph,viewId) | IDisposable | Требует navigation; ссылается на зарегистрированный viewId; iconGlyph — один Unicode scalar или пусто |
| RegisterCommand(id,title,execute) | IDisposable | Требует commands; execute — `Func<Task>`; не запускайте долгую работу без await |
| CaptureDispatcher() | PluginDispatcher | Вызывать только в UI thread; возвращает dispatcher, который можно передать worker |
| InvokeAsync(Action) | Task | Из UI входит в dispatcher callback; worker обязан использовать ранее захваченный PluginDispatcher |
| `RunOnUiAsync(Func<Task>)` | Task | Для UI events плагина; устанавливает synchronization context plugin, чтобы дальнейший await вернулся в UI; не является API перехода worker→UI |
| Dispose() | void | SDK также очищает registration; author не должен преждевременно dispose-ить host context |

NotificationKind: Information=0, Success=1, Warning=2, Error=3. DialogResult: None=0, Primary=1, Secondary=2. Отмена/закрытие dialog не означает Primary. У каждого plugin одновременно может быть не больше одного SDK dialog.

### Settings

Поддерживаются только int (Int32), bool (Boolean) и string (String). Регистрируйте defaults в OnLoad:

```csharp
private PluginSetting<int> counter = null!;
private PluginSetting<string> message = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Number of clicks");
    message = context.Settings.Register("Message", "Default Message", "Saved message");
}
```

В `PluginSetting<T>`: Name — имя setting; Value синхронно читает cache; SetValueAsync(T) ждёт disk write, обновление cache и notification; ResetAsync() восстанавливает зарегистрированный default; Subscribe(Action) наблюдает сохранённые изменения и возвращает IDisposable. Запись разрешена только в active состоянии. Не записывайте произвольные значения в OnInstall/OnLoad; для private install migration data используйте DataDirectory. Имена case-insensitive внутри plugin, повторная регистрация завершается ошибкой. Лимиты: 128 settings и 32 observers.

```csharp
IDisposable subscription = counter.Subscribe(() => countText.Text = counter.Value.ToString());
await counter.SetValueAsync(counter.Value + 1);
await counter.ResetAsync();
// При закрытии страницы:
subscription.Dispose();
```

Persistent files: `Plugins/<id>/<name>.json`. Каждый содержит raw JSON primitive, а не JSON object, сериализованный в string. Старые settings с теми же именем и типом загружаются. При несовпадении типа берётся default и записывается log. Reset создаёт пустой file как совместимый со старой версией marker очистки. Запись выполняет host background; Value не изменится до успеха. Не редактируйте setting files напрямую из plugin — это обходит cache, observers и serialization.

### Фоновая работа и UI thread

Две независимые Native AOT DLL — plugin и host — имеют собственные .NET runtime. Windows DispatcherQueue — native object и может быть общим, но SynchronizationContext.Current принадлежит каждому managed runtime отдельно. SDK устанавливает context plugin при входе в C# из ABI callback и повторно задаёт его для каждого Post callback. Не используйте ConfigureAwait(false) на путях, где требуется продолжать обращаться к host services.

```csharp
private async Task ExecuteAsync()
{
    PluginDispatcher dispatcher = Context.CaptureDispatcher();
    string dataDir = Context.DataDirectory; // Обычные строки читаем в UI
    await Task.Run(async () =>
    {
        // worker: только обычные данные/I/O; не обращаться к Context, controls, Settings.
        string text = await File.ReadAllTextAsync(Path.Combine(dataDir, "message.txt"));
        await dispatcher.InvokeAsync(() => Context.Log(NotificationKind.Information, text));
    });
    // Здесь всё ещё должна быть UI STA (SDK synchronization context возвращает continuation).
    await Context.ShowMessageAsync("Plugin", "Completed");
}
```

Dispatcher.InvokeAsync(Action) гарантирует выполнение callback в UI, но не переводит произвольный код worker после вызова в UI. Worker использует захваченный `dispatcher.HasThreadAccess`; не обращайтесь к `Context.Dispatcher` из worker для получения service. По умолчанию SDK services требуют UI STA; неверный thread возвращает RPC_E_WRONG_THREAD 0x8001010E. Не обходите проверку удалением thread validation, блокировкой UI, синхронными Wait/Result или получением внутренних pointer.

События WinUI Click/Command могут не проходить через SDK ABI adapter. Оборачивайте async event handler в Context.RunOnUiAsync и обрабатывайте exceptions внутри. При закрытии страницы отписывайте handlers, revoke observers и отменяйте собственные задачи. SDK не может принудительно отменить произвольные сторонние Task; сделайте работу отзывчивой к shutdown и при завершении проверяйте, закрыта ли страница.

## 3. Три поддерживаемых UI mode и один эксперимент

| ui.mode | Поддерживаемый UI | Примечание |
|---|---|---|
| none | Не регистрировать navigation/view | Разрешены command и settings |
| programmatic | Создавать встроенные controls вроде Button/StackPanel | Без xaml capability |
| loose | Programmatic controls, LoadXaml/ParseXaml | Требуется xaml capability; loose XAML не поддерживает x:Class/compiled events |
| compiled | WinUI runtime component + component PRI с embedded XBF | C++ протестирован в PrototypeHost; подключён к production host, но ещё не проверен; C# compiled не реализован |

### Loose XAML (.xaml)

Стандартное расширение не означает компиляцию: C# project отключают EnableDefaultPageItems и добавляют такие file как None; C++ project используют None вместо Page. SDK 2.0 `LoadXaml` принимает только `.xaml`, не старый `.hxaml`.

```xml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Button x:Name="RunButton" Content="Run"/>
</StackPanel>
```

Поместите file в `staging/views/Main.xaml` и вызовите `Context.LoadXaml("views/Main.xaml")`. XamlReader.Load возвращает native control, проецируемый через WinRT ABI как UIElement. C# Native AOT может обрезать projection для динамического target type; аннотируйте cast method целевыми типами:

```csharp
[WinRT.DynamicWindowsRuntimeCast(typeof(FrameworkElement))]
[WinRT.DynamicWindowsRuntimeCast(typeof(Button))]
private PluginView CreateView()
{
    FrameworkElement root = (FrameworkElement)Context.LoadXaml("views/Main.xaml");
    Button button = (Button)root.FindName("RunButton");
    void Click(object sender, RoutedEventArgs e) => Context.Notify(NotificationKind.Success, "Run");
    button.Click += Click;
    return new(root, () => button.Click -= Click);
}
```

DynamicWindowsRuntimeCast — CsWinRT attribute, сохраняющий metadata runtime-class cast при trimming; это не замена обычному C# cast. Не подавляйте CsWinRT1034. x:Name/FindName работают в одной namescope. Loose XAML не должен рассчитывать на сгенерированный compiler handler `Click="Handler"` или x:Bind.

### C# AOT Binding / MVVM

Binding читает C# properties через ICustomPropertyProvider; в отличие от x:Bind это не compiled code. Собственный C# AOT ViewModel должен быть partial и иметь `[WinRT.GeneratedBindableCustomProperty]`. Для уведомлений об изменении реализуйте INotifyPropertyChanged. Реализации ICommand тоже должны быть partial, чтобы CsWinRT создал ABI wrapper. Не полагайтесь на reflection для обнаружения properties. Полный пример: `samples/CSharpAot/SampleViewModel.cs`, `BindingPage.xaml` (Counter OneWay, Message TwoWay с UpdateSourceTrigger=PropertyChanged, команды Increment/Save, cleanup). TwoWay edit меняет лишь draft; Save сохраняет его явно.

```csharp
[WinRT.GeneratedBindableCustomProperty]
public sealed partial class Model : System.ComponentModel.INotifyPropertyChanged
{
    public event System.ComponentModel.PropertyChangedEventHandler? PropertyChanged;
    private string message = "";
    public string Message
    {
        get => message;
        set
        {
            if (message == value) return;
            message = value;
            PropertyChanged?.Invoke(this, new(nameof(Message)));
        }
    }
}
```

При `root.DataContext = model` native WinUI обращается к Model через CCW (COM Callable Wrapper) стороны plugin; host не знает CLR type Model. Реализация требует проверки между независимыми AOT runtime; поддержку всех Binding/converter/template пока нельзя обещать. Event-based UI — отдельный baseline и не доказывает, что Binding работает.

### Эксперимент compiled XAML

C++ runtime-component Page использует обычный IDL, x:Class, x:Bind, generated compiler code Connect/GetBindingConnector и InitializeComponent. XBF встраивается в component PRI и отдельно не распространяется. Оба host используют PluginPriResources: ResourceManagerRequested подключает обычный MRT manager, ResourceNotFound направляет отсутствующие component resources в соответствующий PRI и возвращает EmbeddedData. PrototypeHost использует generated AddOtherProvider; production host сохраняет автоматическую генерацию provider и явно реализует IXamlMetadataProvider для добавления поиска plugin provider. Для C++ PRI page, Click и Exercise ABI есть успешные пользовательские отчёты. Production build, обе release-конфигурации и полное поведение ресурсов ещё не проверены. C# compiled template использует такое же PRI routing и WinRT activation interface; см. [XAML guide](PluginSDK2-Xaml.md).

## 4. Справочник C++/WinRT ABI

14 interface и IID из MIDL определены в HutaoPlugin.idl. Публичные параметры используют WinRT String/Guid/Boolean/Int32/UInt32/IInspectable, UIElement или WinRT async types. Не передавайте через ABI std::string, C++ pointers, .NET Task, GCHandle или адрес managed object.

| Interface | Methods/properties | Назначение |
|---|---|---|
| IHutaoPlugin | OnLoad/OnInstall/OnEnable/OnDisable/OnUninstall | Lifecycle entry instance |
| IPluginContext | PluginId/Name/Version, PackageDirectory/DataDirectory, AbiMajor/ApiMinor, Settings/Notifications/Dispatcher/Dialogs/Contributions/Ui, Log, GetService(Guid) | Ограниченный context от host |
| IPluginSettings | RegisterInt32/Boolean/String, GetInt32/Boolean/String, SetInt32/Boolean/StringAsync, ResetAsync, Subscribe | Settings; Set/Reset возвращают IAsyncAction |
| IPluginNotifications | Show(kind,message) | Notifications |
| IPluginDialogs | ShowMessageAsync(title,message,primary,secondary) | `IAsyncOperation<DialogResult>` |
| IPluginDispatcher | HasThreadAccess, InvokeAsync(IPluginAction) | Единственный ABI entry worker→UI |
| IPluginAction | Invoke() | Запланированный синхронный callback |
| IPluginContributions | RegisterCommand, RegisterNavigationItem, RegisterView | Возвращает IPluginRegistration |
| IPluginRegistration | Revoke() | Идемпотентный revoke в UI STA |
| IPluginViewFactory | CreateView(viewId) | Возвращает IPluginView |
| IPluginView | Element, OnClosing | Реальный UIElement и cleanup при закрытии |
| IPluginCommand | ExecuteAsync(commandId) | Возвращает IAsyncAction |
| IPluginSettingObserver | OnChanged(name) | Observer сохранённой setting |
| IPluginUi | LoadXaml(relativePath), ParseXaml(markup) | Loose XAML |

GetService распознаёт только разрешённые IID services выше; неизвестный Guid возвращает null. Получение service не обходит проверки capability и phase. Не запрашивайте IServiceProvider, Window, ViewModel, IMessenger, database или game-injection interfaces приложения. WinRT QI (QueryInterface) не является security boundary; host проверяет права при каждом вызове.

```cpp
auto settings = context.Settings();
settings.RegisterInt32(L"Counter", 0, L"Clicks");
// active:
co_await settings.SetInt32Async(L"Counter", settings.GetInt32(L"Counter") + 1);
auto dispatcher = context.Dispatcher();
winrt::apartment_context ui;
co_await winrt::resume_background();
// action реализует IPluginAction и является agile WinRT object
co_await dispatcher.InvokeAsync(action);
co_await ui;
auto result = co_await context.Dialogs().ShowMessageAsync(L"Plugin", L"Done", L"OK", L"Cancel");
```

Полный пример coroutine, IPluginAction, registration token и get_strong — `samples/CppCore/TestPlugin.cpp`. Сохраняйте lifetime object через coroutine suspension. Worker не использует Context. Callback и Dispatcher должны поддерживать IAgileObject (object, доступный между COM apartments) или проверенный marshaling. Не блокируйте UI в ожидании co_await.

## 5. Ошибки и ограничения

- 14 фиксированных core IID берутся из IDL. Новые business interfaces — из C# Authoring, с явно заданными стабильными IID; не меняйте порядок существующих interfaces.
- HRESULT errors: неверные entry arguments, ABI mismatch, permission, thread и resource преобразуются generated projection в language exceptions. В C++ используйте hresult_error / check_hresult, в C# — exceptions и Task. Сохраняйте исходное сообщение на plugin boundary и в event handlers.
- Contribution: до 16 view, 16 navigation items и 64 command на plugin. Локальный ID — максимум 64 ASCII-символа, начинается с буквы/цифры, может содержать ._-, сравнивается без учёта регистра. Заголовок 1–128 символов; navigation glyph — один Unicode scalar или пустая строка.
- Residency module: в одном process ID может соответствовать только одной версии/path/hash. Disable отзывает contribution, но не выгружает DLL. Ошибочный module помещается в quarantine до следующего запуска процесса. Native code не является sandbox.
- Источники истины: HutaoPlugin.idl, HutaoPlugin.hpp и C# facade SDK. Этот документ не вводит не реализованные host services.
