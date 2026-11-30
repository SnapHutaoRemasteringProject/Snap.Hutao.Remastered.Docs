# SDK 2.0 package format と host runtime の動作

## 1. Manifest schemaVersion 2

`.hutao` file は ZIP package であり assembly ではありません。ZIP root には `manifest.json` が必須です。manifest 以外のすべての通常 file は `files` に記載します。source project では `manifest.template.json` を編集し、packager が `files` を生成します。次は programmatic UI の最小例です。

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

| Field | 型と制約 |
|---|---|
| schemaVersion | integer 2。package manifest format を示す |
| id | ASCII 1–128文字。英字/数字で始まり、以降は英数字 ._- 可。`..`、末尾の点、device 名は禁止。case-insensitive で一意 |
| name | 1–128文字。人が読む名前で ID ではない |
| version | major/minor/patch。各値は非負 Int32 |
| author | 空でない author string 1–16件、各128文字以下 |
| description | 4096文字以下の string。空でもよい |
| iconPath | 任意。files に記載する相対 path |
| minHostVersion | 三要素 Version。host は product version の先頭三要素を比較。1.0.0 は test example placeholder で、旧 host のサポート宣言ではない |
| api | major=1、minMinor=0。他の値は現在拒否 |
| runtime | kind=winrt-native、architecture=x64、entry=bin/x64/xxx.dll |
| ui.mode | none / programmatic / loose / compiled |
| ui.metadataProvider | compiled のみ必須。component WinRT runtimeclass の完全修飾名。例: TestPlugin.Native.XamlMetaDataProvider |
| capabilities | 重複しない capability string の配列。下表参照 |
| gameLibraries | 任意。最大16個の重複しない top-level `inject/*.dll` path。game-libraries capability と同時に宣言し、files に含め、native x64 PE 検証に合格する必要がある |
| files | packager が `[{path,sha256}]` として生成。小文字64桁 hex。manifest.json 自体は含めない |

`schemaVersion` は manifest format、`api.major/minMinor` は host/plugin binary interface（ABI）version、`version` は plugin author がリリースごとに増やす version です。SDK 1.x の歴史的 manifest には `schemaVersion` または v2 の `runtime`、`api`、`ui`、`files` field がありません。host はその package を SDK 1.x と表示し、v2 SDK で再 build するよう author に促します。`schemaVersion` が欠けていても v2 field を含めば manifest error です。

compiled package では entry DLL の隣に同名 PRI を置き、`files` に記載します。component DLL の拡張子を除いた filename は XAML URI の component prefix と一致させます。XBF は PRI 内に EmbeddedData として保存され、host の MRT（Modern Resource Technology）が読み込みます。

Capability の対応:

| capability | service |
|---|---|
| settings | IPluginSettings |
| notifications | IPluginNotifications |
| navigation | IPluginContributions.RegisterView / RegisterNavigationItem |
| commands | IPluginContributions.RegisterCommand |
| dialogs | IPluginDialogs |
| xaml | IPluginUi。loose mode のみ |
| game-path | C# First game-path service。application が既に特定した path を同期する場合があり、active UI STA が必要 |
| game-libraries | 既存 Island game-launch flow 用の third-party library 宣言。任意 process-control WinRT service ではない |

`none` では navigation 不可、`compiled` では xaml 不可です。Dispatcher、Log、lifecycle metadata に独立 capability は不要です。Capability は SDK API を制約しますが、**process 内 native code の file/network/memory access を防げません**。sandbox ではありません。

## 2. Staging と検証

```text
stage/
  bin/x64/MyPlugin.dll
  bin/x64/OptionalNativeDependency.dll
  views/Main.xaml
  assets/icon.png
```

`manifest.template.json` は staging 外に置きます。entry は存在し、CLR CorHeader のない native x64 PE DLL でなければなりません。packager は staging の通常 file を列挙し、path を ordinal sort し、ZIP entry に固定 timestamp を使います。再現可能な hash には同一 input byte と同じ toolchain が必要です。path は `/` 区切りの相対 path で、最大1024文字（各 segment 最大255文字）です。禁止項目: `..`、backslash、colon、末尾の空白/点、device 名、制御文字、reparse point、case-insensitive 重複、file/directory conflict。検証上限: package 256 MiB、entry 256 MiB、展開合計512 MiB、ZIP entry 最大4096、manifest 256 KiB、`.xaml` 1 MiB、icon 4 MiB。重複 JSON property は拒否します。検証時に第三者 DLL は実行しません。PE 検証だけでは export、dependency、ABI compatibility は保証されないため、activation 時に HutaoPluginCreate と IHutaoPlugin IID を確認します。

`PluginPack.exe pack <manifest-template> <staging-dir> <output.hutao>` は package を生成・検証して SHA256 を表示します。`verify <package>` は ID、version、SHA256 を表示します。exit code 0 は成功、1 は操作失敗、2 は command usage error です。ZIP SHA256 は署名や発行者認証ではないため、source は利用者が確認してください。

## 2.1 game extension library の宣言（v1 inject/ の移行）

新 host は、directory に DLL があるだけでは処理しません。package author は game-libraries capability を宣言し、`gameLibraries` に file を列挙する必要があります。これは `runtime.entry` とは別です。前者は host 内で実行する SDK plugin entry、gameLibraries は既存 game-launch service が使う extension library です。gameLibraries は HutaoPluginCreate export 不要ですが native x64 DLL である必要があります。未宣言の `inject/` file は自動ロードされません。v2 plugin の有効な `runtime.entry` は引き続き必須です。

許可された game extension package の例:

```json
"capabilities": ["game-libraries"],
"gameLibraries": ["inject/ExampleGraphicsExtension.dll"]
```

