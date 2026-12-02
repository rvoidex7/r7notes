---
title: Android Build
description: r7crypto Android/Play pipeline — verified native libs, Gradle APK/AAB, 16 KB emulator run, signing and stores
tags:
  - project
  - android
  - rust
---

# Android Build

> [!info] Status
> Phase 0 and Phase 1 are done: the Android target check is in the gate and CI, `android_main` runs the unchanged `R7CryptoApp`, `cargo-ndk` produced 16 KB-aligned `arm64-v8a` and `x86_64` libraries, and Gradle built the debug APK plus the Play `.aab`. The app installed and launched on the 16 KB emulator and an Android 12 phone; the egui surface starts inside the system-safe area on both. The 0.7.0 bundle is with Play for review, and `.github/workflows/build-android.yml` builds and signs the GitHub release APK with the same upload key; the verified v0.7.1 APK is attached to the GitHub release. The Play build predates the launcher-label change, so the next Play upload should be 0.7.1. Play approval and the F-Droid merge request are still ahead. Platform concepts live in [[Android/Rust-and-Egui|Rust and egui on Android]] and are not repeated here.

The goal is to ship the existing Rust core and `egui` UI unchanged. Android gets a thin host shell, not a second frontend. See [[Projects/r7crypto/Architecture|Architecture]] for the crate layout that this build reuses.

## Locked decisions

| Decision | Value | Why |
|---|---|---|
| Native bridge | `eframe` + `winit` + `GameActivity` | Locked for r7crypto; backend trade-offs are in the general Android note. |
| Renderer | `glow` | Already enabled in the crate; avoid adding `wgpu` for this phase. |
| `targetSdk` / `compileSdk` | 36 (Android 16) | Highest supported level at the time of writing and the current Play submission requirement. Re-check the Play rule before every bump. |
| `minSdk` | 26 (Android 8.0) | Compatibility floor. The Play target rule does not raise `minSdk`. |
| NDK | r28.2.13676358 (locally verified, pinned in CI) | 16 KB-aligned `.so` output by default. |
| Native library | `libr7crypto.so` | Comes from the existing `cdylib` crate type. |
| ABIs | `arm64-v8a` + `x86_64` | ARM64 is the Play/device target; x86_64 runs the local 16 KB emulator. `armeabi-v7a` stays out until a concrete 32-bit device need appears. |
| Build tool | `cargo-ndk` + Gradle wrapper | Produces `jniLibs` and then an installable APK / Play `.aab`. |
| Distribution | Play via Fastlane, F-Droid from shared metadata | One source tree, two store paths. |

The backend choice, its rejected alternatives and the version constraints are recorded once in [[Android/Rust-and-Egui|Rust and egui on Android]]. r7crypto keeps `accesskit` and needs a Play `.aab`, so this project uses the GameActivity path.

