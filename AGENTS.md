# QuicklyDrop — project instructions

Project-specific instructions only. Global rules are not repeated here.
Documentation map: [docs/INDEX.md](docs/INDEX.md).

## Stack

- Kotlin on Android SDK 35 with JDK 21, built with the Gradle wrapper
  (`gradlew` on Linux, `gradlew.bat` on Windows).
- `:app` — product app (Compose UI, share target, permissions).
- `:core` — Android library: NFC, Wi-Fi Direct, send/receive sessions,
  MediaStore storage and the receive foreground service.
- `:protocol` — pure-JVM protocol: discovery payload, Noise NK handshake,
  frame codec and secure channel. Must not import Android APIs.
- `:lab` — protocol experiments and radio tests.
- `:diag` — capability diagnostics.
- License: GPL-3.0 (`LICENSE`).

## Target systems

- Runtime: Android 10 (API 29) or newer with NFC and Wi-Fi Direct. Android
  only; no iOS. It is an open-source alternative to proximity sharing built
  into other platforms, and Quick Share interoperability is out of the
  current scope (see `README.md`).
- Development: Windows and Arch Linux. CI runs on `ubuntu-latest`
  (GitHub Actions). Record the verification state per system in
  `docs/STATUS.md`; a system with no record there is unverified.

## Repository tracking

- Issue-tracked: yes. The project is developed and released publicly, so
  GitHub Issues is the task tracker. Do not create a `TASKS.md` file.

## Build, test and lint commands

Requirements: JDK 21 and Android SDK 35 (platform and build-tools 35.0.0).
Point `sdk.dir` in `local.properties` at your SDK installation; adjust the
path below to your machine. `local.properties` and `.env` are local only
and must never be committed.

Windows (PowerShell):

```powershell
Set-Content local.properties "sdk.dir=$env:LOCALAPPDATA\Android\Sdk"
.\gradlew.bat :protocol:test :core:testDebugUnitTest :app:testDebugUnitTest `
  :lab:testDebugUnitTest :diag:testDebugUnitTest
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:lintDebug
```

Arch Linux:

```bash
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew :protocol:test :core:testDebugUnitTest :app:testDebugUnitTest \
  :lab:testDebugUnitTest :diag:testDebugUnitTest
./gradlew :app:assembleDebug
./gradlew :app:lintDebug
```

## Project-specific rules

- `:protocol` must not import Android APIs.
- `:core` must not contain UI code.
- `:app` must not open sockets or touch MediaStore directly; use `:core`.
- Never log SSID, passphrase, file names or key material.
- Secrets live only in `.env`; `.env.example` keeps fictitious values only.
- The release version lives in `app/build.gradle.kts`. Release signing
  reads `.env` locally and GitHub Actions secrets in CI; push a `v*` tag
  to run the release workflow.

See `docs/ARCHITECTURE.md` for module boundaries and invariants, and
`CONTRIBUTING.md` for the branch workflow and code style.
