---
title: "Сборка и тестирование плагинов"
description: "Проверьте ABI, страницы и жизненный цикл в PrototypeHost, затем проверьте реальные службы и интеграцию интерфейса в Snap Hutao Remastered."
dir:
  order: 18
---

# Сборка и тестирование плагинов

Проверьте ABI, страницы и жизненный цикл в PrototypeHost, затем проверьте реальные службы и интеграцию интерфейса в Snap Hutao Remastered.

## Действия

Откройте `Snap.Hutao.Plugin.SDK.slnx` в корне SDK, выберите Debug | x64 и соберите решение. Опубликуйте Samples/TestPlugin.Aot с профилем NativeAot и выполните упаковку. Запустите PrototypeHost через F5, выберите пакет и Inspect and load.
```powershell
pwsh -File .\build\Pack-Samples.ps1 -Configuration Debug
```

Выполните следующие сценарии для CSharpAot, CppCore и CppCompiled. Опубликуйте PrototypeHost с JitRelease и NativeAot, проверьте обычную .NET и Native AOT сборки приложения.

| Член | Описание |
| --- | --- |
| Load / enable | После подтверждения доверия появляются навигация и команды, записывается успех. |
| Views | Откройте, закройте, снова откройте; подписки освобождаются с представлением. |
| Settings | Чтение, запись, сброс, наблюдение изменений и чтение после перезапуска. |
| Commands / ABI | Выполните команды, подтвердите или отмените диалог, проверьте уведомления и диспетчеризацию. |
| Disable / uninstall | Расширения исчезают, возвращаются при включении; удаление сохраняет данные. |
| Update / rollback | Подготовьте большую версию того же ID, перезапустите, примените, включите; проверьте откат и хеши. |
| Game path | PrototypeHost возвращает тестовый путь; приложение — реальный путь или пустую строку. |


## Примеры


```powershell
dotnet build .\samples\CSharpAot\TestPlugin.Aot.csproj -c Release -p:Platform=x64 -p:PublishAot=false -p:SelfContained=false -o .\artifacts\managed-fixture
pwsh -File .\build\Test-Packaging.ps1 -ManagedDll .\artifacts\managed-fixture\TestPlugin.Aot.dll
```


## Исходный код

- [`tests/PrototypeHost`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/tests/PrototypeHost)
- [`build`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/build)

## См. также

- [Создание первого плагина](./PluginSDK2-GettingStarted.md)
- [Формат пакета плагина](./PluginSDK2-Packages.md)
- [Устранение неполадок](./PluginSDK2-EngineeringNotes.md)
