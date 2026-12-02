---
title: "Mendefinisikan layanan host"
description: "Host mengekspos layanan melalui antarmuka publik WinRT. Pengelola mendefinisikan antarmuka di proyek C# Authoring terpisah, mengimplementasikan dan menyelesaikannya berdasarkan IID."
dir:
  order: 17
---

# Mendefinisikan layanan host

Host mengekspos layanan melalui antarmuka publik WinRT. Pengelola mendefinisikan antarmuka di proyek C# Authoring terpisah, mengimplementasikan dan menyelesaikannya berdasarkan IID.

## Langkah

Deklarasikan signature yang kompatibel dengan WinRT dan GUID stabil di `contracts/Services`. CsWinRT Authoring menghasilkan Services.winmd; Projection menggunakannya bersama Contracts.winmd. Host menyelesaikan implementasi menurut IID di PluginHostContext.GetService(Guid), memeriksa kapabilitas, sesi, dan thread saat dipanggil, serta mengadaptasi hasil layanan ke tipe publik. Gunakan antarmuka dan IID baru saat memperluas layout.


```powershell
dotnet build .\contracts\Services\Snap.Hutao.Plugin.Services.Authoring.csproj -c Release -p:Platform=x64
dotnet build .\libraries\Snap.Hutao.Plugin.Projection\Snap.Hutao.Plugin.Projection.csproj -c Release -p:Platform=x64
```

## IHutaoGamePathService

IHutaoGamePathService.LocateAsync memerlukan game-path dan sesi UI aktif. Mengembalikan path yang ditemukan; string kosong berarti belum ditemukan. Panggilan dapat memperbarui konfigurasi path host. C# memakai Context.GamePath, C++ mencari berdasarkan IID dan melakukan cast. Layanan yang tidak tersedia mengembalikan null. PrototypeHost memberi path fixture; aplikasi memakai layanan nyata.
```csharp
using System.Runtime.InteropServices;
using Windows.Foundation;

namespace Snap.Hutao.Plugin.Services
{
    // Public ABI. The host supplies a service instance; this is not an activatable class.
    [Guid("7BB6A48C-5F18-49EA-BF34-0AE91C2DF587")]
    public interface IHutaoGamePathService
    {
        // Empty string means the host service cannot locate the game.
        // The operation may synchronize the host's detected game path.
        IAsyncOperation<string> LocateAsync();
    }
}
```

```csharp
Context.RegisterCommand("locate", "Locate game", async () =>
{
    var service = Context.GamePath;
    if (service is null) return;
    string path = await service.LocateAsync();
    Context.Log(NotificationKind.Information, path);
});
```

```cpp
using namespace winrt::Snap::Hutao::Plugin::Services;
auto service = context.GetService(winrt::guid_of<IHutaoGamePathService>()).try_as<IHutaoGamePathService>();
if (service)
{
    auto path = co_await service.LocateAsync();
}
```


## Keterangan

Ambil `CaptureDispatcher()` (C++: `context.Dispatcher()`) di thread UI sebelum memulai pekerjaan latar belakang. Proses data biasa di worker dan jalankan callback UI dengan `InvokeAsync`. Untuk event asinkron WinUI C#, panggil `RunOnUiAsync` dari thread UI guna memasang synchronization context plugin. Host dan plugin Native AOT memiliki runtime terkelola serta synchronization context terpisah.

## Kode sumber

- [`contracts/Services`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/contracts/Services)
- [`libraries/Snap.Hutao.Plugin.Projection`](https://github.com/SnapHutaoRemasteringProject/Snap.Hutao.Remastered/tree/dev/src/Snap.Hutao.Plugin.SDK/libraries/Snap.Hutao.Plugin.Projection)

## Lihat juga

- [Arsitektur plugin](./PluginSDK2-Architecture.md)
- [Referensi API](./PluginSDK2-API.md)
- [Membangun dan menguji plugin](./PluginSDK2-Testing.md)
