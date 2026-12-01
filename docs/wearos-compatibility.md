# Wear OS 互換性

**日本語** | [English](wearos-compatibility.en.md)

`:manager` は、実行時に `EnvironmentUtils.isWatch(context)`（`UiModeManager.currentModeType`）で Wear OS かどうかを判定します。マニフェストで `android.hardware.type.watch` は宣言していません。

## 対応するバージョン

| Wear OS | Android | API | 状態 |
| :--- | :--- | :--- | :--- |
| 旧来の Wear OS | 7.1〜14 | 25〜34 | `Android17Compat` の動的な呼び分けで対応 |
| Wear OS 5.1 | 15 | 35 | 対応 |
| Wear OS 6 / 6.1 | 16 | 36 / 36.1 | 対応 |
| Wear OS 7 | 17 | 37 | 対応（エミュレーターで確認済み） |

## UI とテーマ

- **フレームワーク:** `androidx.wear.compose:compose-material3`（`WearShizukuTheme`、`TransformingLazyColumn`、`WearAlertDialog`）。
- **画面:** `WearHomeScreen.kt`、`WearApplicationManagementScreen.kt`、`WearSettingsScreen.kt`、`WearStarterScreen.kt`、`LabFeaturesActivity.kt` のウォッチ用の分岐。
- **テーマ:** API 31 以降はダイナミックカラー（`WearDynamicColorScheme`）。OLED 向けに真っ黒（`#000000`）の背景も選べます。
