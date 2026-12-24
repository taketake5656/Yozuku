# 自動化とインテント

**日本語** | [English](automation-and-intents.en.md)

Yozuku には、自動化ツールやサードパーティのアプリから、サービスの起動・停止・再起動・状態の確認・設定を行うための、認証付きの制御のしくみがあります。既定では無効で、**設定 → 自動化とインテント** で設定します。

## 通信の方法

Yozuku には、制御のための通信の方法が 2 つあります。

1. **制御用の ContentProvider（アプリにはこちらを推奨）** — `content://kerneldroid.nightzuku.control`
   - 呼び出し元の UID とパッケージは、Android のカーネルによって確かめられます（`Binder.getCallingUid()` を `PackageManager.getPackagesForUid()` と照合します）。
   - アプリへの許可は、APK の署名証明書の SHA-256 ダイジェストに固定されます。
   - 結果を、構造化された `Bundle` で同期的に返します。
   - 任意で、1 回限りのチャレンジ・レスポンスによる HMAC-SHA256 の検証を使えます。
2. **制御用の BroadcastReceiver（Tasker、MacroDroid、Automate、ADB 向け）** — `kerneldroid.nightzuku.action.CONTROL`
   - コンポーネント `moe.shizuku.manager.control.NightControlReceiver` は、マニフェストでは既定で無効になっていて、設定から動的に有効・無効を切り替えます。
   - 既定では、リプレイ攻撃を防ぐ HMAC-SHA256 の署名を必須にします（タイムスタンプの許容範囲 `±60 秒`、上限のある nonce のキャッシュ、一定時間での比較）。
   - **HMAC-SHA256 を必須にする** を全体と個々の鍵の両方でオフにすると、プロファイルごとのスコープ付きの鍵も使えます。
   - Android 14 以降で **送信元の厳密な確認** がオンのとき、パッケージに結び付けた鍵では送信元の身元（`sentFromPackage` と署名証明書の一致）を確かめます。
   - 順序付きブロードキャスト（`sendOrderedBroadcast`）に対応し、`resultCode` と構造化された `resultExtras` を返します。

## セキュリティのモデル

パッケージに結び付けた許可には、インストールされているアプリの署名証明書が必要です。証明書が固定されていない既存の許可は、アプリをインストールした状態で作り直してください。

| 制御 | 動作 |
| :--- | :--- |
| 鍵の保存 | クライアントごとの 256 ビットのシークレットは、Android Keystore の AES-256-GCM で暗号化して保存し、SHA-256 の検証用の値と組にします。シークレットそのものは、作成時と更新時に 1 回だけ表示します。 |
| スコープ | 許可や鍵は、それぞれ明示したスコープ（`start`、`stop`、`restart`、`status`、`nightdog`）に限られます。 |
| 一定時間での比較 | HMAC のダイジェスト、鍵の検証用の値、署名証明書のダイジェストは、すべて `MessageDigest.isEqual` で比べます。 |
| リプレイの防止 | プロバイダのチャレンジは `30 秒` で期限が切れ、1 回しか使えません。インテントの nonce（8〜128 文字。`|` と制御文字は使えません）は、署名付きの要求が有効な間ずっと追跡します。リプレイ用のキャッシュがいっぱいになると、新しい署名付きの要求を一時的に制限します。 |
| 総当たりへのロック | `5 分` 以内に `5` 回続けて認証に失敗すると、呼び出し元や鍵ごとにロックし、指数的に時間を延ばします（`60 秒`〜最大 `15 分`）。 |
| 再読み込み | 設定で **再読み込み** をタップすると、ポリシーと鍵を読み直し、レシーバーを同期し直して、未使用のプロバイダのチャレンジとロックを消去します。使用済みのインテントの nonce は、期限が来るまで残ります。 |

## コマンドとスコープ

