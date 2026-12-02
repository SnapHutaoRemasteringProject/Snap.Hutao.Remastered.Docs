---
title: "Hosting jendela dan siklus hidup"
description: "Aplikasi menggunakan Microsoft.UI.Xaml.Window dan XamlWindowController untuk identitas, title bar, backdrop, posisi, penutupan, serta scope layanan. Liquid glass disediakan kontrol."
order: 8
---

# Hosting jendela dan siklus hidup

Aplikasi menggunakan Microsoft.UI.Xaml.Window dan XamlWindowController untuk identitas, title bar, backdrop, posisi, penutupan, serta scope layanan. Liquid glass disediakan kontrol.

## Kontrak jendela

Gunakan Window sebagai akar XAML dan kelas dasar. IXamlWindowHasInitSize menentukan ukuran awal, OverlappedPresenter.PreferredMinimumWidth/Height ukuran minimum, ScaledSizeInt32 menangani scaling. IXamlWindowClosedHandler melepas langganan saat tutup. WinUI3Package.WindowEx adalah ContentControl yang memiliki Window; adopsinya memerlukan forwarding HWND, antarmuka host, identitas, serta kepemilikan scope layanan.


## Desain awal dan catatan validasi

- [`window-hosting.md`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/blob/62fd33d7128a591ffdc45f403b630a6badc4184d/docs/window-hosting.md)

## Lihat juga

- [Panduan pengelola](./index.md)
