# Releases and Verification

[日本語](releases.md) | **English**

> [!NOTE]
> The first part describes official upstream (Nightzuku) releases. For this fork, see [Yozuku releases](#yozuku-releases) below.

All official Nightzuku releases are built, signed, and attested automatically in GitHub Actions CI (`.github/workflows/release.yml`), never locally.

Each tagged release publishes:
- Standard APK (`kerneldroid.nightzuku`)
- Alternate application ID APK
- Compatibility-stub APK
- Build provenance bundle (`nightzuku-provenance.sigstore.json`)

**Immutable releases are enabled** on this repository: once a release is published, its Git tag and attached assets cannot be edited or replaced. Any follow-up fix ships under a new version tag.

## Verify a downloaded APK

Install the GitHub CLI (`gh`) and sign in (`gh auth login`), then verify the APK against GitHub build provenance:

```sh
gh attestation verify ./nightzuku-vX.Y.Z-release.apk \
  --repo kerneldroid/Nightzuku \
  --signer-workflow kerneldroid/Nightzuku/.github/workflows/release.yml
```

To verify offline using the provenance bundle from the release page, add `--bundle ./nightzuku-provenance.sigstore.json`.

You can also verify the immutable release and its asset directly:

```sh
gh release verify vX.Y.Z --repo kerneldroid/Nightzuku
gh release verify-asset vX.Y.Z ./nightzuku-vX.Y.Z-release.apk --repo kerneldroid/Nightzuku
```
## Yozuku releases

- Yozuku releases are also built and signed by this repository's `.github/workflows/release.yml`. They contain the standard APK (`nightzuku-<tag>-release.apk`) and the stealth APK (`nightzuku-<tag>-stealth-<application ID>.apk`); the compatibility stub is not built.
- Build provenance attestations and the provenance bundle (`nightzuku-provenance.sigstore.json`) are available for releases made after the upstream r65 merge. Earlier releases (up to `v13.7.1-ja10`) have no attestation.
- To verify provenance, use this fork's repository and workflow:

  ```sh
  gh attestation verify ./nightzuku-<tag>-release.apk \
    --repo taketake5656/Yozuku \
    --signer-workflow taketake5656/Yozuku/.github/workflows/release.yml
  ```

- Immutable releases are not enabled on this repository (as of 2026-12-02), so `gh release verify` / `gh release verify-asset` do not apply.
- You can also check the APK signature with `apksigner verify --print-certs <APK>`; the certificate SHA-256 is `94:01:C7:0D:A2:D1:06:5C:20:E7:CD:6C:F3:BF:4A:B0:4A:8F:10:0F:0D:C8:20:22:82:32:82:80:1D:C2:55:CA`.
