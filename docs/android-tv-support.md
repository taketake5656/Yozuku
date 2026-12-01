# Android TV サポート

**日本語** | [English](android-tv-support.en.md)

`EnvironmentUtils.isTV(context)` が true のとき、`:manager` は各 Activity を、スマートフォンのレイアウトを拡大するのではなく、`androidx.tv.material3`（`TvShizukuTheme`）で作った TV 専用の画面に切り替えます。

## 画面の切り替え

| 画面 | スマートフォン | Android TV |
| :--- | :--- | :--- |
| ホーム | `PhoneHomeScreen`（`HomeCards.kt`） | `TVHomeScreen.kt` |
| 許可済みアプリ | `ApplicationManagementActivity` | `TvApplicationManagementScreen.kt` |
| 設定 | `SettingsActivity`（グループに分けたカテゴリ） | `TvSettingsScreen.kt`（十字キーで操作する 2 ペインのレイアウト） |
| 試験運用機能 | `LabFeaturesActivity` | `TvLabMenuScreen.kt` |
| ADB のペア設定と起動 | `PairingGuideScreen`、`StarterActivity` | `TvAdbPairingTutorialScreen.kt`、`TvStarterScreen.kt` |
| シェルの使い方 | `ShellGuideScreen.kt` | `TvShellTutorialScreen.kt` |

## 動作とテーマ

- **操作:** `TvSurface` のコントロール間で十字キーによるフォーカスを明示的に移動します。標準の「戻る」キーの動作と、`TvDialog` のオーバーレイに対応しています。
- **ダイナミックカラー:** Android 12 以降（API 31 以降）で使えます。設定で切り替えられます。
- **黒のナイトテーマ:** 暗い部屋や OLED のディスプレイ向けに、背景のサーフェスを真っ黒（`#000000`）にします。
- **確認した環境:** Android TV 16 で、パッケージ `kerneldroid.nightzuku`（`screenshots/tv/`）。
