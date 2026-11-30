# SDK 2.0 套件格式與主機執行行為

## 1. Manifest schemaVersion 2

`.hutao` 是 ZIP 套件，不是 assembly。ZIP root 必須有 `manifest.json`，其他每個一般檔案都必須列在 `files`。請編輯來源專案的 `manifest.template.json`；`files` 由 packager 產生。以下是 programmatic UI 的最小範例：

```json
{
  "schemaVersion": 2,
  "id": "Example.MyPlugin",
  "name": "My Plugin",
  "version": { "major": 1, "minor": 0, "patch": 0 },
  "author": ["Example Author"],
  "description": "Example programmatic plugin",
  "api": { "major": 1, "minMinor": 0 },
  "minHostVersion": "1.0.0",
  "runtime": { "kind": "winrt-native", "architecture": "x64", "entry": "bin/x64/MyPlugin.dll" },
  "ui": { "mode": "programmatic" },
  "capabilities": ["navigation", "notifications"]
}
```

| 欄位 | 型別與限制 |
|---|---|
| schemaVersion | Integer 2，標記 package manifest 格式 |
| id | 1–128 個 ASCII 字元；以英文字母/數字開頭，其餘可用英數字 ._-；禁止 `..`、結尾句點與裝置名稱；不分大小寫且唯一 |
| name | 1–128 個字元；可讀名稱，不是 ID |
| version | major/minor/patch，各為非負 Int32 |
| author | 1–16 個非空作者字串，每個最多 128 字元 |
| description | 最多 4096 字元的字串；可為空 |
| iconPath | 選用的相對路徑，必須列入 files |
| minHostVersion | 三段 Version；主機比較產品版本前三段。1.0.0 是測試範例 placeholder，不表示支援舊主機 |
| api | major=1、minMinor=0；目前拒絕其他值 |
| runtime | kind=winrt-native、architecture=x64、entry=bin/x64/xxx.dll |
| ui.mode | none / programmatic / loose / compiled |
| ui.metadataProvider | 只有 compiled 必須設定；完整的元件 WinRT runtimeclass 名稱，例如 TestPlugin.Native.XamlMetaDataProvider |
| capabilities | 不重複的 capability 字串陣列，見下表 |
| gameLibraries | 選用，最多 16 個不重複的 top-level `inject/*.dll` 路徑；須同時宣告 game-libraries capability、列入 files 並通過 native x64 PE 驗證 |
| files | packager 產生 `[{path,sha256}]`；小寫 64 位 hex；不可包含 manifest.json 本身 |

`schemaVersion` 標示 manifest 格式；`api.major/minMinor` 標示主機與外掛的二進位介面（ABI）版本；`version` 由外掛作者逐次發行遞增。舊版 SDK 1.x manifest 沒有 `schemaVersion`，或沒有 v2 的 `runtime`、`api`、`ui`、`files` 欄位。主機會將這類套件標示為 SDK 1.x，並要求作者使用 v2 SDK 重建。缺少 `schemaVersion` 但包含 v2 欄位則屬 manifest error。

Compiled package 的同名 PRI 放在 entry DLL 旁並列於 `files`。元件 DLL 去掉副檔名後的檔名應與 XAML URI 的 component prefix 相同。XBF 以 EmbeddedData 存在 PRI 中，供主機 MRT（Modern Resource Technology）讀取。

Capability 對應：

| capability | 對應 service |
|---|---|
| settings | IPluginSettings |
| notifications | IPluginNotifications |
| navigation | IPluginContributions.RegisterView / RegisterNavigationItem |
| commands | IPluginContributions.RegisterCommand |
| dialogs | IPluginDialogs |
| xaml | IPluginUi；僅適用 loose |
| game-path | C# First 遊戲路徑搜尋 service；可能同步應用程式已找到的路徑，且要求 active UI STA |
| game-libraries | 為既有 Island 遊戲啟動流程宣告第三方程式庫；不是任意 WinRT process-control service |

