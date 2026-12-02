---
title: "視窗主機和生命週期"
description: "應用程式使用 `Microsoft.UI.Xaml.Window` 與 `XamlWindowController` 管理視窗識別、標題列、背景、位置、關閉和服務範圍。液態玻璃材質由控制項提供。"
order: 8
---

# 視窗主機和生命週期

應用程式使用 `Microsoft.UI.Xaml.Window` 與 `XamlWindowController` 管理視窗識別、標題列、背景、位置、關閉和服務範圍。液態玻璃材質由控制項提供。

## 視窗合約

XAML 根型別與程式碼基底皆為 Window。`IXamlWindowHasInitSize` 提供初始尺寸，`OverlappedPresenter.PreferredMinimumWidth/Height` 提供最小尺寸，`ScaledSizeInt32` 縮放。`IXamlWindowClosedHandler` 於實際關閉時釋放訂閱。`WinUI3Package.WindowEx` 基於 ContentControl 並持有 Window；採用此主機時需明確轉送 HWND、主機介面、視窗識別及服務範圍所有權。


## 原始設計及驗證記錄

- [`window-hosting.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/window-hosting.md)

## 另請參閱

- [維護者指南](./index.md)
