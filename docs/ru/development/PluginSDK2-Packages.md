# Формат package SDK 2.0 и поведение runtime host

## 1. Manifest schemaVersion 2

`.hutao` — ZIP package, а не assembly. В корне ZIP обязательно должен быть `manifest.json`, а все прочие обычные файлы должны быть перечислены в `files`. В исходном проекте редактируйте `manifest.template.json`; packager формирует `files`. Минимальный пример с programmatic UI:

```json
{
  "schemaVersion": 2,
  "id": "Example.MyPlugin",
  "name": "My Plugin",
  "version": { "major": 1, "minor": 0, "patch": 0 },
  "author": ["Example Author"],
  "description": "Example programmatic plugin",
  "api": { "major": 1, "minMinor": 0 },
  "minHostVersion": "1.0.0",
  "runtime": { "kind": "winrt-native", "architecture": "x64", "entry": "bin/x64/MyPlugin.dll" },
  "ui": { "mode": "programmatic" },
  "capabilities": ["navigation", "notifications"]
}
```

| Field | Тип и ограничения |
|---|---|
| schemaVersion | Integer 2 — формат manifest package |
| id | 1–128 ASCII-символов; начинается с буквы/цифры, далее допустимы alphanumeric ._-; запрещены `..`, точка в конце и device name; уникален без учёта регистра |
| name | 1–128 символов; читаемое имя, не ID |
| version | major/minor/patch; каждый — неотрицательный Int32 |
| author | 1–16 непустых author string, каждый максимум 128 символов |
| description | String до 4096 символов; может быть пустым |
| iconPath | Необязательный относительный path, который должен присутствовать в files |
| minHostVersion | Version из трёх частей; host сравнивает первые три части product version. 1.0.0 — placeholder тестового примера, не заявление о поддержке старого host |
| api | major=1, minMinor=0; другие значения сейчас отклоняются |
| runtime | kind=winrt-native, architecture=x64, entry=bin/x64/xxx.dll |
| ui.mode | none / programmatic / loose / compiled |
| ui.metadataProvider | Нужен только для compiled; полное имя component WinRT runtimeclass, например TestPlugin.Native.XamlMetaDataProvider |
| capabilities | Массив уникальных capability string; см. ниже |
| gameLibraries | Необязательный массив до 16 уникальных top-level path `inject/*.dll`; одновременно требуется game-libraries capability, включение в files и проверка native x64 PE |
| files | Генерируется как `[{path,sha256}]`; 64 hex-символа в нижнем регистре; сам manifest.json включать нельзя |

`schemaVersion` задаёт формат manifest; `api.major/minMinor` — версию binary interface (ABI) host/plugin; `version` автор увеличивает для каждого выпуска. В старых manifest SDK 1.x нет `schemaVersion` или полей v2 `runtime`, `api`, `ui`, `files`. Host показывает их как SDK 1.x и просит автора пересобрать с SDK v2. Если `schemaVersion` отсутствует, но есть поля v2, это manifest error.

Для compiled package одноимённый PRI размещается рядом с entry DLL и включается в `files`. Имя component DLL без расширения должно совпадать с component prefix в XAML URI. XBF хранится в PRI как EmbeddedData для MRT (Modern Resource Technology) host.

Соответствие capability:

| capability | Service |
|---|---|
| settings | IPluginSettings |
| notifications | IPluginNotifications |
| navigation | IPluginContributions.RegisterView / RegisterNavigationItem |
| commands | IPluginContributions.RegisterCommand |
| dialogs | IPluginDialogs |
| xaml | IPluginUi; только loose mode |
| game-path | C# First service поиска game path; может синхронизировать уже найденный приложением путь и требует active UI STA |
| game-libraries | Объявляет сторонние library для существующего Island game-launch flow; не произвольный process-control WinRT service |

Mode `none` запрещает navigation; `compiled` запрещает xaml. Dispatcher, Log, lifecycle metadata не требуют отдельной capability. Capability ограничивает SDK API, но **не может запретить native code внутри процесса обращаться к файлам, сети и памяти**; это не sandbox.

