<p align="center">
  <img src="manager/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="128" alt="Yozuku icon" />
</p>

# Yozuku

[日本語](README.md) | **English**

**Yozuku** is a Japanese-localized build of [Nightzuku](https://github.com/kerneldroid/Nightzuku), kerneldroid's fork of **Shizuku**. The display name replaces "Night" with its Japanese reading "Yo" (夜); the package ID remains `kerneldroid.nightzuku`. Because the signing key differs, Yozuku cannot be installed over kerneldroid's Nightzuku; uninstall it first.

Yozuku is an Android service that lets authorized apps call system APIs through Binder. It is based on Shizuku and runs with ADB permissions or, on rooted devices, root permissions. The manager has dedicated interfaces for phones and tablets, Android TV, and Wear OS.

[Download](https://github.com/taketake5656/Yozuku/releases) · [User Wiki (upstream)](https://github.com/kerneldroid/Nightzuku/wiki) · [Verify a release](docs/releases.en.md) · [Report a vulnerability](SECURITY.en.md)

## Get started

1. Download the standard release APK. Its package ID is `kerneldroid.nightzuku`.
2. Start the service with wireless debugging on Android 11 or later, ADB from a computer, or root on an already rooted device.
3. Open a compatible app and review its access request. Use **Authorized Apps** in Yozuku to manage existing grants.

Yozuku requires Android 7.1 or later. Startup options vary by device and Android version. See the [setup guide](https://github.com/kerneldroid/Nightzuku/wiki/Getting-Started) for compatibility, pairing, and start-on-boot instructions.

Googlebook OS support is verified on `dev` (tested on gbOS86 with Wireless debugging and KernelSU). [Googlebook guide](docs/googlebook.en.md)

## Features

- **App access controls** include session-only grants, a global access pause, and configurable user and profile access.
- **Client compatibility** covers the native Nightzuku Binder API and the legacy Shizuku interface. You can disable the legacy interface in **Security & Access**.
- **Automation & Intents** provides a kernel-verified `ContentProvider` (`kerneldroid.nightzuku.control`) and replay-protected HMAC-SHA256 broadcast intents with scoped per-app keys. See [Automation and Intents](docs/automation-and-intents.en.md).
- **[Offline restart](docs/offline-restart.en.md)** lets the owner restart an ADB server without Wi-Fi or keep a temporary standby session. Enable it in Settings.
- **Service diagnostics** include Debug Logs and [NightDog](docs/nightdog.en.md), an optional in-server watchdog that recovers stalled threads and system-service binders inside `shizuku_server`.

ADB Modules and LPE Connectors have been removed from the current development branch.

## Screenshots

<details>
<summary>Phone, Wear OS, and Android TV</summary>

| Phone | Wear OS | Android TV |
| :---: | :---: | :---: |
| <img src="screenshots/phone/main.webp" width="175" alt="Yozuku home on a phone"> | <img src="screenshots/wearos/main.webp" width="135" alt="Yozuku home on Wear OS"> | <img src="screenshots/tv/main.webp" width="310" alt="Yozuku home on Android TV"> |

[Browse all screenshots](screenshots). Captures are taken by the upstream workflow and may lag behind the current build.

</details>

## Build from source

Use JDK 21, Android SDK 37 and Build Tools 37.0.0, Android NDK 29.0.14206865, and stable Rust with `cargo-ndk`. The [App workflow](.github/workflows/app.yml) lists the SDK packages and Rust targets used in CI.

- [rustup](https://rustup.rs/) (stable Rust). On Windows, also install the "Desktop development with C++" workload of Visual Studio Build Tools
- Android targets: `rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android`
- [cargo-ndk](https://github.com/bbqsrc/cargo-ndk): `cargo install cargo-ndk --locked`

```sh
git clone --recurse-submodules https://github.com/taketake5656/Yozuku.git
cd Yozuku
./gradlew :manager:assembleDebug
```

- [API and integration guide](https://github.com/kerneldroid/nightzuku-api)
- [Automation and Intents](docs/automation-and-intents.en.md)
- [Android 17 compatibility research](docs/android17/README.en.md)
- [Googlebook and headless Android users](docs/googlebook.en.md)
- [Unit test workflow](.github/workflows/unit-tests.yml)

## License

Licensed under the [Apache License 2.0](LICENSE). Launcher artwork may only be used to represent Yozuku. Derived builds must use their own branding and must avoid the Shizuku name and compatibility stub ID `moe.shizuku.privileged.api`. Official upstream releases also publish that compatibility stub; this fork does not build it.

## Credits

- **[RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)** — upstream architecture and Binder protocol.
- **[MonetSU](https://github.com/monetcarlos2026/MonetSU)** — Offline Restart idea by MonetCarlos.
- **[Razgame](https://github.com/Razgame/Shizuku)** — app list fix ([commit](https://github.com/kerneldroid/Nightzuku/commit/6e92830e34ca109e9029f1dbdf3c819c64402b8f)).
- **[Porter (d4rken-org)](https://github.com/d4rken-org/porter)** — ideas for signature verification, config ownership, safer permission prompts, and wireless ADB discovery.
- **[Dimzuku](https://github.com/Dimlos-jp/Dimzuku) and [BombPerry’s Shizuku fork](https://github.com/BombPerry/Shizuku)** — ideas for wireless ADB startup before unlock, loopback scanning, and port history.
- **[thedjchi](https://github.com/thedjchi)** — feature ideas adopted in Nightzuku.
