---
title: "ウィンドウ ホストとライフサイクル"
description: "アプリは Microsoft.UI.Xaml.Window と XamlWindowController でウィンドウ ID、タイトル バー、背景、配置、終了、サービス スコープを管理します。リキッド ガラスはコントロールが提供します。"
order: 8
---

# ウィンドウ ホストとライフサイクル

アプリは Microsoft.UI.Xaml.Window と XamlWindowController でウィンドウ ID、タイトル バー、背景、配置、終了、サービス スコープを管理します。リキッド ガラスはコントロールが提供します。

## ウィンドウ コントラクト

XAML ルートとコードの基底型を Window に統一します。IXamlWindowHasInitSize は初期サイズ、OverlappedPresenter.PreferredMinimumWidth/Height は最小サイズ、ScaledSizeInt32 はスケーリングを提供します。IXamlWindowClosedHandler は終了時に購読を解除します。WinUI3Package.WindowEx は Window を持つ ContentControl で、採用時は HWND、ホスト インターフェイス、ID、サービス スコープ所有権を明示的に転送します。


## 元の設計と検証記録

- [`window-hosting.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/window-hosting.md)

## 関連項目

- [メンテナー ガイド](./index.md)
