# SDK 2.0: Authoring бизнес-сервисов по модели C# First (приоритет Native AOT)

## Архитектура и назначение

Сервисы приложения Snap Hutao работают в собственном DI-контейнере. Плагин использует только проекции публичных WinRT-интерфейсов и не ссылается на бизнес-реализацию приложения и не перекомпилирует её. **C# First** означает: новые бизнес-ABI определяются интерфейсами C#, CsWinRT Authoring генерирует WinMD, затем CsWinRT / C++/WinRT создают ABI-код для потребителей. Это не экспорт всех публичных методов через runtime reflection и не автоматическое совместное использование CLR-объектов.

```mermaid
flowchart LR
  A["C# interfaces contracts/Services"] --> B["CsWinRT Authoring"]
  B --> C["Services.winmd"]
  D["Существующий core IDL"] --> E["MIDL → Contracts.winmd"]
  C --> F["Единый C# Projection"]
  E --> F
  C --> G["C++/WinRT"]
  E --> G
  F --> H["Application / C# Native AOT plugin"]
  G --> I["C++ plugin"]
  H --> J["GetService(IID) → реальный DI service приложения"]
  I --> J
```

Существующие HutaoPluginCreate, 14 core-интерфейсов и IID не меняются. Новые business contracts больше не пишутся вручную в IDL. Production main project продолжает реализовывать бизнес-логику; проект Authoring только компилирует публичные contracts. Эта граница сборки предотвращает циклы зависимостей и попадание реализации приложения в плагин.

## Почему не включить CsWinRTComponent для всего приложения?

CsWinRT 2.3.1 Authoring — генератор component, сканирующий публичные API, а не генератор proxy, автоматически выбирающий все CLR-методы с произвольным атрибутом. В `Service/Game/IGameService.cs` текущего приложения есть сигнатуры `ValueTask<ValueResult<bool,string>>`, `Func<string,Task<ValueResult<bool,string?>>>`, `GameAccount`, `IAdvancedCollectionView<GameAccount>`. Их нельзя напрямую использовать в WinRT ABI. Также пришлось бы проверять существующие XAML-типы, публичные generic-типы, DI и другой generated code. Подавлением диагностик нельзя сделать эти типы допустимыми для ABI.

Публичные contracts находятся в отдельном Authoring project. Он запускает полный pipeline генерации component и создаёт WinMD, а приложение продолжает реализовывать services. Такая граница позволяет Projection сначала прочитать contracts, а затем быть подключённым к приложению. Если генерировать contracts внутри приложения, Projection будет зависеть от приложения, а приложение — от Projection, образуя цикл project reference.

При добавлении service сначала определите совместимый с WinRT interface в `contracts/Services` и назначьте стабильный IID (идентификатор интерфейса), затем пересоберите Projection и реализуйте авторизацию и dispatch в `PluginHostContext` приложения. Например, асинхронный метод, возвращающий строку, использует `IAsyncOperation<string>`; host внутри адаптирует существующий async service к этому WinRT-интерфейсу. Сигнатура interface и реализация host могут развиваться независимо.

### Воспроизведение диагностики Authoring для всего приложения

Задайте встроенному параметру CsWinRT `CsWinRTComponent` значение `true` в командной строке, чтобы повторить эксперимент для всего приложения. Project приложения включает диагностическое логирование и передаёт существующие `Contracts.winmd` и `Services.winmd` как входы для разрешения ссылок интерфейсов. MSBuild обычно передаёт свойства `-p` в project references; приложение использует `GlobalPropertiesToRemove`, чтобы параметр действовал только для него. Отдельный contract project продолжает генерировать WinMD по своей конфигурации.

```powershell
$project = '.\src\Snap.Hutao.Remastered\Snap.Hutao.Remastered\Snap.Hutao.Remastered.csproj'
dotnet build $project -c Debug -p:Platform=x64 -p:CsWinRTComponent=true -tl:off -bl:authoring.binlog
```

