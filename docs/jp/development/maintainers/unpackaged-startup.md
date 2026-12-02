---
title: "非パッケージ アプリのログオン起動"
description: "非パッケージ版はタスク スケジューラを使用します。UnpackagedStartupTask が XML を生成し、システム ディレクトリの schtasks.exe で登録・更新します。MSIX はネイティブ インターフェイスを使用します。"
order: 7
---

# 非パッケージ アプリのログオン起動

非パッケージ版はタスク スケジューラを使用します。UnpackagedStartupTask が XML を生成し、システム ディレクトリの schtasks.exe で登録・更新します。MSIX はネイティブ インターフェイスを使用します。

## タスク定義

タスク名は `\Hutao\Autorun for <username>` です。トリガーとプリンシパルをユーザー SID、InteractiveToken に設定します。現在の EXE とその作業ディレクトリを使用します。LeastPrivilege と HighestAvailable で権限を選択します。登録には管理者権限が必要です。成功時に設定保存、失敗時に UI 復元。UnpackagedStartupTaskTest で XML、引数、パス、クリーンアップを検証します。


## 元の設計と検証記録

- [`unpackaged-startup.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/unpackaged-startup.md)

## 関連項目

- [メンテナー ガイド](./index.md)
