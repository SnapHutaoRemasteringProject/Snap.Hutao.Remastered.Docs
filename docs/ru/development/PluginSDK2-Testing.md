# Проверка SDK 2.0, troubleshooting и миграция v1

Сначала прочитайте [Архитектуру и модель разработки](PluginSDK2-Architecture.md). Исторические ошибки build/runtime, исходные диагностики, fix commits и границы проверки собраны в [Engineering Notes](PluginSDK2-EngineeringNotes.md). Эта страница описывает regression tests текущей версии; старый Pass не считается текущим Pass.

Проверки WinMD/IID, четырёх комбинаций и настоящей DI для нового C# First service описаны в [Authoring verification](PluginSDK2-Authoring.md). Запустите Exercise C# First service в обоих core examples. PrototypeHost использует fixture; в production app поставьте breakpoint и убедитесь, что реально вызывается IGameService.GetGamePathAsync.

## 1. Сборка и regression

### A. Повседневная отладка в Visual Studio

1. Закройте предыдущий PrototypeHost. Откройте `src/Snap.Hutao.Plugin.SDK/Snap.Hutao.Plugin.SDK.slnx`, выберите Debug | x64 и выполните Build Solution. MIDL/projection и обе C++ DLL генерируются при Build автоматически.
2. В Samples щёлкните TestPlugin.Aot правой кнопкой → Publish → NativeAot → Publish. Проверьте `artifacts/aot-plugin/TestPlugin.Aot.dll`. Обычный C# Build эту операцию не заменяет.
3. Из терминала в корне SDK упакуйте samples (единственный повседневный script):

