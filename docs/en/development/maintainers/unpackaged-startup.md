---
title: "Startup for unpackaged applications"
description: "Unpackaged startup uses Windows Task Scheduler. UnpackagedStartupTask generates XML and creates or updates the task using schtasks.exe from the system directory; MSIX uses the native interface."
order: 7
---

# Startup for unpackaged applications

Unpackaged startup uses Windows Task Scheduler. UnpackagedStartupTask generates XML and creates or updates the task using schtasks.exe from the system directory; MSIX uses the native interface.

## Task definition

The task name is `\Hutao\Autorun for <username>`. Bind trigger and principal to the current user SID with InteractiveToken logon. Execute the current EXE with its directory as working directory. LeastPrivilege and HighestAvailable select regular and elevated execution. Registration requires administrator privileges; persist settings on success and restore UI state on failure. UnpackagedStartupTaskTest covers XML, arguments, paths, and cleanup.


## Original design and validation records

- [`unpackaged-startup.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/unpackaged-startup.md)

## See also

- [Maintainer guides](./index.md)
