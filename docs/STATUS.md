# Status

The single living state file. Rewrite it at the end of each session; do
not keep append-only session logs.

## Current state

- Product alpha `0.1.0-alpha01` (tag `v0.1.0-alpha01`): `:app` product app
  plus `:core`, `:protocol`, `:lab` and `:diag`. The forward code state is
  commit `30278b8` ("docs: document lineageos o1s wifi direct limitation").
  Documentation conformance commits `3166bf5` and `75ee463` are on `main`.
- The product has not been validated on physical devices yet. See the
  known limitations in `README.md`.

## Verification per system

| System | Commit | Checks run | Result |
| --- | --- | --- | --- |
| Windows (local) | `30278b8` | `.\gradlew.bat :protocol:test` | Passed (tasks up-to-date). |
| Windows (local) | `30278b8` | `.\gradlew.bat :protocol:test :core:testDebugUnitTest :app:testDebugUnitTest :lab:testDebugUnitTest :diag:testDebugUnitTest` | Blocked: no Android SDK configured on this machine (no `ANDROID_HOME`, no `local.properties`); the build failed while determining the task graph, before any Android test ran. |
| Ubuntu (GitHub Actions CI) | `30278b8` | CI run `46196637859`: `:protocol:test`, `:core` / `:app` / `:lab` / `:diag` unit tests, `assembleDebug` for `:app` / `:lab` / `:diag`, `:app:lintDebug` | Passed. |
| Ubuntu (GitHub Actions CI) | `75ee463` | CI run `49320756089` on branch `docs/documentation-conformance` (same commit fast-forward merged into `main`): unit tests for all modules, `assembleDebug`, `:app:lintDebug` | Passed. |
| Arch Linux | — | No record yet | Unverified. |

## Work in progress

- None. Documentation conformance was completed in the session that
  created this file (project `AGENTS.md`, `docs/INDEX.md`, this status
  file, the `CHANGELOG.md` Unreleased section, and per-system commands in
  `CONTRIBUTING.md`).

## Next steps

Pending work is documented in the planning files at the repository root,
which are not part of the `docs/` structure. Handle these in future
sessions; they are intentionally left unchanged by the documentation
conformance work:

- `MELHORIAS.md`: versioned benchmark harness (C1–C9, C12); C10
  (`WifiDirectMode` requiring NFC for the product path); proximity and
  shortcuts (RSSI card, QR fallback, quick settings tile); performance and
  robustness (zero-copy, 4 GB files, resume, multi-receiver); background
  receive tests (section 6.4).
- `PLANO.md`: Phase 2 (proximity and shortcuts) and Phase 3 (optional
  Quick Share / Quick Drop interoperability, only after Phase 1 is solid).
- `docs/SPIKE_LIFECYCLE.md`: execute the receiver lifecycle matrix before
  promising background receive.
- Install or configure the Android SDK on the Windows development machine
  and run the full Android module test suite there; record the result here.
- Add a `.gitattributes` following the bootstrap convention
  (`* text=auto eol=lf`, `*.bat`/`*.cmd`/`*.ps1` as CRLF) without
  renormalizing existing files.

## Blockers and platform gaps

- Windows (local): Android modules (`:core`, `:app`, `:lab`, `:diag`) are
  unverified because the Android SDK is not installed or configured on
  this machine. Only `:protocol` is verified locally; Android verification
  currently rests on the Ubuntu CI.
- Arch Linux: unverified. There is no verification record for this system
  yet; do not assume the project builds or passes there.
- No `.gitattributes` in the repository: line endings in the index are
  currently LF through client configuration (`core.autocrlf`) rather than
  a repository guarantee.
- Physical devices: background/screen-off receive is unverified, and
  Wi-Fi Direct is broken on LineageOS 23.2 for the Galaxy S21 (`o1s`) —
  see `README.md`.