For the Gradle tree itself, no extra plugins were needed. The wrapper was generated from the locally cached Gradle 8.13 with `gradle wrapper --gradle-version 8.13 --distribution-type bin`, and AGP was pinned to 8.13.2 after checking the [official compatibility table](https://developer.android.com/build/releases/gradle-plugin). The manifest names a small Java subclass of `com.google.androidgamesdk.GameActivity`; no Kotlin plugin and no app-side UI class are needed.

## How the existing crate is reused

- `src/lib.rs` is the library root and now holds `#[cfg(all(feature = "gui", target_os = "android"))] #[unsafe(no_mangle)] fn android_main(app: winit::platform::android::activity::AndroidApp)`. It sets `NativeOptions::android_app` and calls `eframe::run_native`, whose creator returns the existing `R7CryptoApp::default()`.
- `src/main.rs` stays the desktop shell. It requires `gui` + `desktop`; Android builds use `--no-default-features --features gui`, so that binary is skipped.
- `src/web.rs` is wasm-only and is not compiled for Android.
- `R7CryptoApp` in `src/viz/app.rs` is the same `eframe::App` used on desktop. Android's creator simply constructs the existing app; the UI module is not rewritten.
- `src/viz/job.rs` already uses native threads on Android and incremental polling on wasm. `src/time.rs` uses `Instant` natively. Neither needs an Android-only analysis path.
- `src/entropy/system.rs` already labels the Android CSPRNG. Its fallback `cfg` now excludes Android too, so the target check is warning-free.
- `crate-type = ["cdylib", "rlib"]` in `Cargo.toml` already provides both the `.so` and the Rust library/test artifact.

`Cargo.toml` keeps one target-scoped Android dependency for `AndroidApp`; the reason and the table-ordering constraint are in the general Android note. No other Android crate was added.

## Exact build shape

Phase 0 installed the Play/device and emulator targets; Phase 1 added the build tools and `cargo-ndk`:

```bash
rustup target add aarch64-linux-android x86_64-linux-android
sdkmanager --install "platforms;android-36" "build-tools;36.0.0" "ndk;28.2.13676358"
cargo install cargo-ndk --locked
```

`scripts/build-android.sh` is the one command that builds both ABIs into Gradle's expected layout. `scripts/android-env.sh` is shared with `scripts/check-android.sh` so the type-check and the real build discover the same NDK and use the same compiler wrappers:

```bash
./scripts/build-android.sh

# Equivalent inner command:
cargo ndk \
  -t arm64-v8a -t x86_64 \
  -P 26 \
  -o android/app/src/main/jniLibs \
  build --release --no-default-features --features gui --locked
```

`android-game-activity` is enabled on the existing `eframe` dependency alongside `glow`, `accesskit`, `clipboard`, `default_fonts`, `links`, `system_fonts`, `wayland` and `x11`. It is target-scoped inside `eframe`/`winit`, so desktop and wasm builds are unchanged.

NDK r28+ already emits 16 KB-aligned libraries by default. `scripts/android-env.sh` still exports `-Wl,-z,max-page-size=16384` and `-Wl,-z,common-page-size=16384` for both Android targets, so an accidentally older NDK cannot silently produce a 4 KB library. This is verification-backed reinforcement, not a substitute for choosing a modern NDK. The repository's `.cargo/config.toml` stays local-only and keeps its `target-dir` workaround for the exFAT/VeraCrypt mount; the alignment flags are not duplicated there. See [[Android/Rust-and-Egui|Rust and egui on Android]] for the platform-level explanation and the Play deadline.

## Gradle tree

```text
android/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── gradle/wrapper/
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/rvoidex7/r7crypto/R7CryptoGameActivity.java
        ├── res/mipmap-*/       # copied from assets/icons/android
        ├── res/values/strings.xml
        ├── res/values/styles.xml
        └── jniLibs/            # generated by cargo-ndk, gitignored
```

- AGP is pinned to `8.13.2`, Gradle wrapper to `8.13`, JDK to 17, `compileSdk`/`targetSdk` to 36, `minSdk` to 26, NDK to `28.2.13676358` and build tools to `36.0.0`. `versionName` and `versionCode` are derived from `Cargo.toml` (`0.7.1` → `701`), so release numbering has one source.
- The manifest names `.R7CryptoGameActivity`, a Java subclass of `com.google.androidgamesdk.GameActivity` from `androidx.games:games-activity:4.4.2`, and sets `android.app.lib_name = r7crypto`. Do not add `games-text-input` separately; `games-activity` already integrates it. See [Android Games releases](https://developer.android.com/jetpack/androidx/releases/games).
- Host dependencies are `androidx.appcompat:appcompat:1.6.1` and `androidx.core:core:1.9.0`. The resource/config and version-conflict reasons are in the general Android note.
- `R7CryptoGameActivity` applies system-bar and cutout insets to the SurfaceView so egui stays inside the safe area. The platform reason is in [[Android/Rust-and-Egui|Rust and egui on Android]]; no Rust UI code changed.
- Launcher icons come from `assets/icons/android/mipmap-*`; source art stays in `assets/icons/source/icon.png`.
- `assembleDebug` produces a local APK; `bundleRelease` produces the unsigned Play `.aab` at `android/app/build/outputs/bundle/release/app-release.aab`. Sign that file in place with `jarsigner`. The GitHub release APK is signed separately with `apksigner` by CI. The upload keystore lives at the repo root as `upload.p12` + `upload.pass`, is gitignored, mode `600`, and is mirrored into Actions secrets; it never enters git.
- `dependenciesInfo { includeInApk = false; includeInBundle = false }` keeps Google's encrypted dependency blob out of the artifacts, which F-Droid would otherwise flag.

### IDE run configuration

The repo root is a Rust project; Gradle is linked from `android/`. IDEA's `r7crypto-android.app*` configurations come from that Gradle model, but they show "Cannot obtain the package" until **Sync Project with Gradle Files** registers the `:app` module. `android/local.properties` (gitignored) pins `sdk.dir` so the IDE does not rely on shell `ANDROID_HOME`. Keep the `r7crypto-android.app` configuration and delete the `androidTest`/`unitTest`/`main` variants — there are no Android-side test sources. Gradle does not build the Rust library: after a fresh clone or `gradlew clean`, run `./scripts/build-android.sh` before pressing Run.

## Gate and verification

The existing gate stays intact: `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features --locked -- -D warnings`, `cargo test --all-features --locked` and `./scripts/check.sh`. CI remains authoritative.

The Android phase adds, in order:

1. **Done.** `scripts/check-android.sh` runs
   `cargo clippy --lib --target aarch64-linux-android --no-default-features --features gui --locked -- -D warnings`.
   It is called by `scripts/check.sh` and by a dedicated CI job; the CI job installs NDK r28.2 and is a `needs` dependency of the Pages deploy.
2. **Done.** `./scripts/build-android.sh` produced both `jniLibs` libraries, and Gradle produced `app-debug.apk` and an unsigned `app-release.aab` without changing Rust UI code.
3. **Done.** The APK installed on the 16 KB emulator and on a real `SM-A315F` / Android 12 device over wireless adb. `android_main` launched the existing UI, `Learn` taps changed the screen on both, and the SurfaceView now starts below the status bar on both instead of at y=0. This is a runtime smoke result, not UX approval.
4. Done: the `Check (Android)` job is wired into CI and is a `needs` dependency of the Pages deploy. Whether a particular run passes is visible in the repository's Actions tab and is not recorded here; action upgrades are left to Dependabot.
5. Done: signed 0.7.0 bundle submitted to Play, Fastlane metadata added, and `.github/workflows/build-android.yml` built, signed, verified and attached the v0.7.1 APK. Pending: Play review of a build carrying the `r7crypto` label, the F-Droid merge request.

The 16 KB emulator is `Pixel_9_Pro` with `android-37.1/google_apis_playstore_ps16k/x86_64` (API 37, emulator 36.6.11.0). It reports `adb shell getconf PAGE_SIZE` = `16384`. Because the emulator is `x86_64`, local runs use the `x86_64-linux-android` library while Play/device builds use ARM64. This is also a useful check for future Flutter, React Native and Kotlin work on the same machine.

Observed verification, not just planned commands:

```bash
llvm-objdump -p android/app/src/main/jniLibs/*/libr7crypto.so | grep LOAD   # align 2**14
llvm-nm -D android/app/src/main/jniLibs/*/libr7crypto.so | grep android_main  # exported
zipalign -c -P 16 -v 4 android/app/build/outputs/apk/debug/app-debug.apk     # Verification successful
adb install -r android/app/build/outputs/apk/debug/app-debug.apk             # Success
adb shell am start -n com.rvoidex7.r7crypto/.R7CryptoGameActivity
adb shell uiautomator dump /sdcard/r7.xml
```

After launch the process stayed alive, logcat showed no `dlopen`/`AndroidRuntime` failure, and screen OCR read the real egui screen (`r7 Crypto Lab`, tabs, `ChaCha20 Stream Cipher`, passphrase/nonce/input fields). A tap on `Learn` changed the OCR output to the XOR lesson. These are smoke checks, not a visual judgement: screenshots were read with OCR, not inspected as images by the assistant.

Safe-area measurements after the host fix:

| Device | Window | SurfaceView before → after |
|---|---|---|
| 16 KB emulator, API 37, `1280×2856` | navigation bar `[0,2712][1280,2856]` | `[0,0][1280,2856]` → `[0,156][1280,2712]` |
| `SM-A315F`, Android 12 / API 31, `1080×2400` | status bar `[0,0][1080,79]`, content `[0,0][1080,2282]` | `[0,0][1080,2282]` → `[0,79][1080,2282]` |

A tap on the phone's `Learn` tab changed the screen to the XOR lesson, so touch coordinates match the rendered surface. The top margin shifts the egui layout down without rescaling it. The 360 px headless test in `tests/mobile_ui_test.rs` is not a substitute for human UX approval.

## Signing and stores

- Play uses Play App Signing: the upload key signs the `.aab`, and Google holds the app signing key; see [app signing](https://developer.android.com/studio/publish/app-signing). A lost upload key is a reset request, not a new app.
- `jarsigner` signs the AAB in place at `android/app/build/outputs/bundle/release/app-release.aab`. `.github/workflows/build-android.yml` builds the unsigned release APK, signs it with `apksigner` from the same upload keystore, verifies the certificate with `apksigner verify`, checks 16 KB alignment with `zipalign -c -P 16 4`, and attaches `r7crypto-<tag>.apk` to the GitHub release. An AAB is a Play upload artifact and is never a release asset.
- GitHub installs use the upload key, Play installs use Google's app signing key, and F-Droid rebuilds with its own key. The signatures differ, so switching channels requires an uninstall.
- The store listing and the in-app footer link the privacy policy at [[Projects/r7crypto/Privacy|Privacy Policy]]; the policy is not duplicated in the repository or the store description.
- Fastlane metadata lives under `fastlane/metadata/android/en-US/`: title, short/full description, 512×512 icon, 1024×500 feature graphic, three 1080×2400 phone screenshots and the generated changelogs. `supply` consumes the signed bundle from the default Gradle output; service-account JSON and keystore material belong in CI secrets, not in git. See [Fastlane supply](https://docs.fastlane.tools/actions/supply/).
- F-Droid builds from source with the same metadata and `fdroidserver`; see [F-Droid documentation](https://f-droid.org/docs/). The merge request into `fdroiddata` adds `metadata/com.rvoidex7.r7crypto.yml`, pins NDK `28.2.13676358`, installs Rust through the `rustup` srclib plus `cargo-ndk@4.1.2`, and runs `bash ../scripts/build-android.sh` before Gradle. `UpdateCheckMode` is `None` because `versionCode` is computed from `Cargo.toml`.
- The Play package is `com.rvoidex7.r7crypto`. The earlier `com.rvoidex7.r7cryto` listing was a typo, had zero installs and was deleted; package names are permanent.

## Local sources

- [Cargo.toml](https://github.com/rvoidex7/r7crypto/blob/main/Cargo.toml) — crate name, version, crate types, features and dependency versions.
- [src/lib.rs](https://github.com/rvoidex7/r7crypto/blob/main/src/lib.rs) — actual `android_main` entry point.
- [src/main.rs](https://github.com/rvoidex7/r7crypto/blob/main/src/main.rs) — desktop-only shell.
- [src/viz/app.rs](https://github.com/rvoidex7/r7crypto/blob/main/src/viz/app.rs) — the existing `R7CryptoApp`.
- [src/viz/job.rs](https://github.com/rvoidex7/r7crypto/blob/main/src/viz/job.rs) — native/wasm job split.
- [src/time.rs](https://github.com/rvoidex7/r7crypto/blob/main/src/time.rs) — native/wasm clock split.
- [src/entropy/system.rs](https://github.com/rvoidex7/r7crypto/blob/main/src/entropy/system.rs) — Android-aware source label and fallback `cfg`.
- [scripts/android-env.sh](https://github.com/rvoidex7/r7crypto/blob/main/scripts/android-env.sh) — shared pinned NDK discovery, compiler wrappers and 16 KB linker flags.
- [scripts/check-android.sh](https://github.com/rvoidex7/r7crypto/blob/main/scripts/check-android.sh) — the exact target clippy command, reusing that environment.
- [scripts/build-android.sh](https://github.com/rvoidex7/r7crypto/blob/main/scripts/build-android.sh) — the single `cargo-ndk` command that fills `jniLibs`.
- [android/app/build.gradle.kts](https://github.com/rvoidex7/r7crypto/blob/main/android/app/build.gradle.kts) — SDK levels, version mapping and Android dependencies.
- [assets/icons/source/icon.png](https://github.com/rvoidex7/r7crypto/blob/main/assets/icons/source/icon.png) — launcher-art source; density buckets in `assets/icons/android/` are copied into Gradle `res/mipmap-*`.
- [android/app/src/main/AndroidManifest.xml](https://github.com/rvoidex7/r7crypto/blob/main/android/app/src/main/AndroidManifest.xml) — host Activity, `lib_name` and launcher icon.
- [android/app/src/main/java/com/rvoidex7/r7crypto/R7CryptoGameActivity.java](https://github.com/rvoidex7/r7crypto/blob/main/android/app/src/main/java/com/rvoidex7/r7crypto/R7CryptoGameActivity.java) — system-bar/cutout insets on the egui surface.
- [.github/workflows/ci.yml](https://github.com/rvoidex7/r7crypto/blob/main/.github/workflows/ci.yml) — the Android CI job and deploy dependency.
- [.github/workflows/build-android.yml](https://github.com/rvoidex7/r7crypto/blob/main/.github/workflows/build-android.yml) — builds the unsigned release APK, signs and verifies it, and attaches it to the tag's GitHub release.
- [fastlane/metadata/android/en-US](https://github.com/rvoidex7/r7crypto/tree/main/fastlane/metadata/android/en-US) — the shared store metadata: descriptions, title, icon, feature graphic, screenshots and generated changelogs.
- [scripts/generate-store-metadata.mjs](https://github.com/rvoidex7/r7crypto/blob/main/scripts/generate-store-metadata.mjs) — the only writer of the Fastlane changelog files.
- The repo's `docs/03_RUST_EGUI_ANDROID_PLAYSTORE_GUIDE.md` is a stale Turkish reference with old names and versions; use it for historical context only.

## Related

- [[Android/Rust-and-Egui|Rust and egui on Android]]
- [[Projects/r7crypto/index|r7crypto]]
- [[Projects/r7crypto/Architecture|Architecture]]
- [[Projects/r7crypto/Build-and-Release|Build and Release]]
- [[Projects/r7crypto/Roadmap|Roadmap]]
