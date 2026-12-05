# Googlebook とヘッドレスの Android ユーザー

**日本語** | [English](googlebook.en.md)

Googlebook への対応は、上流の `dev` ブランチで試験的に行われているものです。デバッグ版のビルドと自動テストは通っています。上流のプロジェクトには実機の Googlebook がないため、ペア設定、起動、アプリのアクセスは、まだ実機で確かめる必要があります。

> [!NOTE]
> このフォーク（Yozuku）には、上流の r66 の取り込みでこの対応が入りました。このフォークでも Googlebook の実機では確かめていません。

Android の「ヘッドレス システム ユーザー モード」を使う Googlebook のシステムでは、ユーザー 0 はシステムのサービス用に予約されています。Yozuku は Android から指定のメインユーザーを取得し、そのユーザーを、マネージャーの検出、Binder の配布、アプリの権限の確認画面、UserService の起動、シェルのクライアントに使います。

Yozuku は Android のメインユーザーにインストールしてください。サービスは、デバイスが対応している許可済みの ADB 接続で起動します。ワイヤレスデバッグを使う場合は、サービスを起動する前に Android のペア設定の画面でペア設定をしてください。起動時の自動起動にも同じ許可の条件があり、再起動の後にシステムがワイヤレスデバッグを元に戻すかどうかによって動くかどうかが決まります。

ヘッドレスのシステムでは、Yozuku はペア設定済みの TLS の接続を使い続けます。転送の方法を切り替えると Googlebook でのデバッグが途切れることがあるため、アプリは従来の TCP への切り替えを使えないようにしています。ワイヤレスデバッグやほかの ADB の転送の方法を使えるかどうかは、デバイスとその管理ポリシーによって異なります。

アプリのアクセスには、引き続き許可が必要です。ヘッドレスのシステムユーザーには、クライアントのアクセスを与えません。仕事用プロファイルで権限の確認画面をマネージャーが表示するには、そのプロファイルを Yozuku のアクセスのポリシーで有効にし、かつ指定のメインユーザーに属している必要があります。ほかのユーザーは、マネージャーの特権を引き継ぎません。ADB で起動したサーバーでは、すでに許可されている ADB のシェルから実行した `rish` が、同じ shell の UID で接続できます。

## 参考資料

- [Android のマルチユーザーのモデル](https://source.android.com/docs/devices/admin/multi-user)（英語）
- [AOSP の UserManager のサービス](https://android.googlesource.com/platform/frameworks/base/+/master/services/core/java/com/android/server/pm/UserManagerService.java)
- [AOSP のユーザーのシェルコマンド](https://android.googlesource.com/platform/frameworks/base/+/master/services/core/java/com/android/server/pm/UserManagerServiceShellCommand.java)
- [Shevery の PR #416](https://github.com/HmnDev-Tech/shevery/pull/416)（英語）。影響を受けるデバイスの形態と転送の動作の参考にしたもの
