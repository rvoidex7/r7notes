---
title: Build and Release
description: Local build, CI workflows, and how a release is cut
tags:
  - project
  - rust
  - ci
---

# Build and Release

This page is the engineering view: how to build, check, package and publish. The public starting points are the [repository README](https://github.com/rvoidex7/r7crypto#readme) and the [web app](https://rvoidex7.github.io/r7crypto/).

## Requirements

- Rust stable (edition 2021)
- Linux: X11/Wayland and OpenGL development packages (`libxkbcommon`, `libx11`, `libwayland`, `libGL`) for the GUI build
- Web build: `trunk` (`cargo install trunk`) and the `wasm32-unknown-unknown` target
- Browser smoke test: Node 22+ and a Chromium binary (`CHROME_BIN` if it is not in a standard location)

The library half builds without any GUI dependency:

```bash
cargo build --no-default-features
```

## Feature layout

| Feature | Effect |
|---|---|
| `gui` (default) | `egui` + `eframe` + `image`, and the library's UI layer |
| `desktop` (default) | The native binary target only |
| none | Library only: entropy, crypto, quality, bench, learn |

`desktop` exists so Trunk can build the web library with `--no-default-features --features gui`. Otherwise the binary and the `cdylib` both write `r7crypto.wasm` and the web build fails with "more than one target artifact".

## Local commands

```bash
cargo run --release                 # launch the native app
./scripts/check.sh                  # the full local gate
node scripts/generate-store-metadata.mjs  # refresh Fastlane notes from CHANGELOG.md
trunk serve                         # web dev server
trunk build --release               # static site in dist/ (gitignored)
```

`./scripts/check.sh` is the one-command local mirror of CI: formatting, Clippy, the test suite, the feature matrix, wasm type-checks, the Android target check, store-metadata tests and `--check`, a headless Chromium smoke test of the built web app plus its `--self-test`, and a wasm-only Clippy rule. That last rule rejects host-only APIs such as `std::time::Instant::now`: they compile for `wasm32` but panic in the browser, so native tests alone cannot catch them. CI is authoritative; the script is a convenience, not a replacement.

## CI

| Workflow | Trigger | Does |
|---|---|---|
| `ci.yml` | push, PR, manual | Linux: fmt, Clippy, tests, feature matrix, wasm type-checks, browser smoke. Windows: `cargo check --all-targets --all-features --locked` |
| `ci.yml` → `android` | push, PR, manual | `Check (Android)`: pinned NDK r28.2 and `cargo clippy --lib --target aarch64-linux-android --no-default-features --features gui --locked -- -D warnings`. Type-check/lint only — no APK/AAB or device test. |
| `ci.yml` → `metadata` | push, PR, manual | Node 22; runs the generator unit tests and `scripts/generate-store-metadata.mjs --check`. No network or store credentials. |
| `ci.yml` → `build-pages` / `deploy` | `main`, after `test`, `lint`, `wasm`, `android`, `metadata`, `browser-smoke`, `windows` | `build-pages` builds with Trunk and uploads the artifact; `deploy` publishes it in a separate job (`dist/` is never committed). Splitting them avoids the artifact lookup race. |
| `audit.yml` | weekly + manual | `cargo audit`; files an issue per advisory |
| `release-notes.yml` | tag `v*`, manual, release | Creates/updates the GitHub release body from `CHANGELOG.md` |
| `build-assets.yml` | tag `v*`, manual | Builds Linux and Windows artifacts and attaches them |
| `build-android.yml` | tag `v*`, manual | Builds the unsigned release APK, signs it with the upload key via `apksigner`, verifies the certificate and 16 KB alignment, then attaches `r7crypto-<tag>.apk` to the GitHub release |
| `mirror-codeberg.yml` | push to `main`, tag `v*`, daily, manual | Pushes `main` and tags to Codeberg with `git push codeberg main --tags`; no force, so divergence fails visibly |

Pages must be configured with **Source: GitHub Actions**; publishing from a branch is not used. If any gating job fails, the deploy does not run and Pages keeps serving the last successful version.

The Windows check is not decoration: Cargo's `unused_dependencies` lint fired there and not on Linux, because Linux pulls `thiserror` in transitively through Wayland. The same lint is denied in `Cargo.toml`; it is Cargo's own lint, not part of Clippy's `-D warnings`.

## Release process

1. Move the `[Unreleased]` entries in `CHANGELOG.md` into a new `## [x.y.z]` section.
2. Run `node scripts/generate-store-metadata.mjs`.
3. Commit the `CHANGELOG.md` change and the generated Fastlane changelog together.
4. **Committing, pushing and tagging are the user's call** — the assistant does not commit without explicit approval, and never pushes, tags, releases or manages labels on its own.
5. The tag triggers the release workflows: notes come from the CHANGELOG section, Linux/Windows binaries are built and attached, and `build-android.yml` adds the signed APK. The Play `.aab` is built and signed separately; it is not a release asset.

Release notes are **always** derived from the CHANGELOG version section, never from commit messages. Every `v*` tag produces a release with Linux, Windows and Android assets attached.

### Codeberg mirror

GitHub stays authoritative: releases, CI and Pages live there. `.github/workflows/mirror-codeberg.yml` pushes `main` and all tags to `codeberg.org/rvoidex7/r7crypto` with `git push codeberg main --tags`. It runs on `main` pushes, tag pushes, a daily schedule and manual dispatch. The push has no `--force`: if Codeberg has a commit that GitHub does not, the run fails instead of erasing it. The workflow authenticates with the `CODEBERG_TOKEN` secret; a `remote: Forbidden` / HTTP 403 means the token is read-only, so it needs repository write scope.

The return path is manual:

```bash
git fetch codeberg
git merge --no-ff codeberg/main
git push origin main
```

Do not cherry-pick: the merge keeps the Codeberg commits and their authorship, and the next mirror run fast-forwards again. Codeberg has no CI and no releases; its tags point back to the GitHub release page through the README.

## Store metadata

`CHANGELOG.md` is the single source for release and store notes. `scripts/generate-store-metadata.mjs` reads the version from `Cargo.toml`, copies that version's Keep a Changelog `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security` bullets into `fastlane/metadata/android/en-US/changelogs/<versionCode>.txt`, fits them into 500 Unicode characters without rewriting them, and ends with a tag-pinned `Full notes:` link. Internal sections such as `### Tests` are not copied. `--check` is in CI and `./scripts/check.sh`; it fails if the generated file is missing or stale. Play and F-Droid read the same file, so it must exist in the commit the release tag points at.

The footer is informational, not a store action. F-Droid's client renders `changelogs/<versionCode>.txt` as plain text, so URLs inside it are not clickable; a clickable changelog link is the separate `Changelog:` field in fdroiddata.

The listing text and images live in `fastlane/metadata/android/en-US/`: `title.txt`, `short_description.txt` (≤80 characters), `full_description.txt` (≤4000), a 512×512 `images/icon.png`, a 1024×500 `images/featureGraphic.png`, and three 1080×2400 JPEG screenshots under `images/phoneScreenshots/`. Play and F-Droid read the same directory.

The store listing and the app itself must link the privacy policy. The policy is maintained once in [[Projects/r7crypto/Privacy|Privacy Policy]]; Play Console's **App content → Privacy policy** field and the in-app **Privacy** link both point at <https://rvoidex7.github.io/r7notes/projects/r7crypto/privacy>.

## Artifacts

| Platform | Contents |
|---|---|
| Linux | `tar.gz` with the binary, `r7crypto.desktop`, a 256×256 hicolor icon, and `LICENSE` |
| Windows | `zip` with `r7crypto.exe` and `LICENSE`; the icon is embedded in the `.exe` |
| Android | `r7crypto-<tag>.apk` signed with the upload key; universal `arm64-v8a` + `x86_64`, `minSdk` 26, 16 KB-aligned native libraries. The Play `.aab` stays a local/Console upload and is never attached |

Release builds do not open a console window on Windows. Linux declares the app id (`with_app_id(...)`) so Wayland panels can match the window to the installed `.desktop` entry.

To install a downloaded Linux archive:

```bash
tar -xzf r7crypto-<version>-linux-x86_64.tar.gz
cd r7crypto-<version>-linux-x86_64
install -Dm755 r7crypto ~/.local/bin/r7crypto
install -Dm644 r7crypto.desktop \
  ~/.local/share/applications/r7crypto.desktop
install -Dm644 icons/hicolor/256x256/apps/r7crypto.png \
  ~/.local/share/icons/hicolor/256x256/apps/r7crypto.png
```

`~/.local/bin` must be in `PATH` for the menu entry to launch the app. On Windows, unzip and run `r7crypto.exe`; no Rust toolchain is needed for either platform.

## Web

- Build: `trunk build --release`; served from `https://rvoidex7.github.io/r7crypto/`
- The job path is shared with native; see [[Projects/r7crypto/Architecture|Architecture]]
- The browser smoke test catches wasm-bindgen init, WebGL and frame-loop boot failures that a type-check cannot see
- The wasm-only host-only-API lint is part of the gate; its current status is tracked in [[Projects/r7crypto/Roadmap|Roadmap]]

## Not released

macOS and linux-aarch64 are not part of the current release flow. Android is different: the signed 0.7.0 `.aab` was submitted to Play and is waiting for review, and the v0.7.1 GitHub release carries the signed universal APK. The Play build predates the launcher-label change, so a later Play upload should carry `r7crypto`. Play approval and the F-Droid merge request are still pending. An `.aab` remains a Play upload artifact, not a user-installable download, so it is never a release asset. Reasons and remaining work are in [[Projects/r7crypto/Roadmap|Roadmap]], the maintained plan is [[Projects/r7crypto/Android-Build|Android Build]], and the repo's deferred `docs/03` is historical reference only.

## Related

- [[Projects/r7crypto/Dependencies|Dependencies]]
- [[Projects/r7crypto/Privacy|Privacy Policy]]
- [[Projects/r7crypto/Roadmap|Roadmap]]
