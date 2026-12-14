# Contributing

## Requirements

- JDK 21.
- Android SDK 35 (platform and build-tools).

## Build and test

Windows (PowerShell):

```powershell
Set-Content local.properties "sdk.dir=$env:LOCALAPPDATA\Android\Sdk"
.\gradlew.bat :protocol:test :core:testDebugUnitTest :app:testDebugUnitTest `
  :lab:testDebugUnitTest :diag:testDebugUnitTest
.\gradlew.bat :app:assembleDebug
```

Arch Linux:

```bash
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew :protocol:test :core:testDebugUnitTest :app:testDebugUnitTest \
  :lab:testDebugUnitTest :diag:testDebugUnitTest
./gradlew :app:assembleDebug
```

Adjust `sdk.dir` to your SDK installation. Run `.\gradlew.bat :app:lintDebug`
on Windows or `./gradlew :app:lintDebug` on Linux before touching UI or
manifest code.

## Branch workflow

1. Open a GitHub issue for the change first (label `bug`, `enhancement` or
   `documentation`), unless the repository is exempt as a personal backup.
2. Start from an up-to-date `main`.
3. Create one branch per logical change (`feat/...`, `fix/...`, `refactor/...`,
   `chore/...`, `docs/...`).
4. Keep commits atomic and write them in English using Conventional Commits.
   Reference the issue in the commit footer (`Refs #N` while in progress,
   `Closes #N` in the commit that completes the work).
5. Run the full test suite before each commit.
6. Push the branch, wait for CI, merge with a fast-forward into `main`, then delete the
   branch locally and on the remote.

Do not mix refactors, features and unrelated documentation in the same branch.

## Code style

- New code comments, docstrings and user-facing strings are in English.
- `:protocol` must not import Android APIs.
- `:core` must not contain UI code.
- `:app` must not open sockets or touch MediaStore directly; use `:core`.
- Never log SSID, passphrase, file names or key material.
- Put secrets only in `.env`; keep `.env.example` fictitious.

## Releases

The version lives in `app/build.gradle.kts`. Release signing reads `.env` locally and
GitHub Actions secrets in CI. Push a `v*` tag to run the release workflow.
