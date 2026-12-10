# メモ: デバイス内からの ADB のループバック（`127.0.0.1`）接続が制限される可能性について

**日本語** | [English](adb-loopback-restriction-memo.md)

> **状況:** 上流（Google）で議論されているだけの段階です。2026 年 11 月の時点で、AOSP の方針として決まったものでも、出荷されたコミットでもありません。今後の Android 17/18 の QPR のビルドを調べるときの参考として残しています。

## 背景

- **CVE-2026-0073**（2026 年 5 月に公表、セキュリティパッチレベル `2026-05-01`/`2026-05-05` で修正）: `packages/modules/adb/daemon/auth.cpp` の `adbd_tls_verify_cert()` が、`EVP_PKEY_cmp()` の 0 以外の戻り値（負のエラーを含む）を、鍵が一致したものとして扱っていました。`adbd` は `INADDR_ANY` で待ち受けるため、修正前の Android 14〜16 QPR2 でワイヤレスデバッグを有効にしているデバイスは、ローカルネットワークから操作なしで TLS 認証を回避される状態にありました。
- **[Google IssueTracker #526109803](https://issuetracker.google.com/issues/526109803)**（2026 年 6 月）: `adbd` を特定のインターフェースで待ち受けられるようにすることを求めたものです。Android の ADB のメンテナーが、デバイス内のアプリからの localhost（`127.0.0.1`）の接続を防ぐため、`adbd` を `wlan0` だけで待ち受けるように制限することを提案しました。

## 導入された場合の Yozuku への影響

root を使わないデバイス内での起動（`BootCompleteReceiver`、`DirectBootStartService`、`AdbBootStartJobService`、手動でのワイヤレス ADB）は、`AdbClient` から同じデバイスの `adbd` に接続し直すことで成り立っています。

`adbd`（`packages/modules/adb/daemon/adb_wifi.cpp` の `TlsServer`）がループバックや同じデバイスからのソケットを拒むようになると:
1. `AdbMdns` がポートを見つけても、root を使わないデバイス内からのワイヤレス ADB での起動は失敗します（`ECONNREFUSED`、`EPERM`、`ETIMEDOUT`）。
2. `wlan0` に固定されると、インターフェースを選ぶ仕組みが用意されない限り、VPN や有線 LAN を使う ADB の使い方もできなくなります。

上流の結論として現実的な 2 つの可能性:
- **開発者向けのオプトインのスイッチ:** ループバックの ADB は既定で無効になるが、開発者向けオプションで再び有効にできる（Yozuku はそれを案内する画面を加えるだけで済みます）。
- **`user` ビルドでの完全な削除:** root なしでループバックの ADB に代わる、デバイス内で使える API はありません。

## AOSP を調べるときの確認点

Android 17/18 の新しい QPR や Canary のイメージを調べるときは、次を確認します。
- `packages/modules/adb/daemon/adb_wifi.cpp`（`TlsServer`、`SO_BINDTODEVICE`、`wlan0` への固定、接続相手の IP の絞り込み）
- `packages/modules/adb/daemon/main.cpp`（`setup_mdns`、`service.adb.listen_addrs`）
- `frameworks/base/services/core/java/com/android/server/adb/AdbDebuggingManager.java`（ポリシーのフラグ、開発者向けオプションのスイッチ）
- `system/sepolicy/private/untrusted_app*.te` と、ローカルの `adbd` のポートを対象にした `netd` / eBPF のフィルタ

## ループバックが禁止されても使える、root を使わない方法

1. **LAN 上の外部の機器 / OpenWrt / PC からの mDNS による起動（`.future/nightzuku-lan-starter`）:** ADB Wi-Fi 2.0 が `_adb-tls-connect._tcp` を通知したときに、`wlan0` 経由で（`127.0.0.1` ではなく）接続し、`libshizuku.so` を起動します。今は先送りにしていて、CI ではビルドしていません。
2. **Device Owner のブリッジ（`.future/device-owner/DeviceOwnerBridge.kt`）:** 先送りにした、オフラインで動く `DevicePolicyManager` の層です（通常のビルドには入っていません）。通常のビルドに残っているのは、表に出ない最小限の回復用の仕組み（`DeviceAdminRecovery`）だけで、`r66` で設定済みのデバイスが所有権を安全に取り消したり移管したりできるようにするためのものです。
3. **USB-C の ADB ホスト（ESP32-S3 / 別の Android デバイス）:** `/data/misc/adb/adb_keys` に事前に許可した鍵を置き、`usb-ffs` で接続して、Wi-Fi もループバックも使わずに `libshizuku.so` を起動します。
4. **root（`su`）/ PC につないだ状態（`adb shell`）:** これまでどおりの基本の方法です。

> 注: 3 の USB-C の ADB ホスト（ESP32-S3 など）の機器やファームウェアは、このリポジトリには含まれていません。1 の `nightzuku-lan-starter` と 2 の `DeviceOwnerBridge` は、上流の r67 で `.future/` に移され、ビルドの対象から外されました。

> 注: このメモは上流の r67 で `docs/` から `.future/` に移されました。このフォークでは英語の原文を `adb-loopback-restriction-memo.md`、日本語版を `adb-loopback-restriction-memo.ja.md` として置いています。

## 参考資料

- [Google IssueTracker #526109803](https://issuetracker.google.com/issues/526109803)
- [RunZero — CVE-2026-0073 の分析](https://www.runzero.com/blog/android-debug-bridge/)
- [Android Developers Blog — Wireless Debugging ADB Wi-Fi 2.0](https://android-developers.googleblog.com/2026/09/wireless-debugging-adb-wifi-2.html)
- [Developers Digest — デバイス内の ADB についての分析](https://www.developersdigest.tech/blog/android-restrict-on-device-adb-hn-analysis)
- [Android Authority — デバイス内の ADB の変更の可能性](https://www.androidauthority.com/google-android-on-device-adb-changes-discussion-3691371/)