`none` 不允許 navigation；`compiled` 不允許 xaml。Dispatcher、Log、lifecycle metadata 不需要獨立 capability。Capability 限制 SDK API，**不能阻止同一 process 內的原生程式碼存取檔案、網路與記憶體**，因此不是 sandbox。

## 2. Staging 與驗證

```text
stage/
  bin/x64/MyPlugin.dll
  bin/x64/OptionalNativeDependency.dll
  views/Main.xaml
  assets/icon.png
```

將 `manifest.template.json` 放在 staging 外。Entry 必須存在，且為沒有 CLR CorHeader 的 native x64 PE DLL。Packager 列舉 staging 的一般檔案、按 ordinal 排序路徑，並使用固定 ZIP entry timestamp。要得到可重現 hash，必須使用完全相同的輸入位元組與 toolchain。路徑使用 `/`、必須相對，長度最多 1024（每段最多 255）。禁止項目：`..`、反斜線、冒號、結尾空白/句點、裝置名稱、控制字元、reparse point、不分大小寫的重複項目，以及檔案/目錄衝突。驗證上限：package 256 MiB、單一 entry 256 MiB、解壓總量 512 MiB、ZIP entry 最多 4096、manifest 256 KiB、`.xaml` 1 MiB、icon 4 MiB。重複 JSON property 會被拒絕。驗證不會執行第三方 DLL。PE 驗證不保證 export、相依性或 ABI 相容；activation 時仍須檢查 HutaoPluginCreate 與 IHutaoPlugin IID。

`PluginPack.exe pack <manifest-template> <staging-dir> <output.hutao>` 會建立並驗證套件，輸出 SHA256。`verify <package>` 顯示 ID、版本與 SHA256。Exit code 0 表示成功、1 表示操作失敗、2 表示指令用法錯誤。ZIP SHA256 不是簽章或發行者身分驗證，使用者仍須確認來源。

## 2.1 宣告遊戲擴充程式庫（從 v1 inject/ 遷移）

新版主機不會只因目錄裡有 DLL 就處理它。Package 作者必須宣告 game-libraries capability，並在 `gameLibraries` 列出檔案。這和 `runtime.entry` 不同：前者是執行於主機內的 SDK 外掛 entry；gameLibraries 是既有遊戲啟動 service 使用的擴充程式庫。後者不需要 HutaoPluginCreate export，但必須是 native x64 DLL。未宣告的 `inject/` 檔案不會自動載入。有效的 v2 plugin `runtime.entry` 仍然必要。

經授權的遊戲擴充套件範例：

```json
"capabilities": ["game-libraries"],
"gameLibraries": ["inject/ExampleGraphicsExtension.dll"]
```

此範例假設 `ui.mode=none` 且沒有其他主機 contribution。所有宣告檔案都必須存在於 staging，並由 PluginPack 寫入 files hash manifest。要求此 capability 的 package 會在 trust dialog 顯示要求及風險。只有 active 且核准的 plugin 會進入既有 Island game-launch flow 的 snapshot；啟動前會驗證，使用前會再次檢查 hash。停用影響下一次啟動，不會卸載已載入執行中遊戲的程式庫。建立 launch snapshot 後才停用，不會撤銷該 snapshot；啟動期間不要修改 package。Resume、一般非 Island 啟動、PrototypeHost 都不會執行 game extension library。這不是任意 PID/process-control API，也不保證相容第三方元件、anti-cheat 或遊戲版本。只能在遊戲允許的環境使用。

## 3. Production 安裝儲存與信任

以下路徑位於實際 HutaoRuntime.DataDirectory 下：

```text
Plugins/
  Example.MyPlugin.hutao                 # 持久 enabled 意圖
  OtherPlugin.hutaodisabled              # disabled 意圖
  Example.MyPlugin/
    Counter.json
    Message.json
    data/
  .sdk2-state/
    host.lock
    running
    Example.MyPlugin/
      state.json
      pending.hutao                     # update staging 期間
      backup.hutao                      # update 套用後至首次成功 enable 前
    workspaces/<process-generation>/<id>/...
```