| コマンド（`command`） | 必要なスコープ | 任意のエクストラ | 説明 |
| :--- | :--- | :--- | :--- |
| `start` | `start` | `mode`（`auto` \| `root` \| `adb`） | 停止していればサーバーを起動します。 |
| `stop` | `stop` | `pause_nightdog`（`Boolean`、既定は `true`） | サーバーを停止し、待っている自動復帰を取り消します。NightDog の設定も変えるには、`nightdog` スコープも必要です。 |
| `restart` | `restart` | `mode`、`pause_nightdog` | （動いていれば）停止してから、サーバーを起動します。 |
| `toggle` | `start`、`stop` | `mode`、`pause_nightdog` | 動いていれば停止し、止まっていれば起動します。 |
| `status` | `status` | — | 動作状態、UID、バージョン、NightDog の状態を返します。 |
| `nightdog_enable` | `nightdog` | — | NightDog のウォッチドッグを有効にします。 |
| `nightdog_disable` | `nightdog` | — | NightDog のウォッチドッグを無効にします。 |

> 注（コードとの対応）: `mode=root` は、ポリシーの `allow_root_mode_override`（既定は有効。設定画面には項目がありません）が無効だと `ROOT_UNAVAILABLE` で拒否されます。`mode=auto` は、設定の起動方法（root が使えれば root、そうでなければワイヤレス ADB）に従います（`ControlCommandExecutor.kt`）。

### NightDog と署名付きのコマンド

意図した停止は、サーバーがすでに止まっていても、待っている自動復帰を取り消します。`stop`、`restart`、`toggle` で、保存されている NightDog の設定まで無効にできるのは、特権のあるプロバイダの呼び出し元と、`nightdog` スコープを持つクライアントだけです。ほかの呼び出し元の起動と停止の権限は、これまでと変わりません。

`pause_nightdog` を省略するか true にしたときは、どちらの通信の方法でも、もとの 4 項目の HMAC の文字列を使います。署名付きの `stop`、`restart`、`toggle` で `pause_nightdog=false` を送るときは、HMAC を計算する前に、文字列 `|pause_nightdog=false` をそのまま末尾に加えます。たとえば `stop|<timestamp>|<nonce>|auto|pause_nightdog=false` に署名します。false を明示して送っている既存の署名付きの自動化は、署名の作り方を変える必要があります。既定のモードは `auto` です。

> 注（コードとの対応）: `mode` は署名を確かめる前に正規化されます。省略したときや、`root`・`adb` 以外の値のときは `auto` になるので、署名する文字列の `<mode>` にも空文字列ではなく `auto` を入れてください（`NightControlReceiver.kt`、`NightControlProvider.kt`）。

## アプリへの組み込み

### 1. 許可を求める

`kerneldroid.nightzuku.intent.action.REQUEST_CONTROL_ACCESS` を `startActivityForResult` / Activity Result API で起動します。Yozuku は、呼び出し元を（エクストラではなく）`callingActivity` / `launchedFromPackage` から判断し、パッケージ名、署名証明書のフィンガープリント、スコープを示した承認のダイアログを表示します。

リクエストのエクストラ:
- `scopes`（`ArrayList<String>`）: 求めるスコープ（既定は `start`、`stop`、`status`）。
- `request_key`（`Boolean`、既定は `false`）: アプリごとの 256 ビットの HMAC 鍵も 1 回限り発行します。
- `reason`（`String`、任意）: 承認のダイアログに表示する短い説明。

結果のエクストラ（`RESULT_OK`）:
- `granted`（`Boolean`）
- `key_id`（`String`）
- `scopes`（`ArrayList<String>`）
- `provider_authority`（`String`: `kerneldroid.nightzuku.control`）
- `action_control`（`String`: `kerneldroid.nightzuku.action.CONTROL`）
- `client_key`（`String`。`request_key` が承認されたときだけ含まれます）

### 2. ContentProvider を呼び出す

```kotlin
val uri = Uri.parse("content://kerneldroid.nightzuku.control")

// 許可の状態を確認する
val desc = contentResolver.call(uri, "describe", null, null)

// コマンドを実行する（UID と署名証明書はカーネルによって確かめられる）
val args = Bundle().apply {
    putString("command", "start")
    putString("mode", "auto")
}
val reply = contentResolver.call(uri, "execute", null, args)
val ok = reply?.getBoolean("ok") == true
val code = reply?.getString("code")
```