## 2. Staging и проверка

```text
stage/
  bin/x64/MyPlugin.dll
  bin/x64/OptionalNativeDependency.dll
  views/Main.xaml
  assets/icon.png
```

Размещайте `manifest.template.json` вне staging. Entry должен существовать и быть native x64 PE DLL без CLR CorHeader. Packager перечисляет обычные файлы staging, сортирует paths ordinal и задаёт фиксированный timestamp ZIP entry. Для повторяемого hash нужны те же input bytes и toolchain. Path использует `/`, относительный, максимум 1024 символа (каждый сегмент максимум 255). Запрещены `..`, backslash, colon, завершающий пробел/точка, device name, control character, reparse point, case-insensitive дубликаты и конфликт file/directory. Лимиты: package 256 MiB, entry 256 MiB, общий распакованный объём 512 MiB, не более 4096 ZIP entry, manifest 256 KiB, `.xaml` 1 MiB, icon 4 MiB. Повторяющиеся JSON properties отклоняются. Проверка не исполняет сторонние DLL. PE validation не гарантирует exports, dependencies и ABI compatibility; при activation всё равно проверяйте HutaoPluginCreate и IID IHutaoPlugin.

`PluginPack.exe pack <manifest-template> <staging-dir> <output.hutao>` создаёт и проверяет package, выводит SHA256. `verify <package>` показывает ID, version и SHA256. Exit code 0 — успех, 1 — ошибка операции, 2 — неверное использование команды. SHA256 ZIP не является подписью или аутентификацией издателя; пользователь должен проверить источник.

## 2.1 Объявление game extension libraries (миграция v1 inject/)

Новый host не обрабатывает DLL только потому, что она лежит в каталоге. Автор package должен явно объявить capability game-libraries и перечислить файлы в `gameLibraries`. Это отличается от `runtime.entry`: последний — entry SDK plugin, исполняемый внутри host; gameLibraries — extension libraries существующего game-launch service. Для них не нужен export HutaoPluginCreate, но DLL должны быть native x64. Необъявленные файлы `inject/` автоматически не загружаются. Валидный v2 plugin `runtime.entry` всё равно обязателен.

Пример для разрешённого game extension:

```json
"capabilities": ["game-libraries"],
"gameLibraries": ["inject/ExampleGraphicsExtension.dll"]
```

Предполагается `ui.mode=none` и отсутствие других host contribution. Все объявленные файлы должны находиться в staging и быть добавлены PluginPack в hash manifest files. В trust dialog package показывает запрос и риск этой capability. В snapshot существующего Island launch flow попадают только active и одобренные plugins; файлы проверяются перед запуском и hash перепроверяется перед использованием. Disable влияет на следующий запуск, но не выгружает library, уже загруженную работающей игрой. Disable после создания launch snapshot не отзывается для этого snapshot; не изменяйте package во время startup. Resume, обычный non-Island launch и PrototypeHost не исполняют game extension library. Это не API управления произвольным PID/process и не гарантия совместимости со сторонними компонентами, anti-cheat или версиями игры. Используйте только там, где это разрешает игра.

## 3. Хранение и trust production install

Пути ниже находятся под фактическим HutaoRuntime.DataDirectory:

```text
Plugins/
  Example.MyPlugin.hutao                 # постоянное намерение enabled
  OtherPlugin.hutaodisabled              # намерение disabled
  Example.MyPlugin/
    Counter.json
    Message.json
    data/
  .sdk2-state/
    host.lock
    running
    Example.MyPlugin/
      state.json
      pending.hutao                     # во время stage update
      backup.hutao                      # после применения update до первого успешного enable
    workspaces/<process-generation>/<id>/...
```

Plugin management сканирует и проверяет package, не map-ит DLL. Дублирующиеся ID, конфликтующие suffix или несовпадающее имя file/manifest ID не исполняются. После подтверждения пользователь должен вручную переместить один конфликтующий file и обновить список. Установка `.hutaodisabled` только сохраняет проверенный package. Установка `.hutao` сначала показывает фактические ID/version/ZIP SHA256 и предупреждение об одинаковых правах в процессе; после доверия пользователя host устанавливает и включает package. При enable повторно проверяются точный hash и распакованные файлы. Старые ZIP и managed DLL не исполняются. Production host не загружает bare DLL для разработки.

