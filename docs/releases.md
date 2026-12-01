# リリースと確認

**日本語** | [English](releases.en.md)

> [!NOTE]
> 前半は上流（Nightzuku）の公式リリースの説明を訳したものです。このフォーク（Yozuku）のリリースについては、後半の「[Yozuku のリリース](#yozuku-のリリース)」を参照してください。

Nightzuku の公式リリースは、すべて GitHub Actions の CI（`.github/workflows/release.yml`）で自動でビルド・署名・証明（attestation）されます。手元でビルドしたものはありません。

タグを付けたリリースごとに、次のものが公開されます。
- 通常版の APK（`kerneldroid.nightzuku`）
- 別のアプリケーション ID の APK
- 互換スタブの APK
- ビルドの来歴の束（`nightzuku-provenance.sigstore.json`）

上流のリポジトリでは**イミュータブルリリースが有効**です。公開したリリースの Git のタグと添付ファイルは、編集も差し替えもできません。後からの修正は、新しいバージョンのタグで出します。

## ダウンロードした APK を確かめる

GitHub CLI（`gh`）を入れてサインイン（`gh auth login`）し、GitHub のビルドの来歴と照らし合わせて APK を確かめます。

```sh
gh attestation verify ./nightzuku-vX.Y.Z-release.apk \
  --repo kerneldroid/Nightzuku \
  --signer-workflow kerneldroid/Nightzuku/.github/workflows/release.yml
```

リリースのページにある来歴の束を使ってオフラインで確かめるには、`--bundle ./nightzuku-provenance.sigstore.json` を加えます。

イミュータブルリリースとその添付ファイルを直接確かめることもできます。

```sh
gh release verify vX.Y.Z --repo kerneldroid/Nightzuku
gh release verify-asset vX.Y.Z ./nightzuku-vX.Y.Z-release.apk --repo kerneldroid/Nightzuku
```

## Yozuku のリリース

- Yozuku のリリースも、このリポジトリの `.github/workflows/release.yml` でビルド・署名します。公開するのは通常版（`nightzuku-<タグ>-release.apk`）とステルス版（`nightzuku-<タグ>-stealth-<パッケージ ID>.apk`）で、互換スタブはビルドしません。
- ビルドの来歴の証明（attestation）と来歴の束（`nightzuku-provenance.sigstore.json`）は、上流 r65 の取り込み後のリリースから加わります。それより前のリリース（`v13.7.1-ja10` まで）には来歴の証明がありません。
- 来歴を確かめるときは、リポジトリとワークフローをこのフォークのものにします。

  ```sh
  gh attestation verify ./nightzuku-<タグ>-release.apk \
    --repo taketake5656/Yozuku \
    --signer-workflow taketake5656/Yozuku/.github/workflows/release.yml
  ```

- このリポジトリではイミュータブルリリースを有効にしていません（2026-12-02 時点）。そのため `gh release verify` / `gh release verify-asset` は使えません。
- APK の署名は、`apksigner verify --print-certs <APK>` で、証明書の SHA-256 が `94:01:C7:0D:A2:D1:06:5C:20:E7:CD:6C:F3:BF:4A:B0:4A:8F:10:0F:0D:C8:20:22:82:32:82:80:1D:C2:55:CA` であることでも確かめられます。
