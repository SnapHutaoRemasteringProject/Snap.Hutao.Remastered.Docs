---
title: "非封裝應用程式的登入啟動"
description: "非封裝版以 Windows 排程工作實作登入啟動。`UnpackagedStartupTask` 產生 XML，以系統目錄 schtasks.exe 建立或更新工作；MSIX 版沿用原生介面。"
order: 7
---

# 非封裝應用程式的登入啟動

非封裝版以 Windows 排程工作實作登入啟動。`UnpackagedStartupTask` 產生 XML，以系統目錄 schtasks.exe 建立或更新工作；MSIX 版沿用原生介面。

## 工作定義

工作名稱為 `\Hutao\Autorun for <username>`。觸發程序及主體綁定目前使用者 SID，登入類型 InteractiveToken。執行目前 EXE，工作目錄為其所在目錄。LeastPrivilege 與 HighestAvailable 對應一般與提升權限。註冊或更新需系統管理員權限，成功後儲存設定；失敗還原介面。以 `UnpackagedStartupTaskTest` 驗證 XML、參數、路徑及清理。


## 原始設計及驗證記錄

- [`unpackaged-startup.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/unpackaged-startup.md)

## 另請參閱

- [維護者指南](./index.md)