プロバイダでチャレンジ・レスポンスの HMAC を使う場合:
1. メソッド `"challenge"` を呼ぶと、`nonce` と `expires_at` が返ります。
2. `signature = hex(HMAC-SHA256(client_key, "<command>|<timestamp>|<nonce>|<mode>"))` を計算します。
3. メソッド `"execute"` を、`command`、`mode`、`key_id`、`timestamp`、`nonce`、`signature` を付けて呼びます。

> 注（コードとの対応）: プロバイダには、文書にない `"status"` メソッドもあります（`ControlProtocol.METHOD_STATUS`）。

### 3. ブロードキャスト インテントを送る

アクション: `kerneldroid.nightzuku.action.CONTROL`  
コンポーネント: `kerneldroid.nightzuku/moe.shizuku.manager.control.NightControlReceiver`

**HMAC-SHA256 モード（既定）:**
- エクストラ: `command`、`mode`（任意、既定は `auto`）、`key_id`、`timestamp`（エポック秒）、`nonce`（一意の値、8〜128 文字）、`signature`。
- 署名する文字列: `"${command.lowercase()}|$timestamp|$nonce|${mode.lowercase()}"`。

**スコープ付きの鍵のモード（簡単な自動化ツール向け）:**
- 設定で **HMAC-SHA256 を必須にする** をオフにし、**HMAC-SHA256 のみ** のチェックを外して鍵を作ります。
- エクストラ: `command`、`key_id`、`key`（と、任意の `mode`、`pause_nightdog`）。

## 応答の項目とコード

プロバイダの応答と、順序付きブロードキャストの `resultExtras` は、どちらも次の項目を返します。
- `ok`（`Boolean`）、`code`（`String`）、`message`（`String`）、`command`（`String`）
- `running`（`Boolean`）、`uid`（`Int`）、`version`（`Int`）、`nightdog_enabled`（`Boolean`）、`timestamp`（`Long`）

主な `code` の値: `OK`、`STARTING`、`ALREADY_RUNNING`、`ALREADY_STOPPED`、`DISABLED`、`INTENTS_DISABLED`、`UNAUTHORIZED`、`KEY_NOT_FOUND`、`KEY_DISABLED`、`SIGNATURE_MISMATCH`、`PACKAGE_MISMATCH`、`INVALID_SIGNATURE`、`INVALID_CHALLENGE`、`REPLAY_DETECTED`、`TIMESTAMP_SKEW`、`HMAC_REQUIRED`、`SCOPE_DENIED`、`RATE_LIMITED`、`INVALID_COMMAND`、`ROOT_UNAVAILABLE`。

## ソースファイル

- `manager/src/main/java/moe/shizuku/manager/control/ControlProtocol.kt`
- `manager/src/main/java/moe/shizuku/manager/control/ControlCrypto.kt`
- `manager/src/main/java/moe/shizuku/manager/control/ControlPolicyStore.kt`
- `manager/src/main/java/moe/shizuku/manager/control/ControlSecurityEngine.kt`
- `manager/src/main/java/moe/shizuku/manager/control/ControlCommandExecutor.kt`
- `manager/src/main/java/moe/shizuku/manager/control/NightControlProvider.kt`
- `manager/src/main/java/moe/shizuku/manager/control/NightControlReceiver.kt`
- `manager/src/main/java/moe/shizuku/manager/control/ControlAccessRequestActivity.kt`
- `manager/src/main/java/moe/shizuku/manager/control/ControlSettingsContent.kt`

## オフライン再起動

[オフライン再起動](offline-restart.md) を有効にすると、ADB で行われる再起動では、可能なら生きているシェルのセッションを使います。待機中は、ADB での起動や再起動でセッションを再開し、停止でセッションを手放します。既存の認可のスコープはそのまま適用されます。待機に入るには、マネージャーの画面での操作が必要です。

応答の項目 `offline_phase` は、`idle`、`stopping`、`standby`、`starting`、`expired`、`failed` のいずれかです。`running` は、これまでどおりサーバーの状態を示します。起動を要求した後は、もう一度状態を確認してください。

> 注（コードとの対応）: セッションを使った再起動は、サーバーが ADB（uid 2000）で動いていて、オフライン再起動の設定が「無効」以外のときだけです。待機中に `mode=root` で起動や再起動をすると、待機のセッションを終了してから root で起動します（`ControlCommandExecutor.kt`）。
