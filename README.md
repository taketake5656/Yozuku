<p align="center">
  <img src="manager/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="128" alt="Yozuku icon" />
</p>

# Yozuku

**日本語** | [English](README.en.md)

**Yozuku** は、kerneldroid による **Shizuku** のフォーク [Nightzuku](https://github.com/kerneldroid/Nightzuku) を、日本語化したものです。「Night（夜）」を日本語の「夜（Yo）」に置き換えて、Yozuku という表示名にしています。

Yozuku は、許可したアプリが Binder を通じてシステム API を呼び出せるようにする Android のサービスです。Shizuku をもとにしていて、ADB の権限か、root 化したデバイスでは root の権限で動きます。マネージャーには、スマートフォン・タブレット、Android TV、Wear OS のそれぞれに専用の画面があります。

> [!NOTE]
> このリポジトリ（[taketake5656/Yozuku](https://github.com/taketake5656/Yozuku)）は [kerneldroid/Nightzuku](https://github.com/kerneldroid/Nightzuku) のフォークで、アプリの日本語化を行っています。アプリの表示名は Yozuku ですが、パッケージ ID は Nightzuku と同じ `kerneldroid.nightzuku` のままです。署名が異なるため、kerneldroid 版の Nightzuku から上書きでインストールすることはできません。先にアンインストールしてください。

[ダウンロード](https://github.com/taketake5656/Yozuku/releases) · [ユーザー向け Wiki（上流、英語）](https://github.com/kerneldroid/Nightzuku/wiki) · [リリースの確認](docs/releases.md) · [脆弱性の報告](SECURITY.md)

## はじめに

1. 通常版のリリースの APK をダウンロードします。パッケージ ID は `kerneldroid.nightzuku` です。
2. Android 11 以降のワイヤレスデバッグ、PC からの ADB、または root 化済みのデバイスでは root で、サービスを起動します。
3. 対応するアプリを開き、アクセスの要求を確認します。許可済みのアプリは、Yozuku の **アプリの管理** で管理します。

Yozuku は Android 7.1 以降で動きます。起動の方法はデバイスと Android のバージョンによって異なります。互換性、ペア設定、起動時の自動起動については、[セットアップガイド](https://github.com/kerneldroid/Nightzuku/wiki/Getting-Started)（上流の Wiki、英語）を参照してください。

Googlebook OS への対応は、上流の `dev` ブランチで確認済みです（gbOS86 で、ワイヤレスデバッグと KernelSU を使って確認）。このフォークには r66 の取り込みで入りました（このフォークでは Googlebook の実機では確かめていません）。[Googlebook のガイド](docs/googlebook.md)

## 機能

- **アプリのアクセスの制御**: そのセッションだけの許可、すべてのアクセスの一時停止、ユーザーやプロファイルごとのアクセスの設定。
- **クライアントの互換性**: ネイティブの Nightzuku の Binder API と、従来の Shizuku のインターフェースに対応します。従来のインターフェースは **セキュリティとアクセス** で無効にできます。
- **自動化とインテント**: カーネルで呼び出し元を確かめる `ContentProvider`（`kerneldroid.nightzuku.control`）と、リプレイ攻撃を防ぐ HMAC-SHA256 のブロードキャスト インテント（アプリごとのスコープ付きの鍵）。[自動化とインテント](docs/automation-and-intents.md) を参照してください。
- **[オフライン再起動](docs/offline-restart.md)**: ADB で動いているサーバーを、所有者が Wi-Fi なしで再起動したり、一時的な待機のセッションを保ったりできます。設定で有効にします。
- **サービスの診断**: デバッグログと [NightDog](docs/nightdog.md)。NightDog は `shizuku_server` の中で動く任意のウォッチドッグで、止まったスレッドやシステムサービスの Binder を復旧します。

ADB モジュールと LPE コネクタは、現在の開発版から削除されました。

## スクリーンショット

<details>
<summary>スマートフォン、Wear OS、Android TV</summary>

| スマートフォン | Wear OS | Android TV |
| :---: | :---: | :---: |
| <img src="screenshots/phone/main.webp" width="175" alt="スマートフォンでの Yozuku のホーム画面"> | <img src="screenshots/wearos/main.webp" width="135" alt="Wear OS での Yozuku のホーム画面"> | <img src="screenshots/tv/main.webp" width="310" alt="Android TV での Yozuku のホーム画面"> |

[すべてのスクリーンショット](screenshots)。上流のワークフローがエミュレーターで撮影したもの（英語表示）で、現在のビルドより古いことがあります。

</details>

## ソースからのビルド

JDK 21、Android SDK 37 と Build Tools 37.0.0、Android NDK 29.0.14206865、stable の Rust と `cargo-ndk` を使います。CI で使う SDK のパッケージと Rust のターゲットは、[App ワークフロー](.github/workflows/app.yml) にあります。

- [rustup](https://rustup.rs/)（stable の Rust）。Windows では Visual Studio Build Tools の「C++ によるデスクトップ開発」も必要です
- Android 向けターゲット: `rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android`
- [cargo-ndk](https://github.com/bbqsrc/cargo-ndk): `cargo install cargo-ndk --locked`

```sh
git clone --recurse-submodules https://github.com/taketake5656/Yozuku.git
cd Yozuku
./gradlew :manager:assembleDebug
```

- [API と組み込みのガイド](https://github.com/kerneldroid/nightzuku-api)（英語）
- [自動化とインテント](docs/automation-and-intents.md)
- [Android 17 の互換性の調査](docs/android17/README.md)
- [Googlebook とヘッドレスの Android ユーザー](docs/googlebook.md)
- [単体テストのワークフロー](.github/workflows/unit-tests.yml)

### リリース版のビルド（GitHub Actions）

`.github/workflows/release.yml` で、署名済みのリリース版をビルドできます。署名にはリポジトリの Secrets（`KEYSTORE`、`KEYSTORE_PASSWORD`、`KEYSTORE_ALIAS`、`KEYSTORE_ALIAS_PASSWORD`）を使用します。Secrets が未設定の場合はビルドが失敗します。

ワークフローは、次の 2 つの APK をビルドします（どちらも同じ鍵で署名します）。あわせて、ビルドの来歴の証明（attestation）を作り、その束（`nightzuku-provenance.sigstore.json`）も添付します。確認のしかたは [リリースの確認](docs/releases.md) を参照してください。

- `nightzuku-<タグ>-release.apk`: 通常版（パッケージ ID `kerneldroid.nightzuku`）
- `nightzuku-<タグ>-stealth-<パッケージ ID>.apk`: ステルス版。パッケージ ID をビルドのたびにランダムな値（`com.xxxxxxxx.xxxxxxxx` の形）にしたもので、手動実行のときは入力欄 `stealth_id` で固定の値を指定することもできます。プロバイダのオーソリティ（`kerneldroid.nightzuku.*`）は通常版と同じなので、通常版と同時にはインストールできません

上流は、Shizuku のパッケージ ID（`moe.shizuku.privileged.api`）があるかどうかを確認するアプリ向けの互換スタブ（`nightzuku-stub-<タグ>.apk`）もビルドしますが、このフォークではビルドしません。スタブは上流の別リポジトリ [kerneldroid/nightzuku-stub](https://github.com/kerneldroid/nightzuku-stub) をビルドするもので、署名鍵を使う環境で外部のリポジトリをビルドすることになるのと、ライセンスの節で派生版に禁じているパッケージ ID を使うためです。必要な場合は上流のリリースのものを使ってください。

- **GitHub Release として公開する**: `v` で始まるタグを push します。ビルドした APK が添付されたリリースが自動で作成されます。

  ```sh
  git tag v13.7.1-ja1
  git push origin v13.7.1-ja1
  ```

- **ビルドだけ行う**: GitHub の Actions タブで「Release」ワークフローを選び、「Run workflow」から手動で実行します。APK は実行結果の Artifacts からダウンロードできます。デバッグ版だけが必要な場合は「App」ワークフローを使います。

## ライセンス

[Apache License 2.0](LICENSE) で公開しています。ランチャーのアイコンは、Yozuku を表す目的にのみ使用できます。派生版は独自のブランドを使い、Shizuku という名前と、互換スタブの ID `moe.shizuku.privileged.api` を使わないでください（このフォークでは互換スタブをビルドしません）。

## クレジット

- **[RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)** — 上流のアーキテクチャと Binder のプロトコル。
- **[MonetSU](https://github.com/monetcarlos2026/MonetSU)** — MonetCarlos によるオフライン再起動のアイデア。
- **[Razgame](https://github.com/Razgame/Shizuku)** — アプリ一覧の修正（[コミット](https://github.com/kerneldroid/Nightzuku/commit/6e92830e34ca109e9029f1dbdf3c819c64402b8f)）。
- **[Porter（d4rken-org）](https://github.com/d4rken-org/porter)** — 署名の検証、設定ファイルの所有権、より安全な権限の要求、ワイヤレス ADB の検出についてのアイデア。
- **[Dimzuku](https://github.com/Dimlos-jp/Dimzuku) と [BombPerry の Shizuku のフォーク](https://github.com/BombPerry/Shizuku)** — ロック解除前のワイヤレス ADB による起動、ループバックのスキャン、ポートの履歴についてのアイデア。
- **[thedjchi](https://github.com/thedjchi)** — Nightzuku に取り入れられた機能のアイデア。
