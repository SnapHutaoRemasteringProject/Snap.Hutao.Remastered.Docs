---
title: "窗口宿主和生命周期"
description: "应用使用 `Microsoft.UI.Xaml.Window` 与 `XamlWindowController` 管理窗口身份、标题栏、背景、位置、关闭和服务作用域。液态玻璃材质由控件提供。"
order: 8
---

# 窗口宿主和生命周期

应用使用 `Microsoft.UI.Xaml.Window` 与 `XamlWindowController` 管理窗口身份、标题栏、背景、位置、关闭和服务作用域。液态玻璃材质由控件提供。

## 窗口契约

XAML 根类型与代码基类统一为 Window。`IXamlWindowHasInitSize` 提供初始尺寸，`OverlappedPresenter.PreferredMinimumWidth/Height` 提供最小尺寸，`ScaledSizeInt32` 完成缩放。`IXamlWindowClosedHandler` 在实际关闭时释放订阅。`WinUI3Package.WindowEx` 基于 ContentControl 并持有 Window；如采用该宿主，需要明确转发 HWND、宿主接口、窗口标识及服务作用域的所有权。


## 原始设计及验证记录

- [`window-hosting.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/window-hosting.md)

## 另请参阅

- [维护者指南](./index.md)