`state.json` записывает SHA256 одобренного package, SHA256 успешного install callback, hashes ожидающего update/backup, ошибки и поколение процесса staging. Package suffix обозначает намерение enabled, а не состояние active session. Host фиксирует suffix enabled и публикует contribution только после успешных OnLoad/OnInstall/OnEnable. При ошибке context очищается, disabled package и error record сохраняются, а тот же изолированный module не запускается повторно.

При обычном запуске auto-enable применим только к одобренным, неизменённым, совместимым package с suffix `.hutao` и без pending update. Elevated process пропускает auto-enable; для каждого явного enable требуется подтверждение. Если после аварийного завершения остался marker `running`, host переходит в recovery mode и пропускает auto-enable, но пользователь может явно включить plugin вручную. `host.lock` не позволяет нескольким SDK2 host управлять одним data directory; используйте отдельный data directory для каждого profile. Нормальный shutdown закрывает active instance и сохраняет намерение enabled; аварийный shutdown не гарантирует callbacks.

Workspace — это проверенное содержимое, распакованное для текущего процесса, а не user data directory. После map module остаётся resident до завершения процесса; disable не перезаписывает и не удаляет отображённые файлы. При повторном enable того же package проверяются набор workspace file и hashes. При следующем получении exclusive lock старые workspace очищаются; при reparse point или I/O error host записывает проблему и пропускает их.

## 4. Update, rollback, uninstall

Чтобы обновить plugin, выберите Update в plugin manager. Package должен иметь тот же ID, более высокий трёхчастный version, совместимость с host ABI/version; пользователь подтверждает hash. Текущий процесс только stage-ит обновление, без hot-replace; active plugin может продолжать работу. После перезапуска выберите Apply staged update (сейчас требуется явное применение, а не тихая авто-замена). Host сохраняет старый ZIP как backup, проверяет pending и атомарно заменяет его новым disabled package. Пользователь включает новую версию; после успеха backup удаляется, при ошибке остаётся для rollback.

Rollback: до применения отмените staging. После применения, если новая версия ещё не была успешно включена, восстановите проверенный старый ZIP как disabled и удалите approval; пользователь должен снова подтвердить trust. Если текущий процесс уже map-ил новую версию, перед enable восстановленной версии нужен ещё один restart. При прерванном update проверьте `state.json` и SHA256 pending/backup; если file и marker не совпадают, не доверяйте другому file автоматически. Механизм recovery ещё требует fault-injection test и не является проверенным полным transaction log.

Uninstall active instance сначала логически отключает его и отзывает UI, затем вызывает OnUninstall. При ошибке disabled package сохраняется и ошибка показывается. Uninstall disabled/legacy package не запускает DLL ради callback. По умолчанию settings/data в `Plugins/<id>` сохраняются; пользователь может явно подтвердить ручное удаление при завершении приложения. Текущая миграция старого package явная: uninstall старый ZIP (data остаются), затем install пересобранного SDK2 package с тем же ID. Совместимость со старым AssemblyLoadContext или injection API не гарантируется.

## 5. Безопасность и выпуск

Native plugins имеют те же права ОС в процессе, что и host. Вредоносный или ошибочный code может повредить host, читать данные или вызвать crash. Распространяйте только доверенный code и указывайте его источник, version, SHA256 и запрошенные capabilities; permission declaration и hash не обеспечивают изоляцию. Плагин не должен перезаписывать файлы host, принудительно выгружать Native AOT module, ссылаться на internal assembly, устанавливать global resource hook или выполнять произвольную reflection injection. Существующее расширение host inject/ восстановлено явным объявлением выше; необъявленные file не загружаются. SDK2 ABI не раскрывает произвольные process-control services. Для других business extension point проектируйте и проверяйте новые interfaces/IID отдельно.
