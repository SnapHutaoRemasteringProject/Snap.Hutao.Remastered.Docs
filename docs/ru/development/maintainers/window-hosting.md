---
title: "Хостинг окон и жизненный цикл"
description: "Приложение использует Microsoft.UI.Xaml.Window и XamlWindowController для идентичности окна, заголовка, фона, позиции, закрытия и областей служб. Жидкое стекло предоставляют элементы управления."
order: 8
---

# Хостинг окон и жизненный цикл

Приложение использует Microsoft.UI.Xaml.Window и XamlWindowController для идентичности окна, заголовка, фона, позиции, закрытия и областей служб. Жидкое стекло предоставляют элементы управления.

## Контракты окна

Используйте Window как корень XAML и базовый класс. IXamlWindowHasInitSize задаёт начальный размер, OverlappedPresenter.PreferredMinimumWidth/Height — минимальный, ScaledSizeInt32 масштабирует. IXamlWindowClosedHandler освобождает подписки при закрытии. WinUI3Package.WindowEx — ContentControl, владеющий Window; его внедрение требует явной передачи HWND, интерфейсов, идентичности и владения областями служб.


## Исходный проект и записи проверки

- [`window-hosting.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/window-hosting.md)

## См. также

- [Руководства сопровождающих](./index.md)
