---
title: "Migrasi dari SDK 1.x"
description: "SDK 2.0 mengalihkan model pemuatan assembly terkelola SDK 1.x ke DLL native dan kontrak WinRT. Migrasikan logika, sumber daya, dan data menggunakan templat baru."
dir:
  order: 16
---

# Migrasi dari SDK 1.x

SDK 2.0 mengalihkan model pemuatan assembly terkelola SDK 1.x ke DLL native dan kontrak WinRT. Migrasikan logika, sumber daya, dan data menggunakan templat baru.

## Langkah

Buat proyek templat SDK 2.0, pertahankan ID, nama dan tipe pengaturan. Salin logika dan sumber daya, lalu ganti panggilan host sesuai tabel. Terbitkan C# sebagai DLL Native AOT (`NativeLib=Shared`); C++ menghasilkan DLL melalui linker.

| SDK 1.x | SDK 2.0 |
| --- | --- |
| `PluginMain / AssemblyLoadContext` | `HutaoPluginCreate + IHutaoPlugin` |
| `ProjectReference / IServiceProvider` | `SDK projection / IPluginContext.GetService` |
| `GenerateHutaoPlugin` | `Build / NativeAot Publish + Pack-Plugin.ps1` |
| `PluginSetting<T> / IPluginService` | `Context.Settings.Register + PluginSetting<T>` |
| `MainView / NavigationViewItem / Harmony` | `RegisterView + RegisterNavigationItem` |
| `PluginScopedPage / .hxaml` | `PluginView / .xaml / LoadXaml` |
| `IMessenger / InfoBarMessage` | `Context.Notify` |
| `ITaskContext` | `CaptureDispatcher / InvokeAsync / RunOnUiAsync` |
| `inject/` | `manifest.gameLibraries + game-libraries` |
| `C# dynamic scripts` | `Native AOT / C++ plugin` |
| `ALC unload` | `Disable + restart` |


## Contoh


```csharp
private PluginSetting<int> counter = null!;

public override void OnLoad(PluginContext context)
{
    counter = context.Settings.Register("Counter", 0, "Counter setting");
}

public override void OnEnable()
{
    Context.RegisterCommand("increment", "Increment", async () =>
    {
        await counter.SetValueAsync(counter.Value + 1);
        Context.Notify(NotificationKind.Success, "Counter updated");
    });
}
```

Sebelum mengganti paket, hapus plugin lama sambil mempertahankan `Plugins/<id>`. Instal paket baru dengan ID sama, cek pengaturan, halaman, perintah, notifikasi, lalu uji nonaktif, aktif ulang, dan restart. Rancang ulang fitur yang bergantung pada internal host menggunakan kontrak publik; lihat panduan layanan host.

## Kode sumber

- [`templates/CSharpPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CSharpPlugin)
- [`templates/CppPlugin`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/templates/CppPlugin)

## Lihat juga

- [Membuat plugin pertama](./PluginSDK2-GettingStarted.md)
- [Menambahkan fitur plugin](./PluginSDK2-Cookbook.md)
- [Format paket plugin](./PluginSDK2-Packages.md)
