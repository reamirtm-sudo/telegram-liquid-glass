# Telegram Liquid Glass (unofficial Android client)

An experimental Android client based on the official Telegram for Android source, with the goal of a system-wide Liquid Glass redesign of the app UI.

## Project status

The repository is being prepared for a reproducible cloud build. The first workflow builds the upstream standalone debug variant as a baseline. **This baseline is not yet a Liquid Glass-modified client.** UI integration will be added only after the baseline build is verified.

## Target

- Device: Android 16 (Realme 14T)
- Build: GitHub Actions, no local Android Studio required
- UI direction: Liquid Glass across chat list, chat screen, message bubbles, composer, navigation, menus, and dialogs

## Source and licenses

- Telegram Android source: https://github.com/TelegramMessenger/Telegram-Android
- Liquid Glass research: https://github.com/Kyant0/AndroidLiquidGlass
- Alternative Compose UI library: https://github.com/NEORUAA/Glasmio

Telegram's Android client is licensed under GPL-2.0. This repository is an unofficial independent project and is not affiliated with Telegram. Before distributing modified builds, comply with the upstream license and Telegram's developer requirements. Use your own Telegram API credentials; never commit API secrets, signing keys, or Firebase credentials.

## Build

Open **Actions → Build baseline APK → Run workflow**. The first run downloads the official source and its Git submodules, then builds the standalone debug APK and uploads it as an artifact.

Required upstream toolchain (per upstream compilation guide): Android SDK 36, Android NDK 27.2.12479018, CMake 3.22.1, and Java 17.

## Planned UI work

1. Confirm a clean upstream baseline build.
2. Map Telegram's current Java-based UI surfaces and identify safe integration points.
3. Prototype Liquid Glass in a small isolated Android UI component.
4. Integrate and test the effect screen by screen without changing message/network behavior.
5. Produce and test the modified APK on the target device.

## Build validation

The baseline Android APK workflow is triggered by changes to this README or its workflow file. This commit validates the corrected Android SDK setup action.
