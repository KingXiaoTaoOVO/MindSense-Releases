# MindSense Releases

This public repository is the **release channel** for MindSense. Source code lives in a separate private repository.

## What is published here

- `MindSense-<version>.apk` — Android release APK, signed with the same key as the installed app so in-app upgrades work.
- `MindSense-<version>.ipa` — iOS wrapper build (SwiftUI + WKWebView). This package is **unsigned** and must be self-signed with AltStore, Sideloadly, or a similar tool before installing on a device.
- GitHub Release metadata (`app-v<version>` tags) consumed by the MindSense update service.
- Release notes in Chinese and English.

## Update pipeline

1. Bump the root `VERSION`, `app.json` `versionCode`, and Android `versionCode` in the private source repository.
2. Build and test the APK.
3. Publish a GitHub Release in this repository with tag `app-v<version>` and assets `MindSense-<version>.apk` and `MindSense-<version>.ipa`.
4. The API reads `https://api.github.com/repos/KingXiaoTaoOVO/MindSense-Releases/releases` and resolves the APK automatically. The admin console can override the repository and fallback URLs without editing source code.
5. The iOS IPA is distributed as an unsigned build; signing and installation are handled on the user's side.

Do not publish source code, signing keys, tokens, or internal configuration here.