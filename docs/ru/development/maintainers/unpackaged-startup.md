---
title: "Запуск приложения без пакета при входе"
description: "Приложение без пакета использует планировщик заданий Windows. UnpackagedStartupTask создаёт XML и регистрирует задачу через системный schtasks.exe; MSIX использует собственный интерфейс."
order: 7
---

# Запуск приложения без пакета при входе

Приложение без пакета использует планировщик заданий Windows. UnpackagedStartupTask создаёт XML и регистрирует задачу через системный schtasks.exe; MSIX использует собственный интерфейс.

## Определение задачи

Имя задачи `\Hutao\Autorun for <username>`. Триггер и субъект привязаны к SID пользователя с InteractiveToken. Выполняется текущий EXE с его рабочим каталогом. LeastPrivilege и HighestAvailable задают обычные и повышенные права. Регистрация требует администратора; при успехе сохраните настройки, при ошибке восстановите UI. UnpackagedStartupTaskTest проверяет XML, аргументы, пути и очистку.


## Исходный проект и записи проверки

- [`unpackaged-startup.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/unpackaged-startup.md)

## См. также

- [Руководства сопровождающих](./index.md)