```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

Только для повторной публикации C# добавьте `-Sample CSharpAot`; если изменён один C++ example — `-Sample CppCore` или `-Sample CppCompiled`. Script не запускает Build/Publish. Перед изменением C# закройте host; упаковывайте только после успешного Publish. При необходимости очистите старый `artifacts/aot-plugin`. Не считайте старые файлы результатом нового publish.

4. Назначьте PrototypeHost startup project и нажмите F5. Перед сменой package полностью закройте process и запустите снова.

| Кнопка | Package | Проверяемые view |
|---|---|---|
| C++ core | artifacts/TestPlugin.Native.Core.hutao | programmatic, loose |
| C++ compiled (experimental) | artifacts/TestPlugin.Native.hutao | main, x:Bind, Click |
| C# AOT sample | artifacts/TestPlugin.hutao | main, binding, programmatic |

Launcher примера принимает только path. Нажмите Inspect and load → Trust this package; выберите каждый Plugin view и нажмите controls. В C# main проверьте counter, редактирование и Save; в binding — OneWay/TwoWay и ICommand. Выберите Exercise ABI → Run command → нажмите OK в dialog; убедитесь в Command completed. Затем Disable and re-enable, Uninstall session. У bare DLL нет проверенного resource manifest, поэтому обычные UI-тесты запускайте на `.hutao`.

### B. Матрица Release host

1. В VS выберите Release | x64 и Build Solution. Если менялся C# plugin, повторно Publish TestPlugin.Aot (NativeAot).
2. В корне SDK выполните `pwsh -File .\build\Pack-Samples.ps1 -Configuration Release`.
3. PrototypeHost → Publish → JitRelease → Publish создаёт `artifacts/jit-host/PrototypeHost.exe`; затем NativeAot → Publish создаёт `artifacts/aot-host/PrototypeHost.exe`. В обоих каталогах должен быть resources.pri. Не смешивайте и не перезаписывайте директории двух publish.
4. Запустите оба опубликованных EXE и повторите три package из A; перед сменой package закрывайте process. F5 Debug не равен Release Native AOT.
5. Package negative cases: запустите `build/Test-Packaging.ps1` (только regression для maintainer). Диагностика обычной managed DLL описана ниже.

Test workspace расположен в `LocalAppData/Snap.Hutao.Plugin.SDK.Tests` и изолирован от production app; install marker хранится в памяти test process.

## 2. Основные случаи и доказательства

| ID | Действия | Ожидаемый результат |
|---|---|---|
| ABI-01 | Загрузить C++ core / C# AOT в каждый host | Export, QI, OnLoad, OnInstall, OnEnable завершились; виден настоящий UIElement |
| UI-01 | Выбрать programmatic view, нажать Button | Текст native control меняется, появляется notification; XAML parsing не используется |
| UI-02 | Выбрать loose view и нажать кнопку | Загружается `.xaml` из manifest; named control и Click callback работают |
| UI-03 | В C# Binding view нажать Increment, изменить Message и Save | Counter OneWay обновляется, TextBox TwoWay обновляет draft, ICommand запускается; повторное открытие показывает сохранённое значение |
| ASYNC-01 | Выбрать Exercise ABI и Run command | int/bool/string settings проходят round-trip; worker не имеет UI access, dispatcher callback имеет; dialog OK; два C# Task.Yield и assertions этапов проходят |
| LIFE-01 | Disable and re-enable | После OnDisable пропадают UI/contribution; новый instance того же package/module запускает OnLoad/OnEnable; OnInstall не повторяется |
| LIFE-02 | Uninstall session | Для active вызываются OnDisable/OnUninstall; FreeLibrary отсутствует |
| LIFE-03 | Заставить plugin выбросить exception; повторить enable/disable и open/close | HRESULT/log точны; нет duplicate contribution, утечки view/event/observer; failed module нельзя заменить в этом process |
| PKG-01 | Test-Packaging.ps1 | Валидный package проходит; лишний file, path traversal, регистровый конфликт, отсутствующий manifest, изменённая DLL отклоняются |
| PKG-02 | Добавить managed DLL, неверную architecture, повторный ID или hash | pack/verify/install отклоняют; scan не запускает DLL |
| SEC-01 | Отклонить trust, изменить package, elevated запуск, abnormal exit | Несогласованный hash не загружается; elevated host не auto-enable; running marker включает recovery mode |
| SET-01 | Изменить/Reset на странице настроек приложения, restart | Cache и persistent files совпадают, plugin page обновляется; I/O failure не объявляется успехом |
| UPDATE-01 | Установить test v1, stage v2, restart/apply/enable | Старый process не заменяет module; backup хранится до успеха новой версии; проверить interruption и rollback |
| GAME-01 | Проверить отсутствующую capability, незаявленный path, повторную declaration, неверный PE, изменённый package | Validator отклоняет; game не запускается |
| GAME-02 | В изолированной среде, разрешённой игрой, проверить Island launch extension одобренного active package | Только заявленные libraries попадают в этот запуск; неодобренные/disabled, обычный launch и Resume не добавляют их; совместимость не гарантируется (NotRun) |
| NAV-01 | Несколько plugin contribution, navigation/back между страницами, перестройка window | Встроенная navigation работает; ID plugin уникальны; PluginHostPage отображает view и закрывает при уходе |
| BUILD-01 | Production app JIT/AOT MSIX и поддерживаемый unpackaged запуск | Install, navigation, notification, settings, exit работают; старое release behavior не регрессирует |

### Полная матрица host × plugin

| Output plugin | JIT PrototypeHost | Native AOT PrototypeHost |
|---|---|---|
| C++ Core (programmatic UI, loose .xaml) | Положительный запуск | Положительный запуск |
| C++ Compiled (XBF, x:Bind) | Положительный эксперимент | Положительный эксперимент |
| C# Native AOT | Положительный запуск | Положительный запуск |
| Обычная C# IL DLL (PublishAot=false, bare DLL) | Подтверждённый пользователем отказ: export отсутствует | Наблюдались EntryPointNotFoundException / Win32 127 |

Для первых шести комбинаций отдельно записывайте фактические результаты; compiled XAML остаётся экспериментом. Последние два случая — диагностика, а не поддержка обычных managed plugin. Debug entry для bare DLL в PrototypeHost не добавляет PE pre-check, чтобы увидеть реальную ошибку Windows LoadLibraryExW или CsWin32 GetProcAddress. Production `.hutao` по-прежнему требует native x64 DLL и сохраняет проверку CorHeader. Соберите отдельный диагностический sample, не перезаписывая Native AOT output:

```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```

Script подменяет entry валидного package обычной managed DLL и пересчитывает правильный SHA256, а затем требует отказа verify; поэтому нельзя объяснить отказ только неверным hash. Затем отдельно запустите JIT/AOT PrototypeHost, вручную введите полный path bare DLL (не упаковывайте её), нажмите Inspect and load и проверяйте только доверенный sample, собранный локально. Запишите успех LoadLibraryExW. При неудаче — Win32Exception.NativeErrorCode; если mapping успешен, но HutaoPluginCreate нет, запишите EntryPointNotFoundException CsWin32 GetProcAddress. 2026-11-27 пользователь сообщил, что оба host не загрузили обычную IL DLL; предоставленный AOT log показал успешный LoadLibraryExW и ERROR_PROC_NOT_FOUND (127) у GetProcAddress(HutaoPluginCreate). JIT также завершился неудачно, но полный stack не предоставлен. Это подтверждает, что обычный Build не создаёт native export; ALC managed loader не возвращается. Для каждого случая записывайте commit, SDK version, host path, package SHA256, Windows build, log, Pass/Fail/NotRun. В production Snap Hutao compiled mode подключён, но фактические build/runtime тесты ещё нужны.

C++ compiled — отдельный эксперимент: пересоберите CppCompiled, упакуйте новый package только с DLL + PRI, выберите C++ compiled (experimental), проверьте Generated InitializeComponent returned, `[PluginPRI] Last embedded resource` с component resource (не none), текст x:Bind и Click. Затем тестируйте theme, nested controls, одноимённые resources, несколько plugins и оба опубликованных host. Также нужно проверить AddOtherProvider стандартного App template. Неудача не отменяет core programmatic/loose тесты. Production app теперь может install/enable compiled; повторите те же шаги для C#. Дополнительно проверьте два export через `dumpbin /exports`, убедитесь через `makepri dump`, что оба XBF являются EmbeddedData, и проверьте counter/theme text на Binding page.

## 3. Текущее состояние и release gate

Ранее сообщённые реальные тесты (старый Debug harness): обе DLL были собраны/publish и упакованы, оба plugin загрузили UI. C++ compiled Page работал в старом варианте с отдельным XBF/absolute URI; позднее пользователь подтвердил новый PRI-only path (см. E22 ниже). 2026-11-27 пользователь также подтвердил нормальную загрузку C++ Core до разделения проектов. Новые раздельные project, стандартное расширение и матрица шесть позитивных/два негативных требуют повторной проверки. C# Exercise ABI ранее завершился Expected UI STA; полной regression evidence для последующего fix synchronization context нет. Старые JIT/AOT published host оба завершались FailFast при старте; позже добавлен стандартный WinUI template.

Структурные изменения этого цикла, integration production host, три core UI mode, Binding example, локальная SDK distribution, update recovery и test scripts — source implementation; **новых результатов build/run из Windows execution environment нет**. Реализацию нельзя считать тестовым Pass. До merge/release запустите тесты выше, особенно metadata provider стандартного WinUI, публикацию resources, C# AOT Binding, DI generator приложения, shutdown и fault injection update. Отличия от исходной Design.md: update требует явного restart приложения; старый package сначала удаляется с сохранением data, затем устанавливается новый; compiled XAML включён в production source path, но runtime не проверен; NuGet не опубликован; отсутствуют stress test ABI reference count, полный transaction fault injection и production performance baseline. Эти gate закрываются только реальными Windows log, это не скрытые promises совместимости.

## 4. Тестирование production application

Откройте `src/Snap.Hutao.Remastered/Snap.Hutao.Remastered.slnx` и используйте имеющиеся в repository flow build/publish MSIX для AOT/non-AOT. Не меняйте TFM приложения, Windows App SDK или CI publish configuration для обхода plugin problem. Сначала рекомендуется отдельный profile (repository поддерживает `SNAP_HUTAO_PROFILE_ROOT` только для unpackaged), чтобы не затронуть реальный Plugins directory пользователя. Установите оба core `.hutao` через plugin manager и выполните случаи выше; проверьте подтверждение elevated пользователя, нормальное завершение, эмуляцию crash, restart, update/rollback, список старых package и сохранение data. Production app содержит core host source; PrototypeHost компилирует эти file через Compile Link и не зависит от Snap.Hutao.Plugin.Host.dll.

## 5. Частые проблемы

| Error | Причина и проверка |
|---|---|
| MSB3073 Generate-Contracts.ps1 | Exit code внешнего script; используйте `-tl:off -v:normal`, чтобы увидеть реальный MIDL/MSVC/WinMD error |
| Package entry must be native x64 DLL | Обычный C# Build, неверная architecture или повреждённый PE; повторите Native AOT Publish |
| LoadLibrary / missing export | Проверьте `dumpbin /exports`, `/dependents`, entry point, VC runtime и native dependencies |
| XAML parsing failed / Cannot locate resource | Проверьте ui.mode, manifest paths, resource hash; для compiled проверьте component PRI, logical resource key и EmbeddedData candidate; не делайте вывод об ABI failure |
| Specified cast is not valid / CsWinRT1034 | Native AOT обрезал dynamic runtimeclass projection; аннотируйте фактическую цель cast через DynamicWindowsRuntimeCast |
| Expected UI STA / 0x8001010E | Worker вызвал host service либо synchronization context plugin runtime потерян в continuation. Проверьте CaptureDispatcher, UiCall и каждый await; не удаляйте CheckThread |
| 0xC000027B / 0xC0000602 | XAML stowed exception / fail-fast. Проверьте debugger `$stowedexception`, исходный HRESULT и startup-error.txt, а не только последний stack RaiseFailFastException |
| Debug работает, Publish падает при запуске | Сравните resources.pri, publish output, WinUI init. Стандартному project нужны App.xaml и generated InitializeComponent; PrototypeHost дополнительно проверяет наличие PRI |
| Plugin ID already mapped / restart required | Residency/quarantine module; закройте process, не вызывайте FreeLibrary |
| NU1507 | Warning нескольких NuGet sources при Central Package Management; настройте Package Source Mapping по реальным feeds, не путайте с AOT error |

## 6. Миграция v1 → v2

Полную построчную миграцию code см. в [Migration](PluginSDK2-Migration.md), compiled resources/PRI и примеры loose XAML — в [XAML](PluginSDK2-Xaml.md).

Старый Snap.Hutao.Plugin.SDK 1.0.0 был build-only NuGet package netstandard2.0 (`IncludeBuildOutput=false`), создававшим `.hutao` автоматически после обычного Build через `.targets/GenerateHutaoPlugin`. Старый TestPlugin также ссылался на приложение через ProjectReference и использовал [PluginMain], AssemblyLoadContext и внутренние host API. Старый README находится в parent удалённого commit 6ce3721469609913121c955c0115a01bde94dca5. Безопасного native hot reload он не предоставлял.

| Старое | Новое |
|---|---|
| SDK 1.0.0 build-only package | Настоящий C# facade NuGet + projection NuGet для SDK 2.0 |
| [PluginMain] | Export HutaoPluginCreate + `PluginExport.Create<T>` |
| ProjectReference на приложение | Удалить; подключить SDK, projection и подходящий WinAppSDK |
| Build создаёт managed DLL | PublishAot/NativeLib=Shared создаёт native DLL |
| GenerateHutaoPlugin / HutaoPluginOutputPath | Явные staging и PluginPack после Publish |
| Старая PluginScopedPage / host ViewModel | Возвращать настоящий UIElement; PluginHostPage управляет visual tree |
| Embedded .hxaml + runtime reflection | Объявленный в manifest `.xaml` + LoadXaml, events или AOT-generated Binding |
| Старая settings API | Register int/bool/string в OnLoad через `PluginSetting<T>`; одинаковый path совместим при совпадении имени/типа |
| inject/ | Явные gameLibraries + game-libraries capability восстанавливают старый Island extension; реальная игра ещё не проверена |
| Harmony patch | Общей замены нет; использовать публичные contribution interfaces, недостающие business extension проектировать отдельно |
| ALC unload | Логический disable; native module resident до завершения процесса |

Удалите старый package (settings/data не удаляйте), соберите SDK2 package с тем же ID и подтвердите trust заново. Сохраните имена и типы settings. Не имитируйте upgrade сменой manifest schemaVersion или DLL filename. Завершение миграции подтверждается реальным package, четырьмя комбинациями и production app regression.

### Проверка PRI-only package (maintainer)

В SDK root выполните `pwsh -File .\build\Test-Packaging.ps1 -Package .\artifacts\TestPlugin.Native.hutao`. Валидный package должен пройти, а два negative case — отсутствующий PRI (с соответствующим изменением manifest) и standalone XBF — должны быть отвергнуты. Это проверяет только package rules; embedded data проверяется реальным WinUI запуском и makepri dump, см. XAML Guide.

### Проверка интеграции compiled production host (E22)

Log пользователя от 2026-11-27 (package SHA256 `585dd2390d3d29a887caf2ffffde072d620b0c9764f9e8c16b96fd9dfae030dc`): TestPlugin.Native, compiled, `[PluginPRI] Last embedded resource: Files/TestPlugin.Native/PluginPage.xbf`, `Generated InitializeComponent returned`, два `Compiled C++ XAML click`, worker callback, async round trip и Exercise ABI завершены. Это Pass для перечисленных PRI-only пунктов (режим publish host не указан); не доказывает Pass отображаемого x:Bind, JIT/AOT matrix или production app.

Commit production integration c95e27c: сначала пересоберите production app Debug|x64 без plugin и проверьте существующие SettingsCard, тему DevWinUI, window, navigation, resources/custom controls. Затем установите ранее прошедший TestPlugin.Native.hutao, enable, откройте navigation и проверьте page/events/commands, disable/re-enable, auto-load после restart. После этого проверьте обычный и Native AOT publish, а также staged update/rollback на более высокую версию. В VS Output ожидается `[PluginPRI] EmbeddedData: Files/TestPlugin.Native/PluginPage.xbf`. При проблеме с generated provider type, marshaling IXamlMetadataProvider или App init зафиксируйте первую compile error/exception; подключение source само по себе не Pass. Все новые проверки production host имеют статус NotRun.
