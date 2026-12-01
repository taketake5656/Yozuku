# NightDog ウォッチドッグ

**日本語** | [English](nightdog.en.md)

NightDog は、Yozuku の 2 層からなる任意のウォッチドッグです。

1. **サーバー内のウォッチドッグ（`shizuku_server` の中の `NightDog`）**
   - **ハートビートの監視:** `ShizukuService` がメインの `Looper` で `5 秒` ごとに `NightDog.beat()` を呼びます。バックグラウンドの `HandlerThread` が、`60 秒` のしきい値で鮮度を確認します。止まっていれば、メインスレッドのスタックトレースをログに残して `shizuku_server` を終了させ、`rust/starter` が起動し直します。
   - **システムサービスの復旧:** `package`、`activity`、`user`、`appops` と、任意の `permissionmgr` を、`IBinder.linkToDeath` と定期的な `pingBinder()` で監視します。接続に失敗したら、指数バックオフ（`2 秒` → `60 秒`、最大 `10` 回）で再試行します。
   - **復旧時の処理（`onServiceRecovered`）:** `Android17Compat` のキャッシュを消去し、`BinderSender` のオブザーバーを登録し直し、許可の状態を整合させ、有効な `UserAccessPolicy` に従って Binder を配り直します。致命的な障害はデバッグログに記録します。
2. **マネージャー側の監視（`:manager` の `NightDogClient`）**
   - Binder が接続したときにスイッチの状態を `shizuku_server` と同期し、**設定 → 試験運用機能** に動作中の統計（`boundServicesCount`、`totalRebinds`、`beatCount`、`uptimeMs`）を表示します。
   - **回数を制限した外部からの自動復帰:** NightDog が有効で、サーバーの Binder が予期せず終了した場合（たとえば OOM キラーや `adbd` のリセット。UI や `stop` のインテントによる意図的な停止は**含みません**）、`NightDogClient` は設定した起動方法（root または `DirectBootStartService`）で、回数を制限して起動し直します（間隔 `15 秒`、連続 `3` 回まで）。
   - [自動化とインテント](automation-and-intents.md)（`nightdog_enable` / `nightdog_disable`）からも切り替えられます。`pause_nightdog=true` の `stop` では自動で一時停止します。

> **注:** マネージャー側の自動復帰は、Yozuku のマネージャーのプロセスが生きているか、Binder の終了の通知を受け取れる間だけ働きます。Android が `shizuku_server` とマネージャーのアプリの両方を強制的に終了させる場合は、**起動時に開始** か [自動化とインテント](automation-and-intents.md) を使ってください。

## 既定値

| 項目 | 値 |
| :--- | :--- |
| ハートビートの間隔 | `5 秒` |
| 停止と判断するまでの時間 | `60 秒` |
| 予備の `pingBinder()` の確認の間隔 | `60 秒` |
| 再接続のバックオフ | `2 秒`〜`60 秒`（指数） |
| 再接続の最大回数 | `10` 回 |
| スターターのクラッシュの回数のリセット | `60 秒` 安定して動いたとき |
| マネージャーの自動復帰の間隔 / 上限 | `15 秒` / 連続 `3` 回 |

> 注（コードとの対応）: 再接続のバックオフは、コード（`NightDog.kt`）では最初の再試行が `2 秒` 後、その後は `5 秒` を基準に倍々で増え、`60 秒` で頭打ちになります。

## ソースファイル

- `nightdog/src/main/java/rikka/shizuku/nightdog/NightDog.kt`
- `server/src/main/java/rikka/shizuku/server/ShizukuService.kt`
- `rust/starter/src/main.rs`
- `manager/src/main/java/moe/shizuku/manager/nightdog/NightDogClient.kt`
