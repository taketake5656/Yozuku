# Android 17 の GSI と Shizuku の互換性の調査

**日本語** | [English](README.en.md)

**2026 年 11 月 27 日時点の内容です。** このレポートは、リリースの時系列、Android 17 の GSI イメージの比較、Shizuku と Yozuku の互換性についての調査結果、Discussion #19 のコードレビューをまとめたものです。この時点で入手できる最新の QPR のベータ版として、Google は Android 17 QPR3 Beta 4（`DP11.261030.003`、2026 年 11 月 12 日）を挙げています。[QPR3 のリリースノート](https://developer.android.com/about/versions/17/qpr3/release-notes) · [QPR3 の GSI のリリース](https://developer.android.com/about/versions/17/qpr3/gsi-release-notes)

**目次:** [主な結果](#shizuku-と-yozuku-についての主な結果) · [リリースの経緯](#android-17-のリリースの時系列と公表された変更) · [GSI の比較](#gsi-のファイルシステムと成果物の比較) · [非公開 API](#非公開-api-の互換性) · [ADB と Discussion #19](#adb-の設定と-discussion-19) · [起動時の動作のリビジョン](#yozuku-の起動時の動作-別々のコードのリビジョン) · [GSI の起動の試み](#gsi-の起動の試み) · [調査の限界](#分析の限界)

## 調査の範囲と根拠

- **イメージの静的な調査:** Android 17 Beta 1 から QPR3 Beta 4 までの、Google の AOSP ARM64 GSI のアーカイブ 16 個（すべて完全なもの）。正確な ZIP の名前、URL、チェックサム、ビルド ID はビルドの一覧にあります: [gsi-builds.tsv](gsi-builds.tsv)。
- **リリースの経緯:** 時系列には、この 16 個のイメージに含まれないリリースも記録しています。調べたイメージと、一覧にあるだけのもの、ダウンロードが途中のもの、入手できない GSI のアーカイブとを区別しています。時系列に載っているリリースが、そのまま静的な比較の対象になっているわけではありません。
- **調べ方:** アーカイブのハッシュと `build.prop` の ID を確認し、EXT4 の `system.img` を読み取り専用で調べました。framework、services、SettingsProvider、リソースのマニフェスト、ADB の APEX の中身から、必要な部分を調べています。ファイルのパスごとの TSV の出力はユーザーの依頼で削除しました。件数のまとめと、主な構造の変化は以下に残しています。
- **実行時:** GSI が起動することは確認できていません。Android Emulator 37.2.12 は入っていますが、`/dev/kvm` と ARM64 の AVD のイメージがありません。実際の QPR3 Beta 4 の x86_64 の GSI は別に試しました。[GSI の起動を試した状況](#gsi-の起動の試み)を参照してください。
- **GSI の起動の切り分け:** 静的な比較に使った 16 個のアーカイブは ARM64 のものです。エミュレーターが ARM64 のホストでしか動かせないことを確認した後、x86_64 のホストでの起動は見送りました。Google の GSI のアーカイブに入っているのは汎用のシステムパーティションで、デバイスの boot や vendor のイメージがそろっているわけではありません。[GSI の要件](https://developer.android.com/topic/generic-system-image/) · [エミュレーターのアクセラレーション](https://developer.android.com/studio/run/emulator-acceleration) · [AOSP のエミュレーターの起動部分](https://android.googlesource.com/platform/external/qemu/+/emu-master-dev/android/emulator/main-emulator.cpp)

## Shizuku と Yozuku についての主な結果

### 症状と変更の対応

| 症状 | 調べたイメージで最初に確認できたもの | 根拠からわかること |
| --- | --- | --- |
| 古いサーバーが `getInstalledPackages` で `NoSuchMethodError` を投げる、またはインストール済みのパッケージを列挙できなくなる | 本体の Beta 3 `CP21.260306.017` | `IPackageManager.getInstalledPackages(long, int)` が `PackageInfoList` を返すようになりました。戻り値が `ParceledListSlice` の版に対してコンパイルされた呼び出し側は、メソッドのディスクリプタが異なります。これはサーバー側の互換性の問題です。調べた Beta 1 は、まだ古い戻り値の型です。 |
| 古いサーバーが 3 引数の `getUsers` で `NoSuchMethodError` を投げる、または複数のユーザーを列挙できなくなる | 本体の Beta 1 `CP21.260116.011.B1` | 出荷された `IUserManager` は、`getUsers` のオーバーロードのうち、すでに `getUsers(boolean)` しか公開していません。変更が入った時期は、最初に調べたイメージより前ということしかわかりません。 |
| `adbd` が動いているのに、アプリが USB デバッグをオフと表示する | QPR1 の安定版 `CP3A.260905.010` | コンパイル済みの SettingsProvider は、通常の呼び出し元に対して `adb_enabled` に `0` を返すことがあります。この読み取りの結果をデーモンの状態とみなす側は、起動を誤って中止するおそれがあります。本体の Beta 4 にもアノテーションはありますが、コンパイル済みのフラグで値の伏せは無効になっています。 |
| 使えるのに、アプリがワイヤレスデバッグをオフと表示する | QPR3 Beta 1 `DP11.260918.006` と Beta 4 `DP11.261030.003` | どちらも、プロバイダ側で `adb_wifi_enabled` と `adb_enabled` の値を `0` に伏せる処理が有効です。QPR2 Beta 6.1 は両方のアノテーションを持ちますが、値を伏せる処理のゲートは無効です。有効なビルドでは、設定の読み取りはデーモンの状態の代わりとして信頼できません。 |
| Global の設定の書き込みが権限のエラーで失敗する | 16 個すべてで、Global の設定の変更に対する主な権限の確認は同じ | `SettingsProvider.mutateGlobalSetting` は `WRITE_SECURE_SETTINGS` を求め、さらに呼び出し元、ユーザー、制限を確認します。`MANAGE_DEBUGGING` は、特権が必要な `AdbService` の Binder の操作に必要です。失敗した API と例外から、どちらの経路を通ったかがわかります。 |
| API 37 をターゲットにするアプリで、ローカルでのワイヤレスの検出や LAN での接続が失敗する | Android 17 のドキュメントにあるローカルネットワークのポリシー。Google は QPR1 Beta 4 で、ワイヤレス ADB とローカルネットワークの不具合（リグレッション）を修正したとも報告しています。 | アプリが `ACCESS_LOCAL_NETWORK` を持っていたか、失敗したのが検出、接続、承認のどれかを確かめてください。この不具合が Shizuku に与える影響はまだ確認できていません。 |
| 非公開の `IAdbManager.denyWirelessDebugging()` を呼ぶクライアントが、リンクに失敗する | QPR3 Beta 4 `DP11.261030.003` | 引数のないディスクリプタが `denyWirelessDebugging(boolean, String, String)` に置き換わりました。古い非公開の Binder のメソッドを呼ぶ側が動かなくなるおそれがあります。 |
| 自動起動が、最初のロック解除の後でしか成功しない | 16 個のイメージでは未解決 | 失敗の原因は、検出、サービスの開始、認証情報へのアクセス、承認、Binder の配布のどれより前にもありえます。リビジョン `5668e79` は、ADB の起動時のジョブを `BOOT_COMPLETED` で予約します。#19 で話題になった `d03716d3` の Direct Boot の実装は、その APK とデバイスでの確認が別に必要です。 |

[Android のローカルネットワークの権限](https://developer.android.com/privacy-and-security/local-network-permission) · [QPR1 のリリースノート](https://developer.android.com/about/versions/17/qpr1/release-notes) · [Nightzuku の Discussion #19](https://github.com/kerneldroid/Nightzuku/discussions/19)

## framework と services の確認点

`framework.jar` と `services.jar` の SHA-256 は、調べたイメージごとにすべて異なります。クラスの数は、それぞれの JAR に入っているすべての DEX を数えたものです。自動生成のクラスや合成クラスも含むので、この数はパッケージに入っている中身の量の目安です。ABI についての判断には、以下の正確なディスクリプタを使ってください。

| トラック | GSI のビルド ID | framework の DEX のクラス数 | services の DEX のクラス数 |
| --- | --- | ---: | ---: |
| 本体の Beta 1 | `CP21.260116.011.B1` | 38,284 | 16,383 |
| 本体の Beta 3 | `CP21.260306.017` | 38,962 | 17,828 |
| 本体の Beta 4 | `CP21.260330.008` | 36,590 | 18,264 |
| 本体の安定版 | `CP2A.260605.012` | 36,590 | 18,302 |
| QPR1 Beta 2 | `CP31.260423.012.A1` | 36,751 | 18,411 |
| QPR1 Beta 3 | `CP31.260508.005` | 36,882 | 18,749 |
| QPR1 Beta 4 | `CP31.260522.006` | 36,987 | 18,820 |
| QPR1 Beta 6 | `CP31.260618.005` | 37,417 | 19,013 |
| QPR1 Beta 7 | `CP31.260623.005` | 37,441 | 18,989 |
| QPR1 Beta 8 | `CP31.260623.010` | 37,442 | 18,990 |
| QPR1 の安定版 | `CP3A.260905.010` | 37,450 | 19,024 |
| QPR2 Beta 1 | `CP41.260701.005` | 37,624 | 19,071 |
| QPR2 Beta 3 | `CP41.260731.005.B1` | 38,195 | 19,424 |
| QPR2 Beta 6.1 | `CP41.260831.007.A3` | 38,773 | 19,882 |
| QPR3 Beta 1 | `DP11.260918.006` | 38,980 | 20,147 |
| QPR3 Beta 4 | `DP11.261030.003` | 40,545 | 20,165 |

### 非公開の Binder の宣言

パッケージ、ユーザー、権限の確認は、`framework.jar` の `android/content/pm/IPackageManager`、`android/os/IUserManager`、`android/permission/IPermissionManager` で行っています。

- `getPackageInfo(Ljava/lang/String;JI)Landroid/content/pm/PackageInfo;`、`getApplicationInfo(Ljava/lang/String;JI)Landroid/content/pm/ApplicationInfo;`、`getInstalledApplications(JI)Landroid/content/pm/ParceledListSlice;` は 16 個すべてで一致します。`getInstalledPackages(JI)` は、調べた範囲では Beta 1 から Beta 3 の間で戻り値の型が変わっています。`InstalledPackagesCompat` はすでに引数の型でメソッドを解決し、戻り値をそろえています。[上流 Nightzuku の互換コード](https://github.com/kerneldroid/Nightzuku/blob/5668e79acc841c5446e3deaa1c57f2b65e67c5bf/common/src/main/java/rikka/shizuku/common/util/InstalledPackagesCompat.kt)
- 確認した `IPermissionManager` のメソッドは、16 個のビルドすべてでディスクリプタが同じです。`checkPermission`、`grantRuntimePermission`、`revokeRuntimePermission` は、`String` の永続的なデバイス ID を受け取ります。`checkUidPermission` は整数のデバイス ID を受け取ります。
- `IUserManager.getUsers(Z)Ljava/util/List;` は 16 個すべてにあり、boolean を 3 つ取るディスクリプタはありません。`UsersCompat` は古いシグネチャの `NoSuchMethodError` を捕まえて、残っているオーバーロードを使います。[上流 Nightzuku の互換コード](https://github.com/kerneldroid/Nightzuku/blob/5668e79acc841c5446e3deaa1c57f2b65e67c5bf/server/src/main/java/rikka/shizuku/server/util/UsersCompat.kt)
- `IAdbManager` には、本体の Beta 3 と Beta 4 の間で `getAdbWirelessHostName()Ljava/lang/String;` が加わりました。QPR3 Beta 4 では、`denyWirelessDebugging()V` が `denyWirelessDebugging(ZLjava/lang/String;Ljava/lang/String;)V` に置き換わりました。確認した ADB の操作について、別の特権の境界は `services.jar` の `com/android/server/adb/AdbService` クラスにあります。

### デーモン、サービスの開始、検出

- `services.jar` には、16 個のビルドすべてで、`AdbWifiNetworkMonitor`、ネットワークの切り替わりの処理、`AdbDebuggingManager` での信頼済みのネットワークの判定が入っています。このことから、プラットフォームに信頼済みのネットワークの経路があることはわかります。最初のロック解除の前にそれが実行されるかどうかは、実際の起動とネットワークの状態によります。[Google による ADB Wi-Fi 2.0 の発表](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0)
- `com.android.adbd.capex` にデーモンが入っています。中の `/bin/adbd` のハッシュを取ると、12 種類のバイナリがありました。本体の Beta 4 と本体の安定版は同じものです。QPR1 の Beta 6、7、8 と安定版も、別の同じものです。中の `/etc/init.rc` は 16 個すべてでバイト単位で一致します。同じデバイス内からの接続のポリシーは、実行時の別の問題として残ります。
- `services.jar` には、16 個すべてで、`ActiveServices` のフォアグラウンドサービスの開始の確認（`BOOT_COMPLETED` での開始を認める経路と `ForegroundServiceStartNotAllowedException` を含む）が入っています。特定の `connectedDevice` のサービスがこの例外を受けるかどうかは、アプリ、起動の状況、ビルド、デバイスの設定によります。[フォアグラウンドサービスの種類](https://developer.android.com/develop/background-work/services/fgs/service-types)
- `framework-res.apk` は、すべてのイメージで `ACCESS_LOCAL_NETWORK` を dangerous（危険）な権限として宣言しています。API 37 をターゲットにするアプリへの、ドキュメントにある制限は、mDNS の結果が得られないことや LAN のソケットの失敗について、別の説明になります。Nightzuku のリビジョン `5668e79` は API 37 をターゲットにし、この権限を宣言して、mDNS の経路で確認しています。[権限のガイド](https://developer.android.com/privacy-and-security/local-network-permission) · [上流 Nightzuku の検出のコード](https://github.com/kerneldroid/Nightzuku/blob/5668e79acc841c5446e3deaa1c57f2b65e67c5bf/manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt)

## Android 17 のリリースの時系列と公表された変更

ベータ版の日付とデバイスのビルド ID は、Google のリリースノートによります。安定版の行の日付は、かっこの中にその出典を示しています。GSI のビルド ID は、`out/android17-gsi/catalog.tsv` のアーカイブの名前によります。**Local** は `out/android17-gsi/images/` に完全な ZIP があるもの、**Partial** はダウンロードが途中のもの、**Catalog** は URL を記録しているだけで完全な手元のコピーがないものです。ビルドの一覧には、調べた 16 個のイメージについて、直接の URL、公表されている SHA-256 のチェックサム、Google の数字のビルド ID を載せています。[ビルドの一覧](gsi-builds.tsv)

### 本体のリリース

[Android 17 のベータ版のノート](https://developer.android.com/about/versions/17/release-notes) · [安定版の発表](https://android-developers.googleblog.com/2026/06/Android-17.html) · [安定版の GSI](https://developer.android.com/about/versions/17/gsi-release-notes) · [AOSP のビルドのタグ](https://source.android.com/docs/setup/reference/build-numbers)

| 日付（2026 年） | リリース | 公表されたビルド | ARM64 GSI | 対象 |
| --- | --- | --- | --- | --- |
| 2 月 13 日 | Beta 1 | `CP21.260116.011.B1`、`CP21.260116.011.A1` | `CP21.260116.011.B1` | Local |
| 2 月 26 日 | Beta 2 | `CP21.260206.011`、`CP21.260206.011.A1` | `CP21.260206.011` | Catalog |
| 3 月 26 日 | Beta 3 | `CP21.260306.017` | `CP21.260306.017` | Local |
| 4 月 16 日 | Beta 4 | `CP21.260330.008` | `CP21.260330.008` | Local |
| 6 月 1 日 | Beta 4.1 | `CP21.260330.011` | `CP21.260330.011` | Catalog |
| 6 月 18 日（GSI） | 安定版 | `CP2A.260605.016`（AOSP `android-17.0.0_r1`） | `CP2A.260605.012` | Local |

### QPR1

[QPR1 のベータ版のノート](https://developer.android.com/about/versions/17/qpr1/release-notes) · [9 月の Pixel のアップデート](https://support.google.com/pixelphone/thread/467705218/google-pixel-update-september-2026?hl=en) · [安定版の GSI](https://developer.android.com/about/versions/17/qpr1/gsi-release-notes) · [Beta 9 の GSI の一覧（アーカイブ）](https://web.archive.org/web/20260906220712/https://developer.android.com/topic/generic-system-image/releases)

| 日付（2026 年） | リリース | 公表されたデバイスのビルド | ARM64 GSI | 対象 |
| --- | --- | --- | --- | --- |
| 4 月 22 日 | Beta 1 | `CP31.260403.005.A1` | — | 初期の一覧は本体の Beta 4 を指していた（[Google の Issue #508092631](https://issuetracker.google.com/issues/508092631)） |
| 5 月 6 日 | Beta 2 | `CP31.260423.012.A1` | `CP31.260423.012.A1` | Local |
| 5 月 19 日 | Beta 3 | `CP31.260508.005` | `CP31.260508.005` | Local |
| 6 月 10 日 | Beta 4 | `CP31.260522.006` | `CP31.260522.006` | Local |
| 6 月 23 日 | Beta 5 | `CP31.260608.007` | — | GSI の URL は未確認 |
| 7 月 1 日 | Beta 6 | `CP31.260618.005` | `CP31.260618.005` | Local |
| 7 月 15 日 | Beta 7 | `CP31.260623.005` | `CP31.260623.005` | Local |
| 7 月 31 日 | Beta 8 | `CP31.260623.010` | `CP31.260623.010` | Local |
| 8 月 17 日 | Beta 9 | `CP31.260623.012` | `CP31.260623.013` | Partial |
| 9 月 17 日（GSI） | 安定版 | `CP3A.260905.009`（9 月の Pixel のアップデート） | `CP3A.260905.010` | Local |

### QPR2

[QPR2 のベータ版のノート](https://developer.android.com/about/versions/17/qpr2/release-notes) · [QPR2 の GSI](https://developer.android.com/about/versions/17/qpr2/gsi-release-notes) · [11 月の Pixel のアップデート](https://support.google.com/pixelphone/thread/477214134/google-pixel-update-november-2026?hl=en-gb) · [11 月の Pixel のセキュリティ情報](https://source.android.com/docs/security/bulletin/pixel/2026/2026-11-01)

| 日付（2026 年） | リリース | 公表されたデバイスのビルド | ARM64 GSI | 対象 |
| --- | --- | --- | --- | --- |
| 7 月 20 日 | Beta 1 | `CP41.260701.005` | `CP41.260701.005` | Local |
| 8 月 3 日 | Beta 2 | `CP41.260717.006` | `CP41.260717.006` | Partial |
| 8 月 14 日 | Beta 3 | `CP41.260731.005.A2`、`CP41.260731.005.B1` | `CP41.260731.005.B1` | Local |
| 8 月 28 日 | Beta 4 | `CP41.260814.003.A2`、`CP41.260814.003.B1`、`CP41.260814.003.C2` | `CP41.260814.003.B1` | Partial |
| 9 月 15 日 | Beta 5 | `CP41.260828.004.A8`、`CP41.260828.005.A6` | `CP41.260828.004.A8` | Partial |
| 9 月 24 日 | Beta 6 | `CP41.260831.007` | `CP41.260831.007` | Catalog |
| 9 月 29 日 | Beta 6.1 | `CP41.260831.007.A3`、`CP41.260831.011` | `CP41.260831.007.A3` | Local |
| 10 月 9 日 | Beta 7 | `CP41.260831.016` | `CP41.260831.016` | Partial |
| 10 月 16 日 | Beta 7.1 | `CP41.260831.019` | `CP41.260831.019` | Catalog。アーカイブの URL は HTTP 404 |
| 11 月 10 日（Pixel） | 安定版 | `CP4A.261105.040.A1`、`CP4A.261105.040.D1`（グローバル版のビルド） | — | 安定版の GSI の URL は未確認 |

現在の QPR2 の GSI のページでは、ダウンロードの節に `CP41.260831.019` と書かれていますが、配布されている ARM64 の ZIP は `CP41.260831.007.A3` です。手元の QPR2 Beta 6.1 のイメージの結果を引用するときは、ZIP の ID を使ってください。[現在の GSI の一覧](https://developer.android.com/about/versions/17/qpr2/gsi-release-notes) · [Beta 7.1 の一覧（アーカイブ）](https://web.archive.org/web/20261018104138/https://developer.android.com/topic/generic-system-image/releases)

### QPR3

[QPR3 のベータ版のノート](https://developer.android.com/about/versions/17/qpr3/release-notes) · [QPR3 Beta 4 の GSI](https://developer.android.com/about/versions/17/qpr3/gsi-release-notes)

| 日付（2026 年） | リリース | 公表されたデバイスのビルド | ARM64 GSI | 対象 |
| --- | --- | --- | --- | --- |
| 10 月 2 日 | Beta 1 | `DP11.260918.005`、`DP11.260918.006` | `DP11.260918.006` | Local |
| 10 月 20 日 | Beta 2 | `DP11.261002.005` | `DP11.261002.005` | Partial |
| 10 月 29 日 | Beta 3 | `DP11.261016.003`、`DP11.261016.004` | `DP11.261016.003` | Partial |
| 11 月 12 日 | Beta 4 | `DP11.261030.003` | `DP11.261030.003` | Local |

## 公表されたプラットフォームの変更

### Android 17 本体（API 37）

- **Beta 1。** Android 17 をターゲットにするアプリは、大きな画面でサイズ変更と向きの変更を全般的に拒否する設定が使えなくなりました（ドキュメントにある例外を除く）。API 37 をターゲットにするアプリ向けのロックフリーの `MessageQueue`、ART の世代別ガベージコレクション、プロファイリングのトリガーの追加、カスタム通知の確認の強化、一部の構成の変更でのアクティビティの再起動の削減が入りました。メディアでは、カメラのセッションの動的な更新、画質を一定にする動画のエンコード、VVC への対応が加わりました。[Beta 1 の発表](https://android-developers.googleblog.com/2026/02/the-first-beta-of-android-17.html) · [API 37 をターゲットにするアプリの動作の変更](https://developer.android.com/about/versions/17/behavior-changes-17)
- **Beta 2。** Google は、アプリのバブルの対応範囲の拡大をプレビューとして示し、連絡先の選択ツールとシステムのスポイトを導入し、デバイス間の引き継ぎと距離測定の API を加えました。タッチパッドは、ポインターのキャプチャ中に、既定で相対的な移動量を報告するようになりました。リリースノートには、ワイヤレスデバッグの QR コードスキャナーのレイアウトの修正も載っています。[Beta 2 の発表](https://android-developers.googleblog.com/2026/02/the-second-beta-of-android-17.html) · [ベータ版のノート](https://developer.android.com/about/versions/17/release-notes)
- **Beta 3。** 公開 API がプラットフォームの安定版に達しました。耐量子暗号の APK 署名、システムが描画するボタンによるセッション単位の位置情報へのアクセス、アイドル中のアラームのリスナーの API、`ImageFormat.RAW14`、ベンダーのカメラの拡張機能、補聴器への音声の出力が加わりました。[Beta 3 の発表](https://android-developers.googleblog.com/2026/03/the-third-beta-of-android-17.html) · [36 からの API の差分](https://developer.android.com/sdk/api_diff/37/changes/jdiff_statistics)
- **Beta 4 と 4.1。** Beta 4 では、アプリごとのメモリの上限と、プロファイル間のループバックの既定での分離がドキュメントに加わりました。同じプロファイル内のループバックは、ドキュメントにあるルールのもとで引き続き使えます。Beta 4 では、バックグラウンドの音声の制限の一部も見直されました。Beta 4.1 では、ステータスのインジケーター、Bluetooth の音声、補聴器のペア設定、外部ディスプレイの不具合が修正されました。[ベータ版のノート](https://developer.android.com/about/versions/17/release-notes) · [すべてのアプリの動作の変更](https://developer.android.com/about/versions/17/behavior-changes-all)
- **安定版。** Google は 6 月 16 日に Android 17 の安定版を発表し、安定版の GSI の日付は 6 月 18 日です。API 37 をターゲットにするアプリへの変更には、ローカルのデバイスへのアクセスのための `ACCESS_LOCAL_NETWORK` 権限、`static final` フィールドの保護、ネイティブの動的なコードの読み込みの確認の強化があります。プラットフォームには、ジョブの新しい診断機能、コンパニオンデバイスと衛星の機能の拡張、連絡先とメッセージのプライバシーの変更も加わりました。[安定版の発表](https://android-developers.googleblog.com/2026/06/Android-17.html) · [プラットフォームの変更の一覧](https://developer.android.com/about/versions/17/summary)

### QPR1（API 37.1）

- **Beta 1〜3。** Google によると、Beta 1 ではターミナルと音声の HAL、Beta 2 では F2FS の安定性と Bluetooth テザリングの設定の保持、Beta 3 では Wi-Fi の品質の検出と再起動に関連するウィジェットの不具合が修正されました。[QPR1 のベータ版のノート](https://developer.android.com/about/versions/17/qpr1/release-notes)
- **Beta 4〜6。** Beta 4 では、報告されていたワイヤレス ADB とローカルネットワークの接続の不具合が修正されました。Beta 5 では、有効な VPN から除外したときの DownloadManager のタイムアウトと、ロックしたプライベート スペースのアプリが検索に表示される問題が修正されました。Beta 6 はプラットフォームの安定版に達し、`WindowManagerGlobal` のクラッシュとアクセス ポイントの名前の問題が修正されました。公開 API の差分は、入力、`java.util.jar` の一部、写真選択ツール、HTTP などのパッケージにわたります。[QPR1 のベータ版のノート](https://developer.android.com/about/versions/17/qpr1/release-notes) · [ワイヤレス ADB の Issue #506418219](https://issuetracker.google.com/issues/506418219) · [37 からの API の差分](https://developer.android.com/sdk/api_diff/37.1/changes/jdiff_statistics)
- **Beta 7〜9 と安定版。** その後のベータ版では、クイック設定の修正のほか、音声のバッファと NFC の不具合、指紋認証によるロック解除、再起動のループ、電池の消耗が修正されました。9 月の Pixel のリリースにも、システム UI、接続、安定性の修正が載っています。[QPR1 のベータ版のノート](https://developer.android.com/about/versions/17/qpr1/release-notes) · [9 月の Pixel のアップデート](https://support.google.com/pixelphone/thread/467705218/google-pixel-update-september-2026?hl=en)

### QPR2（API 37.2）

- **プラットフォームの動作。** Google のドキュメントには、プログラムからの着信転送の USSD の制限と、レシーバーが送信元と同じプロセスにあるブロードキャストの変更が書かれています。こうしたブロードキャストは、プロセスの重要度を上げなくなり、送信元が凍結されている間は待たされることがあり、プロセスが終了すると失われることがあります。公開 API の差分には、ID 認証情報、生体認証、アプリのロール、コンパニオンデバイス、フレームワークの API が含まれます。[QPR2 のベータ版のノート](https://developer.android.com/about/versions/17/qpr2/release-notes) · [37.1 からの API の差分](https://developer.android.com/sdk/api_diff/37.2/changes/jdiff_statistics)
- **Beta 1〜4。** Google によると、Beta 1 では Bluetooth の再ペア設定と通知の配信、Beta 3 では通知シェードのクラッシュ、Beta 4 では Bluetooth の通話の音声の経路、音声のリソースのロック、温度の安定性、UI の描画が修正されました。リリースノートには、Beta 2 のビルドの項目があります。[QPR2 のベータ版のノート](https://developer.android.com/about/versions/17/qpr2/release-notes)
- **Beta 5〜7.1 と安定版。** Beta 5 では、プライベート スペースのロック解除、カメラ、Bluetooth の問題が修正されました。Beta 6 では、カメラやマイクの使用中に再起動する問題が修正されました。Beta 7 では、DownloadManager の HTTPS の失敗と、アイドル時の電力消費の不具合が修正されました。Beta 7.1 では、UI がひどく止まる問題が修正されました。Google の 11 月の Pixel の発表には、デバイスについての修正がほかにも載っています。[QPR2 のベータ版のノート](https://developer.android.com/about/versions/17/qpr2/release-notes) · [11 月の Pixel のアップデート](https://support.google.com/pixelphone/thread/477214134/google-pixel-update-november-2026?hl=en-gb)

### QPR3

- **Beta 1〜2。** Google の時系列では、Beta 1 でプレビューのブランチが始まります。Beta 2 には、再起動、ロック画面の通知の重なり、Linux ターミナルの VM の起動、Wi-Fi Aware の再接続の修正が載っています。[QPR3 のベータ版のノート](https://developer.android.com/about/versions/17/qpr3/release-notes)
- **Beta 3〜4。** Beta 3 では、設定のプロセスが残り続ける問題、起動時とロック画面のクラッシュ、WPA-Enterprise の PEAP 認証、強制停止、ピクチャー イン ピクチャーでのアクティビティの起動の問題が修正されました。Beta 4 では、`system_server` のメモリリーク、Bluetooth の電力の使いすぎ、古い TLS のバージョンを拒否したときの Conscrypt のエラーの報告が修正されました。[QPR3 のベータ版のノート](https://developer.android.com/about/versions/17/qpr3/release-notes)

## ワイヤレスデバッグの根拠

- Base の Beta 4 で告知されたループバックの制限は、プロファイルをまたぐ通信が対象で、同じプロファイル内のループバックは引き続き使えると明記されています。API 37 をターゲットにするアプリのローカルネットワークの権限のルールは、LAN のアドレスへのアクセスが対象です。[Base のベータ版のリリースノート](https://developer.android.com/about/versions/17/release-notes) · [ローカルネットワークの保護](https://developer.android.com/privacy-and-security/local-network-permission)
- QPR1 の Beta 3 と Beta 4 は、Google が公表したワイヤレス ADB の修正をはさんで隣り合う、手元のイメージです。修正の説明は、接続の失敗をリリースの単位で比べるときの基準になります。[QPR1 のベータ版のリリースノート](https://developer.android.com/about/versions/17/qpr1/release-notes)
- Google は 9 月 9 日に ADB Wi-Fi 2.0 を発表しました。発表では、PC 側の mDNS のしくみの見直しと、信頼されていないネットワークでは `adbd` が自身を無効にし、ユーザーが許可したネットワークで再開することが説明されています。初回のロック解除のタイミング、`Settings.Global` の権限のポリシー、最初に実装された GSI がどれかは、それぞれ別に根拠を確かめるべき問題として残っています。[ADB Wi-Fi 2.0 の発表](https://android-developers.googleblog.com/2026/09/wireless-debugging-adb-wifi-2.html?hl=ro)

## GSI のファイルシステムと成果物の比較

## 調べたビルド

ビルド ID、SDK の値、パッチレベルは、アーカイブの `build.prop` から取ったものです。項目数は、アーカイブした `system.img` のツリーのファイル、ディレクトリ、シンボリックリンクを数えています。どの ZIP も、調べる前に、完全な状態で公開されている SHA‑256 と照合しました。正確なファイル名、アーカイブ全体のダイジェスト、ダウンロードの URL、入手元の一覧は、マニフェストに記録しています。[ビルドのマニフェスト](gsi-builds.tsv)

| トラック | リリース | ビルド ID | SDK（`sdk_full`） | プレビュー SDK | パッチ | 項目数 | ファイル数 |
| --- | --- | --- | --- | ---: | --- | ---: | ---: |
| Base | Beta 1 | `CP21.260116.011.B1` | `36` (`36.1`) | 1 | 2026-01-05 | 4,375 | 3,604 |
| Base | Beta 3 | `CP21.260306.017` | `37` (`37.0`) | 0 | 2026-03-05 | 4,347 | 3,583 |
| Base | Beta 4 | `CP21.260330.008` | `37` (`37.0`) | 0 | 2026-04-05 | 4,363 | 3,599 |
| Base | 安定版 | `CP2A.260605.012` | `37` (`37.0`) | 0 | 2026-06-05 | 4,363 | 3,599 |
| QPR1 | Beta 2 | `CP31.260423.012.A1` | `37` (`37.0`) | 3712 | 2026-04-05 | 4,361 | 3,597 |
| QPR1 | Beta 3 | `CP31.260508.005` | `37` (`37.0`) | 3713 | 2026-05-05 | 4,361 | 3,599 |
| QPR1 | Beta 4 | `CP31.260522.006` | `37` (`37.0`) | 3714 | 2026-05-05 | 4,368 | 3,606 |
| QPR1 | Beta 6 | `CP31.260618.005` | `37` (`37.1`) | 0 | 2026-06-05 | 4,376 | 3,613 |
| QPR1 | Beta 7 | `CP31.260623.005` | `37` (`37.1`) | 0 | 2026-07-05 | 4,378 | 3,615 |
| QPR1 | Beta 8 | `CP31.260623.010` | `37` (`37.1`) | 0 | 2026-07-05 | 4,378 | 3,615 |
| QPR1 | 安定版 | `CP3A.260905.010` | `37` (`37.1`) | 0 | 2026-09-05 | 4,390 | 3,624 |
| QPR2 | Beta 1 | `CP41.260701.005` | `37` (`37.1`) | 3721 | 2026-07-05 | 4,376 | 3,614 |
| QPR2 | Beta 3 | `CP41.260731.005.B1` | `37` (`37.1`) | 3723 | 2026-08-05 | 4,445 | 3,681 |
| QPR2 | Beta 6.1 | `CP41.260831.007.A3` | `37` (`37.2`) | 0 | 2026-09-05 | 4,455 | 3,690 |
| QPR3 | Beta 1 | `DP11.260918.006` | `37` (`37.2`) | 0 | 2026-09-05 | 4,365 | 3,649 |
| QPR3 | Beta 4 | `DP11.261030.003` | `37` (`37.2`) | 0 | 2026-10-05 | 4,416 | 3,694 |

## 同じトラック内の変化

各行は、1 つのリリーストラックの中で隣り合う、**調べた**ビルド同士を比べたものです。間に、調べていないリリースが 1 つ以上あることがあります。`File bytes`（ファイルの内容）は、同じパスの通常のファイルで SHA‑256 のダイジェストが異なるものの数です。`Mode/owner`（モード／所有者）は、モード、UID、GID の変更の数で、ほかの列と重なることがあります。`Paths with changes`（変更のあるパス）は、各パスを 1 回だけ数えています。

| 比較元 → 比較先 | 追加 | 削除 | ファイルの内容 | リンク先 | 種類 | モード／所有者 | 変更のあるパス |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `CP21.260116.011.B1` → `CP21.260306.017` | 66 | 94 | 2,344 | 0 | 1 | 0 | 2,505 |
| `CP21.260306.017` → `CP21.260330.008` | 25 | 9 | 2,235 | 0 | 0 | 0 | 2,269 |
| `CP21.260330.008` → `CP2A.260605.012` | 0 | 0 | 564 | 0 | 0 | 0 | 564 |
| `CP31.260423.012.A1` → `CP31.260508.005` | 6 | 6 | 1,744 | 0 | 0 | 0 | 1,756 |
| `CP31.260508.005` → `CP31.260522.006` | 7 | 0 | 1,647 | 0 | 0 | 0 | 1,654 |
| `CP31.260522.006` → `CP31.260618.005` | 51 | 43 | 1,866 | 0 | 0 | 0 | 1,960 |
| `CP31.260618.005` → `CP31.260623.005` | 2 | 0 | 1,072 | 0 | 0 | 0 | 1,074 |
| `CP31.260623.005` → `CP31.260623.010` | 0 | 0 | 471 | 0 | 0 | 0 | 471 |
| `CP31.260623.010` → `CP3A.260905.010` | 12 | 0 | 509 | 0 | 0 | 0 | 521 |
| `CP41.260701.005` → `CP41.260731.005.B1` | 100 | 31 | 2,339 | 0 | 1 | 0 | 2,471 |
| `CP41.260731.005.B1` → `CP41.260831.007.A3` | 30 | 20 | 2,094 | 0 | 0 | 0 | 2,144 |
| `DP11.260918.006` → `DP11.261030.003` | 92 | 41 | 2,423 | 0 | 0 | 0 | 2,556 |

### 変更のあったパスの、構成要素ごとの数

分類は、`system`、`system_ext`、`product` の下のパスで決めています。アプリの分類には、パッケージのファイルと、その事前最適化されたコードを含みます。APEX の分類は、`apex/` の中のコンテナとほかの項目を数えています。パッケージの設定には、権限の宣言、既定の付与、システムの設定、VINTF の XML ファイルを含みます。数には、追加・削除されたディレクトリも含みます。

| 比較元 → 比較先 | フレームワーク | APEX | 特権アプリ | システムアプリ | SELinux | 起動の設定 | パッケージの設定 | ネイティブの実行ファイル | ライブラリ | その他 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `CP21.260116.011.B1` → `CP21.260306.017` | 620 | 44 | 196 | 102 | 25 | 16 | 16 | 162 | 1,255 | 69 |
| `CP21.260306.017` → `CP21.260330.008` | 588 | 43 | 172 | 100 | 12 | 19 | 20 | 168 | 1,102 | 45 |
| `CP21.260330.008` → `CP2A.260605.012` | 301 | 31 | 92 | 36 | 2 | 3 | 3 | 14 | 60 | 22 |
| `CP31.260423.012.A1` → `CP31.260508.005` | 587 | 43 | 172 | 97 | 6 | 7 | 2 | 119 | 689 | 34 |
| `CP31.260508.005` → `CP31.260522.006` | 589 | 43 | 172 | 98 | 5 | 5 | 1 | 75 | 631 | 35 |
| `CP31.260522.006` → `CP31.260618.005` | 589 | 44 | 172 | 101 | 5 | 7 | 15 | 101 | 737 | 189 |
| `CP31.260618.005` → `CP31.260623.005` | 589 | 35 | 172 | 97 | 4 | 3 | 1 | 30 | 117 | 26 |
| `CP31.260623.005` → `CP31.260623.010` | 261 | 25 | 80 | 36 | 6 | 3 | 0 | 6 | 36 | 18 |
| `CP31.260623.010` → `CP3A.260905.010` | 302 | 20 | 85 | 45 | 7 | 3 | 1 | 5 | 29 | 24 |
| `CP41.260701.005` → `CP41.260731.005.B1` | 589 | 43 | 172 | 99 | 10 | 19 | 5 | 167 | 1,311 | 56 |
| `CP41.260731.005.B1` → `CP41.260831.007.A3` | 589 | 44 | 172 | 99 | 10 | 12 | 7 | 130 | 1,027 | 54 |
| `DP11.260918.006` → `DP11.261030.003` | 606 | 43 | 144 | 81 | 10 | 14 | 11 | 172 | 1,385 | 90 |

## トラックをまたぐ比較

ここでは、選んだブランチの節目のビルド同士を比べています。並行するベータ版のトラックは期間が重なるので、矢印の向きで比較の基準と比較先を示しています。

| 比較元 → 比較先 | 追加 | 削除 | ファイルの内容 | リンク先 | 種類 | モード／所有者 | 変更のあるパス |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `CP21.260330.008` → `CP31.260423.012.A1` | 14 | 16 | 2,337 | 0 | 0 | 0 | 2,367 |
| `CP2A.260605.012` → `CP3A.260905.010` | 90 | 63 | 2,455 | 0 | 0 | 0 | 2,608 |
| `CP3A.260905.010` → `CP41.260701.005` | 7 | 21 | 2,400 | 0 | 0 | 0 | 2,428 |
| `CP3A.260905.010` → `CP41.260831.007.A3` | 134 | 69 | 2,370 | 0 | 1 | 0 | 2,574 |
| `CP41.260831.007.A3` → `DP11.260918.006` | 32 | 122 | 2,255 | 0 | 0 | 0 | 2,409 |
| `CP41.260831.007.A3` → `DP11.261030.003` | 119 | 158 | 2,417 | 0 | 0 | 0 | 2,694 |
| `CP2A.260605.012` → `DP11.261030.003` | 312 | 259 | 2,382 | 0 | 1 | 0 | 2,954 |

## 主な構造の変化

- **Base の Beta 1 → Beta 3。** `com.android.npumanager.capex` とそのサービスの事前最適化ファイル、`ContactsPicker.apk`、`TelecomShim.apk`、`aisealhostservice` の実行ファイルと init ファイルが追加されました。単独の `framework-network-security-config.jar`、`framework-telecom.jar`、`MediaProviderLegacy.apk`、`Telecom.apk`、`TelecomUi.apk` が削除されました。イメージには、`com.android.telephonycore` 用のテレコムのサービスの事前最適化ファイルが加わりました。29.0 と 30.0 の SELinux の互換マッピングのいくつかがなくなりました。どちらのライブラリのディレクトリでも、同梱の protobuf のファイル名の末尾が 6.33.2 から 6.33.5 に変わりました。
- **Base の Beta 3 → Beta 4。** `aoad`、`hidservice`、`bpftool`、`mediacodeclist_generator` が追加されました。Beta 3 のイメージでは `/system/bin/wificond` が通常のファイルからシンボリックリンクに変わり、`/system/etc/init/wificond.rc` がなくなっていました。Beta 4 では、実行ファイルと init ファイルが `/system/system_ext/` の下に追加されました。Base の安定版のイメージは Beta 4 のパスの構成をそのまま引き継ぎ、564 個の通常のファイルのダイジェストが変わりました。
- **QPR1 の Beta 2 → Beta 4。** Beta 3 で、`lib` と `lib64` に同梱の `android.frameworks.stats-V2-ndk.so` が `android.frameworks.stats-V3-ndk.so` に置き換わりました。Beta 4 で `tracing_descriptors.gz` と `android.server.display.flags-aconfig-cc.so` が追加されました。
- **QPR1 の Beta 4 → Beta 6。** このビルドで正式な SDK 37.1 になり、プレビュー SDK の機能の XML が削除されました。`omapi` とその init・VINTF のファイル、`zygote_cli`、`zygote_next64.rc`、`preinstalled-packages-merged-system.xml` が追加されました。`zygote_next.rc` と、個別のプリインストールの XML ファイルのいくつかがなくなりました。組み込みの CA 証明書のファイルの構成も変わりました。
- **QPR1 の Beta 6 → Beta 8 → 安定版。** Beta 7 でネイティブの AOA のライブラリが追加されました。Beta 8 は Beta 7 のパスの構成をそのまま引き継ぎました。安定版のイメージでは、Beta 8 と比べて `VirtualDeviceManager.apk`、`com.android.extensions.computercontrol.jar` と、そのシステム拡張の権限の XML が追加されました。
- **QPR2 の Beta 1 → Beta 3。** `cpustatsd` とその init・BPF のファイル、`profcollectd` と `profcollectctl`、OpenXR のランタイムの設定、BoringSSL のセルフテストが追加されました。どちらのライブラリのディレクトリでも、オーディオ、グラフィックスコンポーザー、TV 入力の NDK インターフェースのファイル名が新しい版に変わりました。
- **QPR2 の Beta 3 → Beta 6.1。** `memory-limiter-config.xml` と、5 つの `kernelstats` の BPF ファイルが追加されました。単独の `appwidget.jar` と、プレビュー SDK の機能の XML が削除されました。64 ビットの KeyMint と Keystore 2 の NDK ライブラリのファイル名が、それぞれ V5 から V6、V6 から V7 に変わりました。
- **QPR2 の Beta 6.1 → QPR3 の Beta 1（トラックをまたぐ比較）。** QPR3 のビルドでは、`framework-files-platform.jar`、`dexpreopt_config.json`、仮想化ターミナル（Virtualization Terminal）の既定の権限の XML が加わっています。
- **QPR3 の Beta 1 → Beta 4。** 単独の `service-telephony.jar` とそれに対応する権限の XML、`SystemUI-ScreenRecordingMarkup.apk`、`VirtualDeviceManager.apk`、オーディオのルーティングのルール、BPF のシステム統計のファイル、USB の認証の設定が追加されました。同梱の CPU の統計の init のパスが `cpustats.rc` から `cpustatsd.rc` に変わり、OpenXR のランタイムの設定と、BoringSSL のセルフテストのバイナリ 2 つが削除されました。どちらのライブラリのディレクトリでも、protobuf のファイル名の末尾が 7.35.1 から 7.36.2 に変わりました。

## フレームワークと ADB の成果物の識別

以下の値は SHA‑256 の先頭 12 文字です。示している ADB のコンテナはすべて `com.android.adbd.capex` で、`ApexManifest.name` は `com.android.adbd` です。最後の列の整数は、外側のコンテナの `apex_manifest.pb` から読み取った `ApexManifest.version` です。マニフェストのバージョンが同じままでも、コンテナのダイジェストが変わることがあります。[APEX のファイル形式](https://source.android.com/docs/core/ota/apex) · [AOSP のマニフェストのスキーマ](https://android.googlesource.com/platform/system/apex/+/refs/heads/main/proto/apex_manifest.proto)

| ビルド ID | `framework.jar` | `services.jar` | `framework-res.apk` | `SettingsProvider.apk` | `com.android.adbd.capex` | ADB の APEX のバージョン |
| --- | --- | --- | --- | --- | --- | --- |
| `CP21.260116.011.B1` | `c2dea2fd1fe0` | `610a8726fa21` | `91abd52297a4` | `09d3669e19d3` | `a5583bb149fa` | 370399999 |
| `CP21.260306.017` | `a3e6c68e4511` | `78ddb810c646` | `9b85c8bf04d3` | `71bd3d9f999e` | `37123e68f5e9` | 370399999 |
| `CP21.260330.008` | `093096ef9f9a` | `6892dec0acac` | `225dcc9454ba` | `4f41890767ce` | `b76fc2e20518` | 370399999 |
| `CP2A.260605.012` | `55f235f3b4e8` | `b7bb8885f3c9` | `297b1f5c3c4e` | `2d9dbdc746db` | `f02260c0d975` | 370399999 |
| `CP31.260423.012.A1` | `d41c0d68465f` | `eceadacb020d` | `9f1fddfdd80a` | `a28bc43a5308` | `cddd4a07a2cd` | 371899999 |
| `CP31.260508.005` | `6fc55417ab51` | `3d73c1564a97` | `3d30a09873e2` | `75c2ab0c996a` | `d10f509d917f` | 371899999 |
| `CP31.260522.006` | `1452cc27e031` | `3efc823906ca` | `6e8827749657` | `b3af8143f0cc` | `9688657cb779` | 371899999 |
| `CP31.260618.005` | `951cae28da14` | `28e655cdc304` | `ab90ef56294c` | `d68dc6512ee5` | `a7c34f7a73e7` | 371899999 |
| `CP31.260623.005` | `6474e6dacfdc` | `86485fab5e07` | `2389bc0c1b84` | `ed06e59724c8` | `e85b3b7d68c1` | 371899999 |
| `CP31.260623.010` | `6cb2acc07c44` | `373b7cd77fda` | `883028f652cd` | `ed06e59724c8` | `b659f9417066` | 371899999 |
| `CP3A.260905.010` | `bc8a175a95dc` | `bc5d11f4f09e` | `07e8eef9f777` | `bc35c693c4fb` | `b659f9417066` | 371899999 |
| `CP41.260701.005` | `c17f7773c411` | `49d031ba0799` | `6e710a4570f1` | `a188b6c7a0a3` | `0d604f903d05` | 372899999 |
| `CP41.260731.005.B1` | `4f3801f7d2fb` | `48f9b5a4faf6` | `eb86ec2779b5` | `6702316a3121` | `625c9f0be9ca` | 372899999 |
| `CP41.260831.007.A3` | `3e0f1bf7589e` | `8b9e2e6801f5` | `39eccae4db71` | `fe049c283d95` | `3d5b8c86b9ea` | 372899999 |
| `DP11.260918.006` | `9f7f0b8a4266` | `b2ecb4f4eedd` | `d35a40a8555a` | `35c6706fd9f3` | `2038bb950124` | 374399999 |
| `DP11.261030.003` | `5baa9d61fb89` | `060b7416c209` | `af712962b8a0` | `6b65a850fedf` | `ff8191e44d70` | 374399999 |

ADB の APEX のバージョンは、調べた各トラックの中では変わりません。QPR1 の Beta 8 と QPR1 の安定版の `com.android.adbd.capex` は、バイト単位で同じです。QPR1 の Beta 7 と Beta 8 の `SettingsProvider.apk` も、バイト単位で同じです。`framework.jar` と `services.jar` は、16 個のイメージのすべてで異なるダイジェストです。

## 非公開 API の互換性

### 非公開のパッケージ API と権限 API

`IPermissionManager`（15、16、17 で共通）:

```
int  checkPermission(String packageName, String permissionName, String persistentDeviceId, int userId)
void grantRuntimePermission(String packageName, String permissionName, String persistentDeviceId, int userId)
void revokeRuntimePermission(String packageName, String permissionName, String persistentDeviceId, int userId, String reason)
int  checkUidPermission(int uid, String permissionName, int deviceId)
```

重要な点が 2 つあり、どちらも間違えやすいものです。

1. **パッケージ名が先で、権限名が後です。** 逆に渡しても、目立つ失敗にはなりません。どちらの引数も `String` なので呼び出しは成功し、`PERMISSION_DENIED` が返ります。その結果、付与されている権限が拒否と報告され、プログラムの誤りではなく権限の問題のように見えてしまいます。
2. **ここでのデバイス ID は `String` で、このデバイスを表す値は `"default:0"` です。** これは `android.permission.PermissionManager` の `getPersistentDeviceId(0)` が返す値で、`"default"` ではありません。一方で、*同じ*インターフェースのほかのメソッド（`shouldShowRequestPermissionRationale`、`isPermissionRevokedByPolicy`、`getPermissionRequestState`）は今も `int deviceId` を受け取ります。そのため、インターフェース全体に通用する決め打ちの形はありません。

`IPackageManager`:

```
PackageInfo     getPackageInfo(String, long, int)         17 では変更なし。フラグの幅の注意を参照
ApplicationInfo getApplicationInfo(String, long, int)     17 では変更なし。フラグの幅の注意を参照
                getInstalledPackages(long, int)           17 の Beta 3 までに ParceledListSlice -> PackageInfoList
                getInstalledApplications(long, int)       変更なし
```

`getInstalledPackages` は、調べた Android 17 の Beta 1（`ParceledListSlice`）と Beta 3（`PackageInfoList`）の間で**戻り値の型**が変わりました。JVM のメソッドディスクリプタには戻り値の型が含まれるため、ディスクリプタを完全に指定すると解決できなくなります。`InstalledPackagesCompat` は、1 つの決め打ちのディスクリプタに頼らず、メソッドを名前と引数の型で解決し、どちらの形も `getList()` でそろえます。`getPackageInfo` と `getApplicationInfo` は Android 17 では変わって*いません*が、古いリリースまで含めると同じ形ではありません。

### API 33 でのフラグの幅の変更

Android 13（API 33）で `PackageInfoFlags` と `ApplicationInfoFlags` が導入され、両メソッドの非公開のフラグ引数が `int` から `long` に広がりました。

```
API 33+    PackageInfo     getPackageInfo(String, long, int)
API <= 32  PackageInfo     getPackageInfo(String, int, int)
API 33+    ApplicationInfo getApplicationInfo(String, long, int)
API <= 32  ApplicationInfo getApplicationInfo(String, int, int)
```

`Android17Compat` は、`getPackageInfo`／`getApplicationInfo` を `Class` が完全に一致するかどうかで解決します。`InstalledPackagesCompat` は、`getInstalledPackages` を名前と引数の型で解決します。候補が `(String, long, int)` だけだと、API 33 以降には一致しますが、Android 12L 以前では何も見つかりません。この失敗の影響はその場だけでは済みません。そのような端末では `getApplicationInfo` が `null` を返し、`ShizukuService` はマネージャーのパッケージを解決できずに `MANAGER_APP_NOT_FOUND`（50）で終了します。スターターは終了コード 50 を「マネージャーがアンインストールされた」と解釈してサーバーの再起動をやめ、最終的に画面にはサービスが初期化されなかったと表示されます。

そこで、両メソッドには候補を 2 つ持たせています。

- 1 つ目は `(String, long, int)`。API 33 以降では今の形をそのまま使い、値の切り詰めは起きません。
- 2 つ目は `(String, int, int)` で、`flags.toInt()` を渡します。Android 12L 以前のためのものです。

`int` の候補が選ばれるのは、`long` の形がリフレクションで合わないと判定された後だけです。そのため、両方の形に対応している端末が誤って古い経路を通ることはありません。互換レイヤーが渡すフラグの値は 32 ビットに収まるもの（`0` と権限のビット）だけなので、これらの呼び出しでは `toInt()` で情報は失われません。64 ビットのフラグ値の上位 32 ビットが必要な API には、この代替の候補を使い回さないでください。

この変更は Android 17 に限ったものではありません。`android15-release` の時点で、すでに 4 引数の権限メソッドのシグネチャになっています。また、上のフラグの幅の違いは 15、16、17 のどのリリースでもなく、API 33 で生じたものです。

## Android17Compat がしていること

- 非公開のインターフェースを `ServiceManager` と `Class.forName` で解決し、プラットフォームが実際に公開しているメソッドに対して、引数の形の候補を順に試します。
- 引数の型が**完全に**一致することを条件にし、すでに試した候補と同じ形の候補は試しません。同じ引数の型に当てはまる 2 つの引数リストは、別の候補にはなりません。リフレクションでは区別できないため、それを別の候補として扱うと、誤った順序が黙って通ってしまいます。
- `IllegalArgumentException` は「この形はこのメソッドに合わない」と解釈して次の候補を試します。`InvocationTargetException` はプラットフォームが応答した結果と解釈し、推測の誤りとして再試行はしません。
- 解決したメソッドを、うまくいった形と一緒にキャッシュします。そのため推測は 1 回で済みます。どの候補も合わなかった場合は、応答に見える拒否を返すのではなく、サーバーのログで報告します。
- `grantRuntimePermission` と `revokeRuntimePermission` は、プラットフォームに届いたかどうかを返します。そのため、権限の付与が知らないうちに失われることはありません。

## 既知の制限

- 対応しているのは 15、16、17 の形です。15 より前の形も、引数の数で区別できる場合は古い候補として残していますが、対象ではありません。
- このレイヤーは Android 17 の SDK でコンパイルできることを確認し、プラットフォームのソースと照らし合わせてレビューしています。

## ADB の設定と Discussion #19

## Discussion での主張

| 主張 | 根拠と範囲 |
| --- | --- |
| 2 つの Shizuku のフォークで、ロック解除前のワイヤレスでの起動が改善した。 | 最初の投稿は、この成果を BombPerry と Dimlos によるものとし、少数の端末での結果を報告しています。ビルド ID、所要時間、比較の基準は示されていません。[最初の投稿](https://github.com/kerneldroid/Nightzuku/discussions/19) |
| 上流の Nightzuku は `d03716d3` で `connectedDevice` の Direct Boot のサービスを追加した。 | 公開されたコミットは `DirectBootStartService` を追加し、`LOCKED_BOOT_COMPLETED` から呼び出しています。固定の TCP ポートとワイヤレス ADB に対応し、ネットワークの準備を待つ間に ADB の鍵を用意し、API 30〜36 では設定のリセットを監視し、`BOOT_COMPLETED` と連携します。起動のテストでは、サービスの呼び出しと引き継ぎを確かめています。[コミット](https://github.com/kerneldroid/Nightzuku/commit/d03716d3f6f1b0666efa297e4a759261a7d04440) |
| 同じコミットで、検出と保存のしくみが変わった。 | このパッチは `AdbPortScanner` と、デバイス暗号化ストレージに置く `AdbPortHistory` を追加しています。起動時と手動の検出では、mDNS とあわせて新しいエンドポイントの検出を使います。`ShizukuApplication` と `NightDogClient` には、初期化と Binder の扱いの前後に、ロック解除の状態の確認が加わっています。これらはアプリ側の変更です。[コミット](https://github.com/kerneldroid/Nightzuku/commit/d03716d3f6f1b0666efa297e4a759261a7d04440) |
| Android 17 は、通常のアプリに対して両方の ADB の設定を `0` に伏せる。 | 下のイメージごとの表では、USB とワイヤレスのキーを分けています。`adb_enabled` は USB デバッグを表し、ワイヤレスの `adbd` が動いていても正当に `0` になりうるので、`0` と表示されたときは、接続の種類と呼び出し元の状況もあわせて見る必要があります。[メンテナーのコメント](https://github.com/kerneldroid/Nightzuku/discussions/19#discussioncomment-19923613)、[Settings.Global の API リファレンス](https://developer.android.com/reference/android/provider/Settings.Global#ADB_ENABLED) |
| メンテナーの主張: `Settings.Global` の書き込みに必要な権限が、`WRITE_SECURE_SETTINGS` から `MANAGE_DEBUGGING` に変わった。 | この主張は、調べた 16 個のプロバイダの実装では裏付けられません。どれも `WRITE_SECURE_SETTINGS` を確認しており、`MANAGE_DEBUGGING` を確認するのは、別の特権の経路である `AdbService` の Binder です。Dimlos も、Pixel 10 Pro で `WRITE_SECURE_SETTINGS` だけで書き込みが成功したと報告しています。これらの観察は、調べたイメージとその端末に限られます。[メンテナーのコメント](https://github.com/kerneldroid/Nightzuku/discussions/19#discussioncomment-19923613)、[Pixel での報告](https://github.com/kerneldroid/Nightzuku/discussions/19#discussioncomment-19941515) |
| ADB Wi-Fi 2.0 は、信頼済みのネットワークでワイヤレスデバッグを有効にし直す。 | Google は、ユーザーが許可したネットワークで自動的に有効にし直すことを説明しています。ネットワークの監視と、信頼済みのネットワークを扱う処理がイメージにあることは、実際に搭載された経路を見分ける手がかりになります。初回のロック解除の前にその経路に到達するかどうかは、端末、ネットワークの状態、保存された信頼、プラットフォームの設定によります。[ADB Wi-Fi 2.0 の発表](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0) |
| 拒否された `startForegroundService()` の呼び出しを捕まえることで、起動時のレシーバーを守れる。 | 公開されたコミットは、サービスの開始の失敗を捕まえて、代わりの経路を用意しています。Android は、起動時のブロードキャストの例外、フォアグラウンドサービスの種類のルール、`ForegroundServiceStartNotAllowedException` を文書にしています。Discussion には、影響を受けた OEM のフィンガープリントや例外のトレースは示されていません。[コミット](https://github.com/kerneldroid/Nightzuku/commit/d03716d3f6f1b0666efa297e4a759261a7d04440)、[フォアグラウンドサービスの制限](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start) |
| Android 17 の Pixel 10 Pro で、`WRITE_SECURE_SETTINGS` だけで `adb_wifi_enabled` の読み書きができた。 | Dimlos は、端末のビルドを `google/blazer/blazer:17/CP3A.261005.005/16271449:user/release-keys`（セキュリティパッチ 2026-10-05、Android 17 の安定版で、ベータ版や GSI ではない）としています。アプリは `MANAGE_DEBUGGING` を持っていなかったとのことです。1 台の端末での実行時の根拠です。[フィンガープリントを含む続報](https://github.com/kerneldroid/Nightzuku/discussions/19#discussioncomment-19941515) |
| Pixel は `adb_enabled` に `0` を返した。その後のスキャンの順序についての続報では、今の順序で 11 回中 10 回が最初の試行で起動し、ロックされた状態での起動の 1 回は 5 回の試行がすべて失敗したと報告している。 | それより前の報告では、ワイヤレスの設定を書き込んでから 0.3〜0.8 秒後にポートが見つかり、ロックされた状態での起動 7 回のすべてが最初の試行で成功したと記録しています。続報は、権限を付与した状態でのロックされた起動を 25 回としていますが、その合計と、今のスキャンの順序での 11 回との関係は説明していません。これらは、特定された Pixel の安定版のビルドで本人が報告した実行時の結果で、GSI の結果ではありません。`adb_enabled=0` だけでは、値が伏せられているのか USB デバッグがオフなのかを区別できません。[最初の報告](https://github.com/kerneldroid/Nightzuku/discussions/19#discussioncomment-19927161)、[続報](https://github.com/kerneldroid/Nightzuku/discussions/19#discussioncomment-19941515) |

## Yozuku のコードのスナップショット

アプリの起動時の処理を `d03716d3` の実装と比べるために、リビジョン `5668e79` を使いました。`5668e79` では、`BootCompleteReceiver` が起動時の 2 つのブロードキャストの両方を受け取るように登録しています。`LaunchMethod.ADB` の場合、レシーバーは `BOOT_COMPLETED` を待ってから `JobScheduler` のジョブを登録します。同じ処理をくり返さないように、起動回数と既存の Shizuku の Binder を確認します。したがって、このリビジョンでの ADB による起動時の起動は、最初のロック解除の後に予約されます。[Direct Boot のガイド](https://developer.android.com/privacy-and-security/direct-boot)

ジョブは固定の TCP を別に扱います。SDK 37 でのワイヤレスの流れは、`AdbSettings.prepareWirelessAdbForBoot()` によって検出に任せ、`AdbMdns` でローカル ネットワークの権限を確認します。アプリのターゲット SDK は 37 です。権限がないと検出の前にワイヤレスの流れが止まることがあり、待ち受けが使える場合でも、ペア設定、認証、スターターの実行、Binder の受け渡しで失敗することがあります。テストの記録では、最初に失敗した段階を特定してください。[起動時のジョブ](https://github.com/kerneldroid/Nightzuku/blob/5668e79acc841c5446e3deaa1c57f2b65e67c5bf/manager/src/main/java/moe/shizuku/manager/receiver/AdbBootStartScheduler.kt)、[AdbSettings](https://github.com/kerneldroid/Nightzuku/blob/5668e79acc841c5446e3deaa1c57f2b65e67c5bf/manager/src/main/java/moe/shizuku/manager/adb/AdbSettings.kt)、[AdbMdns](https://github.com/kerneldroid/Nightzuku/blob/5668e79acc841c5446e3deaa1c57f2b65e67c5bf/manager/src/main/java/moe/shizuku/manager/adb/AdbMdns.kt)、[ローカル ネットワークの権限](https://developer.android.com/privacy-and-security/local-network-permission)

アプリは `Build.VERSION.SDK_INT` で処理を分けています。Beta 1 の GSI は SDK 36.1 を報告するので、古い分岐を選びます。Beta 3 は SDK 37.0 を報告するので、ADB のキーに秘匿のメタデータがないにもかかわらず、検出を先に行う分岐を選びます。ほかの SDK 37 のイメージも、コンパイルされた秘匿のポリシーにかかわらず同じ分岐になります。[AdbSettings](https://github.com/kerneldroid/Nightzuku/blob/5668e79acc841c5446e3deaa1c57f2b65e67c5bf/manager/src/main/java/moe/shizuku/manager/adb/AdbSettings.kt)

## イメージの比較

比較では、`Settings.Global` のフィールドのメタデータと、それに対応するフレームワークまたはプロバイダの読み取りの経路をたどり、その後でプロバイダの変更の経路と ADB サービスの経路を確認しました。フレームワークのメタデータだけでは、キーの実際の権限や実行時の値を確定できないため、正確な APK や JAR が重要です。

| ビルド ID | リリース | 完全な SDK | `0` への秘匿を宣言しているフィールド | 通常のアプリの読み取りに対するコンパイルされた秘匿 |
| --- | --- | --- | --- | --- |
| `CP21.260116.011.B1` | Android 17 Beta 1 | 36.1 | なし | どちらの ADB のキーも置き換えなし |
| `CP21.260306.017` | Android 17 Beta 3 | 37.0 | なし | どちらの ADB のキーも置き換えなし |
| `CP21.260330.008` | Android 17 Beta 4 | 37.0 | USB | フレームワークとプロバイダのスイッチがオフ |
| `CP2A.260605.012` | Android 17 安定版 | 37.0 | USB | フレームワークとプロバイダのスイッチがオフ |
| `CP31.260423.012.A1` | QPR1 Beta 2 | 37.0 | USB | プロバイダのスイッチがオフ |
| `CP31.260508.005` | QPR1 Beta 3 | 37.0 | USB | プロバイダのスイッチがオフ |
| `CP31.260522.006` | QPR1 Beta 4 | 37.0 | USB | プロバイダのスイッチがオフ |
| `CP31.260618.005` | QPR1 Beta 6 | 37.1 | USB | プロバイダは保存された値を返す |
| `CP31.260623.005` | QPR1 Beta 7 | 37.1 | USB | プロバイダは保存された値を返す |
| `CP31.260623.010` | QPR1 Beta 8 | 37.1 | USB | プロバイダは保存された値を返す |
| `CP3A.260905.010` | QPR1 安定版 | 37.1 | USB | 保存された行に対して USB の置き換えが有効 |
| `CP41.260701.005` | QPR2 Beta 1 | 37.1 | USB | プロバイダは保存された値を返す |
| `CP41.260731.005.B1` | QPR2 Beta 3 | 37.1 | USB | プロバイダは保存された値を返す |
| `CP41.260831.007.A3` | QPR2 Beta 6.1 | 37.2 | USB と Wi-Fi | プロバイダは保存された値を返す |
| `DP11.260918.006` | QPR3 Beta 1 | 37.2 | USB と Wi-Fi | 保存された行に対して両方の置き換えが有効 |
| `DP11.261030.003` | QPR3 Beta 4 | 37.2 | USB と Wi-Fi | 名前を指定した読み取りで、行がない場合も含めて両方の置き換えが有効 |

- **読み取りの動作。** USB は `adb_enabled`、Wi-Fi は `adb_wifi_enabled` です。`adb_allowed_connection_time` には、16 のイメージのどれにも秘匿の値がありません。有効なプロバイダの経路は呼び出し元を確認し、対象のキーには設定された `0` を返します。QPR3 Beta 4 は要求された名前を `SettingsProvider.getEffectiveValue` に渡すので、保存された行がない名前の読み取りにも置き換えを適用できます。また、呼び出し元の確認で SDK サンドボックスの呼び出し元も扱います。それより前の有効な実装は、行がない場合は null を返します。数値を取得するメソッドは、null を受け取ると、それとは別に、渡された既定値を返すことがあります。
- **書き込みの動作。** 16 の `SettingsProvider.apk` のビルドはすべて、通常の単一キーのグローバル設定の変更の経路で `WRITE_SECURE_SETTINGS` を確認します。この経路は `MANAGE_DEBUGGING` を確認しません。16 の `services.jar` のビルドはすべて、`getAdbWirelessPort()` やペア設定の管理など、特権の `AdbService` の Binder 呼び出しで `MANAGE_DEBUGGING` を確認します。16 の `framework-res.apk` のマニフェストはすべて、`MANAGE_DEBUGGING` を `signature|privileged` として宣言しています。プロバイダの権限、保存された値、読み取りの応答、デーモンの応答は、それぞれ別の観測です。
- **信頼できる Wi-Fi。** 16 のすべてに、`com.android.adbd.capex`、`AdbWifiNetworkMonitor`、`AdbDebuggingManager$AdbDebuggingHandler` の信頼できるネットワークの確認が含まれています。これらは、信頼できる接続を管理するプラットフォームの経路があることを裏づけます。GSI のシステムイメージの比較からは、デバイス固有のネットワークの状態、実際に有効なベンダーのポリシー、最初のロック解除の時点で使えるかどうかのタイミングはわかりません。[ADB Wi-Fi 2.0 の発表](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0)
- **フォアグラウンドサービス。** 16 のすべてが `FOREGROUND_SERVICE_CONNECTED_DEVICE` を宣言し、`ActiveServices.shouldAllowBootCompletedStart` の起動時の許可リストの確認を残しています。以前のサンプルは、対応する拒否の例外をその場で投げます。QPR3 Beta 4 は拒否の処理を `enforceBootCompletedStartAllowed` に移しています。Google は `connectedDevice` のサービスタイプの前提条件を文書にしています。公開されている Yozuku のサービスが起動するか、例外を投げるか、ロック解除後の起動に引き継ぐかは、アプリ、デバイス、起動時の状態によって異なります。[フォアグラウンドサービスのタイプ](https://developer.android.com/develop/background-work/services/fgs/service-types#connected-device)

QPR1 安定版の GSI は、静的な分かれ方が Pixel の報告に最も近いものです。保存された USB の設定を隠しながら、ワイヤレスの設定は通常のプロバイダの読み取りで返すことがあります。報告された Pixel のフィンガープリントは Android 17 の安定版のビルドを示していますが、GSI と Pixel の動作が同じになるわけではありません。Pixel のポリシー、ベンダーのパーティション、アプリのビルド、ログは提供されていません。調べた 2 つの QPR3 のイメージでは、`adb_wifi_enabled` の結果が `0` であることをデーモンが無効になっている証拠とみなす通常のアプリは、動いているワイヤレスの待ち受けを誤って判定することがあります。報告された検出の結果を確かめるには、デバイスのトレースが必要です。

## まだ必要な実行時の証拠

- デバイス、完全なビルドのフィンガープリント、セキュリティパッチ、Shizuku またはフォークのコミット、呼び出し元の識別情報、ターゲット SDK、付与された権限、ペア設定済みのネットワークと信頼できるネットワークの状態を記録してください。最初のロック解除と、最初のロック解除の後に再びロックされた状態は、別の状態として扱ってください。[Direct Boot のガイド](https://developer.android.com/privacy-and-security/direct-boot)
- 2 つの設定をそれぞれ別に観測し、返された値、呼び出し元が渡したフォールバック、例外を区別してください。USB デバッグの状態は、ワイヤレスの待ち受けの状態とは別に記録してください。Pixel の報告と比べる場合は、権限の前提条件をそろえてください。[Settings.Global の API リファレンス](https://developer.android.com/reference/android/provider/Settings.Global)
- アプリの起動時のコールバック、Wi-Fi の準備完了、待ち受けと mDNS が使えるようになる時点、認証された接続、スターターの結果、Binder が使えるようになる時点、最初のロック解除の時刻を計測してください。コールドブートのくり返しと、関係するサービスの起動やストレージへのアクセスの例外も含めてください。これにより、上記の Pixel の安定版のフィンガープリントで報告されたタイミング、最初の試行での成功率、OEM の動作を検証できます。[Pixel の追加報告](https://github.com/kerneldroid/Nightzuku/discussions/19#discussioncomment-19941515)、[フォアグラウンドサービスの制限](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start)

## Yozuku の起動時の動作: 別々のコードのリビジョン

報告は 2 つのコードのスナップショットを説明しており、1 つのリビジョンの中で矛盾した動作があるわけではありません。

- **リビジョン `5668e79`:** `BootCompleteReceiver` が `BOOT_COMPLETED` を待ち、ADB の `JobScheduler` の経路を予約します。これはロック解除後の予約です。API 37 では、ワイヤレスの経路は mDNS による検出に任せ、`ACCESS_LOCAL_NETWORK` を確認します。
- **コミット `d03716d3`:** 議論されている変更は、`LOCKED_BOOT_COMPLETED` から起動する `connectedDevice` の Direct Boot のサービスを追加し、通常の起動の経路との調整とフォールバックの動作を加えます。これはコードの変更であり、特定の GSI やデバイスでそれが正しく起動することの証明ではありません。

ビルドごとのイメージの分析で確定できるのは、フレームワークやプロバイダのコードと権限です。アプリの実行時の順序、OEM のポリシー、最初のロック解除のタイミング、Wi-Fi の状態、接続が Yozuku の Binder まで届くかどうかは確定できません。デバイスの報告には、上記の実行時のチェックリストを使ってください。

### リビジョン `5668e79` の起動の流れ（ロック解除後）

- **`BootCompleteReceiver` + `AdbBootStartScheduler`（`JobScheduler`）:**
  `LaunchMethod.ADB` の場合、`BootCompleteReceiver` は `LOCKED_BOOT_COMPLETED` を無視し、
  指数バックオフ付きの永続化された `JobInfo`（`JOB_ID_ADB_BOOT_START = 4210`）をすぐに予約します。
  ADB の TCP ポートが設定されていない場合は、Wi-Fi のトランスポートの制約を付けます。
  TCP ポートが設定されている場合、ジョブにネットワークの制約は付きません。
  これにより、Wi-Fi の接続との競合と、10 秒の
  `goAsync()` の ANR の上限がなくなります。
- **強化された `AdbMdns`:**
  API 34 以上では `NsdManager.registerServiceInfoCallback()` を使い（非推奨の
  `resolveService()` を避ける）、API 30～33 では従来の `resolveService()` の呼び出しを直列化して
  `FAILURE_ALREADY_ACTIVE` を防ぎ、検出の間は `WifiManager.MulticastLock` を取得し、
  API 37 以上では `ACCESS_LOCAL_NETWORK` を確認します。
- **ネイティブの ADB Wi-Fi 2.0 によるゼロタッチ（Android 17 以上）:**
  Android 17 の ADB Wi-Fi 2.0 は、デバイスが信頼できる Wi-Fi ネットワークに接続すると、
  ワイヤレスデバッグを自動的に有効に戻します
  （[Android Developers Blog](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0)）。
  `AdbSettings.prepareWirelessAdbForBoot()` は API 37 以上で `REDACTION_DEFER_TO_MDNS` を返すので、
  `AdbBootStartJobService` は `Settings.Global` を読み書きせずに、そのまま mDNS による検出に進みます。
  サーバーが動いている間（`UID 2000`）、
  `NightDogClient` は `AdbSettings.preProvisionForAutostart()` を呼び出して
  `adb_allowed_connection_time = 0` を保存し、ペア設定済みのキーが 7 日後に期限切れにならないようにします。
- **先送りにした補助のプロトタイプ（`.future/` に保管。`r67` では無効で、出荷されない）:**
  - 外部の LAN の mDNS スターター（`.future/nightzuku-lan-starter`）、Device Owner の
    ブリッジのプロトタイプ（`.future/device-owner/`）、ループバックの制限についての調査メモ
    （`.future/adb-loopback-restriction-memo.md`。日本語版は
    [`.future/adb-loopback-restriction-memo.ja.md`](../../.future/adb-loopback-restriction-memo.ja.md)）は、
    通常のビルドと CI の対象から外されています。
  - 現在のリリースに残っているのは、表に出ない最小限の、以前の版からの回復用の仕組み
    （`DeviceAdminRecovery` + `NightzukuDeviceAdminReceiver`）だけです。これにより、`r66` で
    設定済みのデバイスは安全に更新でき、**設定 → セキュリティ** で権限の取り消しや所有権の移管ができます。
    それ以外のデバイスでは、レシーバーは実行時に無効になり、有効にするための画面もありません。

> 注: この節は、`d03716d3` より前のリビジョン `5668e79` の流れです。このフォークが取り込んだ r64 のコードには `d03716d3` が含まれていて、ADB で起動する設定のときは、`BootCompleteReceiver` が `LOCKED_BOOT_COMPLETED` を受け取ると `DirectBootStartService` を開始し、`BOOT_COMPLETED` ではその処理を引き継ぐか確認します（`BootCompleteReceiver.kt`）。ロック解除前の起動が実際に成功するかは、端末で確認していません。

## 参考資料

- [Android 17 のリリースノート](https://developer.android.com/about/versions/17/release-notes)
- [Android 17 QPR1 のリリースノート](https://developer.android.com/about/versions/17/qpr1/release-notes)
- [Android 17 QPR2 のリリースノート](https://developer.android.com/about/versions/17/qpr2/release-notes)
- [Android 17 QPR3 のリリースノート](https://developer.android.com/about/versions/17/qpr3/release-notes)
- [Google の GSI のリリース](https://developer.android.com/topic/generic-system-image/releases)
- [Nightzuku の Discussion #19](https://github.com/kerneldroid/Nightzuku/discussions/19)
- [Direct Boot のガイド](https://developer.android.com/privacy-and-security/direct-boot)

## ベータ版に固有の失敗で記録する証拠

完全なビルドのフィンガープリント、セキュリティパッチ、デバイスのモデル、アプリのバージョンとターゲット SDK、Android のユーザーやプロファイル、ローカル ネットワークの権限の状態、最初のロック解除の状態を記録してください。失敗がサービスの予約、検出、ペア設定、接続、サーバーのプロセス、マネージャーへの Binder の受け渡しのどこで起きたかを記録してください。非公開 API のエラーの場合は、例外と完全な記述子を含めてください。ワイヤレスの失敗の場合は、USB と Wi-Fi の設定の読み取りを別々に記録し、`adbd` を別の方法で観測したかどうか、信頼できるネットワークと以前の承認があったかどうかも記録してください。できれば、リリースが一致する成功の結果か、対照の実行結果も残してください。

## 証拠の収集

それぞれの完全なアーカイブは、公開されている SHA-256 と、同梱の `build.prop` のビルド ID で確認しました。生の EXT4 の `system.img` は、1 つずつ読み取り専用で調べました。ファイルの一覧には、ファイルのハッシュ、モード、所有者、シンボリックリンクの参照先を記録しています。対象を絞った DEX の逆アセンブルは、`framework.jar`、`services.jar`、`SettingsProvider.apk`、設定アプリのワイヤレスデバッグの UI を対象にしました。権限の宣言は、バイナリ形式の `framework-res.apk` のマニフェストから取りました。内側の ADB の APEX は別に読みました。分析では、プロセスごとに逆アセンブルのワーカーを 1 つにし、Java のヒープに上限を設けました。

これらの AOSP の GSI に含まれるのは、汎用のシステムパーティションです。Pixel や OEM の動作は、ほかのパーティション、後のモジュールの更新、ポリシーの設定、ユーザーデータにも左右されます。この監査では、対応する ARM64 の環境を起動していません。Pixel の報告は安定版のビルド `CP3A.261005.005` を示しており、この監査のどのベータ版の GSI の結果でもない、独立した実行時の証拠です。[Google の GSI のアーカイブ](https://developer.android.com/topic/generic-system-image/releases) · [DEX の形式](https://source.android.com/docs/core/runtime/dex-format)

## GSI の起動の試み

静的な監査の対象の 16 の ARM64 のイメージは、個別には起動していません。Android Emulator のランチャーは、現在の Android のバージョンでは x86_64 のホスト上の ARM64 の AVD を受け付けません。また、このホストには `/dev/kvm` も接続された Android デバイスもありません。共通のアーキテクチャと実行環境の不一致が、起動しなかった理由です。

使える x86_64 のエミュレーターで実際の GSI を試すため、公式の QPR3 Beta 4 の AOSP x86_64 のアーカイブをダウンロードして確認しました。ZIP は `unzip -t` に合格し、SHA-256 は Google が公開している値と一致しました。この追加のイメージは、16 のイメージの静的な比較には含めていません。

| 試み | 観測 | 結果 |
| --- | --- | --- |
| Emulator 37.2.12 で `-system` に GSI の `system.img` を指定 | ADB は使えるようになったが、ゲストが報告したのは GSI のビルド `DP11.261030.003` ではなく、SDK の標準のイメージのビルド `ro.build.id=CP41.260831.015` だった。 | この起動方法では GSI は読み込まれなかった。 |
| Emulator 37.2.12 で、確認済みの GSI の `system.img` とビルドのプロパティを指すカスタムの `sysdir` に、SDK の x86_64 のカーネル、ramdisk、ベンダーイメージを加えて指定 | エミュレーターのプロセスは約 4 分間動いたが、ADB は `offline` のままで、ゲストのビルド ID を読めなかった。 | GSI の起動の成功は確認できず、プロセスを停止した。 |
| 使い捨ての AVD での fastboot による代替手段 | `adb reboot bootloader` の後、`fastboot devices` にデバイスが表示されなかった。 | エミュレーターの fastboot による書き込みは使えなかった。 |

試した x86_64 のアーカイブは [`aosp_x86_64-exp-DP11.261030.003-16847878-0d205148.zip`](https://dl.google.com/developers/android/cinnamonbun/images/gsi/aosp_x86_64-exp-DP11.261030.003-16847878-0d205148.zip)、SHA-256 は `0d2051481ddb4d63b26d9d00c55b0a3bf1ba20884017938f38593427695c8c04` です。[Google の QPR3 Beta 4 の GSI のリリース](https://developer.android.com/about/versions/17/qpr3/gsi-release-notes)。テスト用の AVD とそのユーザーデータは使い捨てで、実機には変更を加えていません。

## 分析の限界

これらのイメージに含まれるのは、汎用のシステムパーティションです。Pixel や OEM の動作は、boot やベンダーのパーティション、ポリシー、Mainline の更新、ハードウェア、ユーザーデータにも左右されます。Pixel 10 Pro のフィンガープリントとセキュリティパッチは Discussion #19 で報告されていますが、アプリのバージョンと実行時のログは提供されていません。ここでの互換性の結論はすべて、公開されたリリースノートの記述や議論での報告と明記したものを除き、コードとイメージの静的な調査によるものです。
