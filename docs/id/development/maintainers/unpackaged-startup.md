---
title: "Startup aplikasi unpackaged saat login"
description: "Startup unpackaged memakai Windows Task Scheduler. UnpackagedStartupTask menghasilkan XML dan membuat atau memperbarui tugas lewat schtasks.exe sistem; MSIX menggunakan antarmuka native."
order: 7
---

# Startup aplikasi unpackaged saat login

Startup unpackaged memakai Windows Task Scheduler. UnpackagedStartupTask menghasilkan XML dan membuat atau memperbarui tugas lewat schtasks.exe sistem; MSIX menggunakan antarmuka native.

## Definisi tugas

Nama tugas `\Hutao\Autorun for <username>`. Trigger dan principal terikat SID pengguna dengan InteractiveToken. Jalankan EXE saat ini dan direktori kerjanya. LeastPrivilege serta HighestAvailable menentukan hak reguler dan elevated. Registrasi perlu administrator; simpan pengaturan saat sukses, pulihkan UI saat gagal. UnpackagedStartupTaskTest mencakup XML, argumen, path, dan cleanup.


## Desain awal dan catatan validasi

- [`unpackaged-startup.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/unpackaged-startup.md)

## Lihat juga

- [Panduan pengelola](./index.md)