Plugin management 會掃描並驗證 package，但不 map DLL。重複 ID、suffix 衝突、檔名與 manifest ID 不相符的 package 都不會執行。使用者確認後，必須手動移走其中一個衝突檔案再重新整理。安裝 `.hutaodisabled` 只會儲存已驗證的 package。安裝 `.hutao` 前先顯示實際 ID/版本/ZIP SHA256 和同一 process 權限警告；使用者信任後才安裝並啟用。Enable 時再次驗證精確 hash 與解壓檔案。舊 ZIP 和 managed DLL 不可執行。Production host 不載入開發用 bare DLL。

`state.json` 記錄核准 package SHA256、成功 install callback SHA256、待套用 update/backup hash、錯誤與 staging process generation。Package suffix 表示 enabled 意圖，不代表 active session 狀態。只有 OnLoad/OnInstall/OnEnable 成功後，主機才提交 enabled suffix 並公開 contribution。失敗時會清理 context、保留 disabled package 與錯誤紀錄，且不會在同一 process 重跑相同隔離模組。

正常啟動時，只有已核准、位元組未變、suffix 為 `.hutao`、相容且沒有 pending update 的 package 才 auto-enable。Elevated process 會略過 auto-enable；每次明確 enable 都須使用者確認。若異常結束後仍有 `running` marker，主機進入 recovery mode 並略過 auto-enable，但使用者仍可明確手動啟用。`host.lock` 避免多個 SDK2 host 管理同一 data directory；不同 profile 應使用不同資料目錄。正常結束會關閉 active instance 並保留啟用意圖；異常結束不保證執行 callback。

Workspace 是目前 process 已驗證並解壓的內容，不是使用者資料目錄。模組一旦 map 就會常駐到 process 結束；disable 不會覆寫或刪除已 map 的檔案。同 package 再次啟用時會驗證 workspace file set 與 hash。下次取得 exclusive lock 時清除舊 workspace；遇到 reparse point 或 I/O error 則記錄並略過。

## 4. Update、rollback、uninstall

要更新時，在 plugin manager 選擇 Update。Package 必須同 ID、三段版本更高、符合 host ABI/version，且使用者需確認 hash。目前 process 只會 stage update，不會 hot-replace；active plugin 可繼續執行。重新啟動後選 Apply staged update（目前需明確套用，不會靜默自動置換）。主機會把舊 ZIP 存為 backup，驗證 pending，並以 atomic 方式換成 disabled 新 package。使用者再啟用新版；成功後刪除 backup，失敗時保留供 rollback。

Rollback：套用前可取消 staging；套用後如果新版尚未成功 enable，則將已驗證舊 ZIP 還原成 disabled，並清除核准，使用者需重新確認 trust。如果目前 process 曾 map 新版，啟用還原版前必須再 restart。Update 中斷時檢查 `state.json` 和 pending/backup SHA256；file 與 marker 不一致時，不要自動信任其他檔案。此 recovery implementation 仍需 fault-injection tests，尚未證明是完整 transaction log。

Uninstall active instance 會先邏輯 disable、撤銷 UI，再呼叫 OnUninstall。若出錯，保留 disabled package 並顯示錯誤。Uninstall disabled/legacy package 不會為了執行 callback 而啟動 DLL。預設保留 `Plugins/<id>` 下的 settings/data；使用者明確確認後，可在應用程式結束時手動刪除。舊套件遷移目前是明確操作：uninstall 舊 ZIP（保留資料），再安裝同 ID 的 SDK2 重建版。不保證相容舊 AssemblyLoadContext 或 injection API。

## 5. 安全與發行

原生外掛與主機具有相同 OS process 權限。惡意或有缺陷的程式碼可能損壞主機、讀取資料或造成 crash。只發行可信程式碼，並說明 source、version、SHA256 和要求的 capabilities；權限宣告與 hash 不是隔離機制。外掛不得覆寫主機檔案、強制卸載 Native AOT 模組、參照內部 assembly、掛接全域資源 hook 或任意 reflection injection。既有 inject/ host extension 透過上述明確宣告恢復；未宣告檔案不會載入。SDK2 ABI 不公開任意 process-control service。其他業務擴充點請另行設計並審查新的 interface/IID。