この例では `ui.mode=none`、他の host contribution なしを想定します。宣言 file はすべて staging 内に存在し、PluginPack により files hash manifest に含まれる必要があります。この capability を要求する package は trust dialog に要求内容とリスクを表示します。active で承認済みの plugin のみが既存 Island game-launch flow の snapshot に入り、launch 前に検証、使用前に hash を再確認します。disable は次回 launch に影響しますが、起動中 game に既に読み込まれた library は unload しません。launch snapshot 作成後の disable ではその snapshot は取り消されません。startup 中に package を変更しないでください。Resume、通常の non-Island launch、PrototypeHost は game extension library を実行しません。任意 PID/process control API ではなく、third-party component、anti-cheat、game version との互換性も保証しません。game が許可する環境でのみ使用してください。

## 3. Production install storage と trust

以下の path は実際の HutaoRuntime.DataDirectory 以下です。

```text
Plugins/
  Example.MyPlugin.hutao                 # enabled intent の永続化
  OtherPlugin.hutaodisabled              # disabled intent
  Example.MyPlugin/
    Counter.json
    Message.json
    data/
  .sdk2-state/
    host.lock
    running
    Example.MyPlugin/
      state.json
      pending.hutao                     # update staging 中
      backup.hutao                      # update 適用後、初回 enable 成功まで
    workspaces/<process-generation>/<id>/...
```

Plugin management は DLL を map せず package を scan/検証します。ID 重複、suffix conflict、file 名と manifest ID の不一致がある package は実行されません。conflict file の一方は確認後に利用者が手動で移動し、refresh する必要があります。`.hutaodisabled` の install は検証済み package を保存するだけです。`.hutao` の install では実際の ID/version/ZIP SHA256 と同一 process 権限に関する警告を表示し、利用者が trust した後に install/enable します。Enable 時に exact hash と展開 file を再検証します。旧 ZIP と managed DLL は実行できません。production host は開発用 bare DLL を読み込みません。

`state.json` は承認済み package SHA256、成功した install callback SHA256、保留 update と backup hash、error、staging process generation を記録します。package suffix は enabled intent を表し、active session 状態ではありません。OnLoad/OnInstall/OnEnable が成功した後に限って host は enabled suffix を commit し contribution を公開します。失敗時は context を cleanup し、disabled package と error record を維持し、同じ隔離済み module を process 内で再実行しません。

通常 startup では、承認済みで byte が不変、`.hutao` suffix、互換性があり、update pending がない package のみ auto-enable します。elevated process では auto-enable を skip し、明示 enable のたびに利用者の確認が必要です。異常終了時の `running` marker が残る場合、host は recovery mode になり auto-enable を skip しますが、利用者が明示的に手動 enable できます。`host.lock` は同じ data directory を複数 SDK2 host が管理するのを防ぎます。profile ごとに別 data directory を使ってください。正常終了時は active instance を閉じ enabled intent を残します。異常終了では callback 実行を保証しません。

workspace は現 process 用に検証・展開した内容で、user data directory ではありません。一度 map された module は process 終了まで resident し、disable しても map 済み file を上書き/削除しません。同一 package を再 enable する際、workspace の file set と hash を検証します。次に exclusive lock を取得したとき旧 workspace を cleanup し、reparse point や I/O error がある場合は記録して skip します。

## 4. Update、rollback、uninstall

update するには plugin manager で Update を選びます。package は同じ ID、より大きい三要素 version、host ABI/version 互換である必要があり、利用者は hash を確認します。現在の process は update を stage するだけで hot-replace しません。active plugin は動作を継続できます。再起動後に Apply staged update を選びます（現在の実装は無通知の自動置換でなく明示適用）。host は旧 ZIP を backup 保存し、pending を検証し、disabled の新 package に atomically 置き換えます。利用者が新 package を enable し、成功すると backup を削除、失敗すると rollback 用に保持します。

Rollback: 適用前は staging を cancel。適用後でも新 version の enable 成功前なら、検証済み旧 ZIP を disabled として戻し approval を消去します。利用者は trust を再確認します。現 process が新 version を一度 map した場合、復元版の enable 前に再起動が必要です。update 中断時は `state.json` と pending/backup SHA256 を確認し、file と marker が一致しなければ別 file を自動 trust しないでください。復旧実装は fault-injection test がまだ必要で、完全な transaction log として実証されていません。

active instance の uninstall は論理 disable と UI revoke を先に行い、その後 OnUninstall を呼びます。error 時は disabled package を保持して error 表示します。disabled/legacy package の uninstall では callback 用に DLL を実行しません。default では `Plugins/<id>` 下の setting/data を保持します。利用者が明示確認すれば app 終了時に手動削除できます。現在の旧 package 移行は明示的で、旧 ZIP を uninstall（data 保持）し、同じ ID の SDK2 build 版を install します。旧 AssemblyLoadContext や injection API との互換性は保証しません。

## 5. Security と release

Native plugin は host と同じ OS process 権限を持ちます。悪意ある/不具合コードは host を壊したり、data を読んだり、crash を引き起こせます。信頼できる code のみ配布し、source、version、SHA256、要求 capability を明記してください。permission declaration や hash は isolation ではありません。plugin は host file を上書きしたり、Native AOT module を強制 unload したり、internal assembly/global resource hook を参照したり、任意の reflection injection を行ったりしてはいけません。既存 inject/ host extension は上記の明示宣言で復元され、未宣言 file はロードされません。SDK2 ABI は任意 process-control service を公開しません。他の business extension point が必要なら、新しい interface と IID を個別に設計・review します。