Ищите диагностику CsWinRT в `authoring.binlog`. CsWinRT 2.3.1 прекращает Authoring при публичном объявлении, не соответствующем правилам WinRT; частичный WinMD только с допустимыми интерфейсами не создаётся. Для типов вроде `ValueTask<ValueResult<...>>` сначала определите WinRT-совместимый service interface, затем адаптируйте существующий return type внутри host. `CsWinRTIncludes` на стороне consumer ограничивает только namespace, для которых генерируется projection; он не меняет публичные объявления, анализируемые генератором component. Отдельный Authoring project также сталкивался с проблемой WinMD-only режима: генерировался `ExportsType.g.cs`, но отсутствовал нужный `WinRT.Module`. См. механизм сборки ниже. Успешная миграция приложения требует, чтобы публичные interfaces прошли анализ, generated WinMD можно было использовать из consumer, а обычная и Native AOT сборки прошли проверку на Windows. См. [реализацию генератора CsWinRT 2.3.1](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs#L151-L189) и [SourceGeneration #1](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/issues/1).

## Первый реальный service: IHutaoGamePathService

Source: `src/Snap.Hutao.Plugin.SDK/contracts/Services/IHutaoGamePathService.cs`.

```csharp
[Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
public interface IHutaoGamePathService
{
    IAsyncOperation<string> LocateAsync();
}
```

- IID фиксирован. Не меняйте порядок методов существующего interface. Для несовместимых расширений в будущем создавайте новый interface и новый IID.
- `LocateAsync` использует существующий `IGameService.GetGamePathAsync()` приложения (который внутри вызывает `IGamePathService.SilentLocateGamePathAsync()`). При успехе возвращает path, при отсутствии — пустую строку; исключения передаются через HRESULT/асинхронный WinRT object. Service может синхронизировать найденный game path с настройками приложения, поэтому это не строго read-only запрос.
- Package должен объявить capability `"game-path"`. Host проверяет capability при выдаче object и при каждом вызове. Также необходимы активная фаза и UI STA. Async task входит в session DrainAsync. Кэширование interface не позволяет обойти проверки после shutdown. Это не sandbox безопасности ОС.
- PrototypeHost не ссылается на game service приложения. Он предоставляет явный synthetic fixture path через тот же async interface; настоящую production DI нужно проверять в основном приложении.

C# plugin:

```csharp
Context.RegisterCommand("locate", "Locate game", async () =>
{
    var service = Context.GamePath;
    if (service is null) return; // Нет разрешения, старый host или service недоступен
    string path = await service.LocateAsync();
    // Непустой path означает успех поиска.
});
```

C++/WinRT (режим header):

```cpp
#include <winrt/Snap.Hutao.Plugin.Services.h>

using namespace winrt::Snap::Hutao::Plugin::Services;

auto service = context.GetService(winrt::guid_of<IHutaoGamePathService>()).try_as<IHutaoGamePathService>();
if (service)
{
    auto path = co_await service.LocateAsync();
}
```

В режиме module используется `import winrt.Snap.Hutao.Plugin.Services;`, см. samples/CppCore. Не вызывайте service напрямую из worker; используйте существующий dispatcher для возврата в UI. C# facade преобразует конкретный interface вместо reflection-поиска произвольных service types. Для создания game service не нужны новая активация runtimeclass или DllGetActivationFactory.

## Механизм сборки и AOT

Authoring project задаёт `CsWinRTComponent=true` и использует полный pipeline генерации component; `CsWinRTGenerateWinMDOnly` не включается. В CsWinRT 2.3.1 включение обоих параметров генерирует `ExportsType.g.cs`, но пропускает требуемый `WinRT.Module`, вызывая CS0234. Отключите `CsWinRTGenerateProjection` и `CsWinRTAotExportsEnabled`. Хотя code component создаётся, consumers используют только его WinMD и не подключают/активируют Authoring assembly. См. [Engineering Notes](PluginSDK2-EngineeringNotes.md). Source: [Generator.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Generator.cs), [Helper.cs](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/src/Authoring/WinRT.SourceGenerator/Helper.cs), [Authoring.targets](https://github.com/microsoft/CsWinRT/blob/2.3.1.260716.1/nuget/Microsoft.Windows.CsWinRT.Authoring.targets).

Projection ссылается на Authoring project через `ReferenceOutputAssembly=false`; generated `Services.winmd` помещается в `artifacts/metadata` и становится CsWinRTInputs вместе с существующим `Contracts.winmd`. Оба namespace включаются в CsWinRTIncludes. Приложение и C# plugins используют только Projection; C++ Core и внешние C++ templates ссылаются на оба WinMD. Build-Sdk.ps1 распространяет Services.winmd вместе с native SDK. Projection DLL C# NuGet содержит новый interface и не добавляет runtime dependency на Authoring DLL.

При генерации `Contracts.winmd` MIDL (компилятор определения интерфейсов) сначала использует Windows SDK из `TargetPlatformVersion` проекта — сейчас 10.0.26100.0. Если эта версия неполная, выбирается более новая полностью установленная версия. Инструменты MIDL, `Windows.winmd` и headers всегда берутся из одного SDK. Выбранная версия записывается в build output.

PluginHostContext приложения — видимый source generator partial type, напрямую реализующий generated interface. AOT optimizer CsWinRT 2.x может анализировать его CCW (wrapper для публикации managed object в COM) и закрытый ABI `IAsyncOperation<string>`. При OptIn вместо Auto добавляйте требуемые metadata, например GeneratedWinRTExposedType, в исходное объявление по диагностике; не добавляйте атрибуты только в output другого Roslyn generator. Runtime reflection scan, ручного vtable и дополнительного .NET runtime нет. При Native AOT publish всё равно проверяйте analyzer warnings и lifetime async/COM reference.

## Как приложение использует SourceGeneration

[SourceGeneration PR #2](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/pull/2) уже объединён. Приложение восстанавливает [версию 1.3.19](https://www.nuget.org/packages/Snap.Hutao.Remastered.SourceGeneration/1.3.19) из стандартного NuGet source; версия указана в корневом `Directory.Packages.props`. Этот Roslyn source generator создаёт dependency properties, код binding и diagnostics для C# types. Компиляцию Windows Runtime contracts в WinMD выполняет CsWinRT в отдельном Authoring project.

Если компиляция сообщает `SHSGAOT`, найдите исходное объявление типа по диагностике. Два Roslyn source generator читают одинаковые входные объявления; нельзя предполагать, что один generator видит property, только что созданный другим в той же компиляции. WinRT AOT opt-in metadata добавляйте в исходный code согласно диагностике. [Руководство проверки source generator](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered.SourceGeneration/blob/main/docs/developer-validation.md) объясняет запуск tests, проверку generated files и фактически восстановленной приложением версии.

## Локальная проверка (на Windows ещё не выполнялась)

1. В корне SDK выполните команды ниже и проверьте два WinMD, generated source Projection и фиксированный IID IHutaoGamePathService.
```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64 -tl:off
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64 -tl:off
Get-ChildItem .\artifacts\metadata\*.winmd
```
2. Пересоберите SDK solution в VS Release x64, опубликуйте CSharpAot NativeAot, выполните `Pack-Samples.ps1 -Configuration Release`.
3. Запустите JIT и Native AOT PrototypeHost, загрузите packages CppCore и CSharpAot, выполните Exercise C# First service. Fixture path должен быть непустым, должен появиться success log, а доступ к UI thread после await должен быть корректным.
4. Установите те же packages в обе production-конфигурации приложения и выполните command. Поставьте breakpoint в `PluginService.LocateGamePathAsync` и `IGameService.GetGamePathAsync`, чтобы проверить вызов существующего DI service. Пустая строка при неуказанном/ненайденном path — допустимый business result.
5. Удалите game-path из manifest и упакуйте заново; GetService должен вернуть null. Вызов ранее полученного через QI interface тоже должен быть отклонён. Проверьте вызовы при shutdown и из worker, исходный HRESULT, повторные вызовы, disable/re-enable.
6. Проверьте SDK package и внешние templates: Authoring implementation DLL не должна становиться runtime dependency. Проверьте совпадение WinMD/IID между build и языками. Записывайте каждый результат как Pass/Fail/NotRun; успешные generator tests не доказывают успешность Windows ABI.

На данный момент реализован и закоммичен только первый реальный business service C# First и путь его использования. Остальные business capabilities Hutao ещё не перенесены; старый core IDL сохранён. Windows build, AOT publish, все четыре комбинации, production service, negative cases и внешняя дистрибуция имеют статус NotRun.
