---
title: Rust and egui on Android
description: How a Rust/egui app actually runs on Android — Activity shell, SDK vs NDK, JNI, native .so, page size and packaging
tags:
  - android
  - rust
  - egui
---

# Rust and egui on Android

A Rust `egui` app is not launched by Cargo on a phone. Android always starts a Java/Kotlin component first; the Rust GUI lives in a native shared library that this component loads. The interesting work is therefore not a second UI — it is a thin host shell, a working native build, and correct packaging.

For the concrete choices made for one app, see [[Projects/r7crypto/Android-Build|r7crypto Android Build]].

## The layer model

```
Kotlin / Java Activity shell
        │
Android Framework + SDK APIs (Window, Surface, input, lifecycle)
        │
ART (Dalvik is the historical runtime name)
        │
JNI boundary — owned by the Activity/backend, not hand-written per app
        │
lib<app>.so — Rust + eframe + egui
        │
Bionic C library → HAL → Linux kernel
```

Two consequences follow from this picture:

1. The JVM-side shell is unavoidable, but it can be almost empty. It starts an Activity, loads the `.so`, and forwards lifecycle/input events.
2. `egui` never talks to Android directly. `eframe`/`winit` receive those events, turn them into egui input, and render through a GPU backend into the Activity's `Surface`.

## SDK vs NDK

- The **Android SDK** gives the Kotlin/Java side its platform APIs, build tools, emulator images and Gradle tooling.
- The **Android NDK** gives the Rust side compilers, linker, sysroot and headers for Android ABIs. Rust's Android targets use this toolchain through the linker configuration.
- You need both. An SDK-only build cannot load Rust code; an NDK-only build has no Android Activity, manifest, resources or installable package.

`gradlew` orchestrates the Android side. `cargo-ndk` sets the NDK environment for Cargo and places the resulting `.so` files in the `jniLibs/<abi>/` layout that Gradle expects. Gradle then builds an APK for local installs or an Android App Bundle (`.aab`) for Play.

## Activity backends

`eframe` exposes two Android backends:

| Backend | Meaning |
|---|---|
| `android-native-activity` | Older `NativeActivity` host. Text input is weaker. |
| `android-game-activity` | `GameActivity` host with `GameTextInput`. Recommended here. |

"Game" is Android SDK vocabulary, not a claim about the app. `GameActivity` is an AAR that supplies the Java class and the native glue for lifecycle, surface and input events, including the software keyboard. The app should not hand-write JNI methods: the Activity library and `android-activity`/`winit` own that boundary.

The AAR does not bring AppCompat resources transitively. `GameActivity` extends `AppCompatActivity`, so the manifest theme must be an AppCompat descendant and `androidx.appcompat:appcompat` must be an explicit Gradle dependency; the [official AGDK sample](https://github.com/android/games-samples/blob/main/agdk/agdktunnel/app/build.gradle) does exactly that. Without it, resource linking fails with `style/Theme.AppCompat... not found` before any native code runs. Use `smallestScreenSize`, not `smallestSize`, in `configChanges`; AAPT rejects the latter.

If the host refers to `WindowInsetsCompat` directly, declare `androidx.core:core` explicitly. Version `1.13.1` pulls `kotlin-stdlib 1.8.22`, which conflicts with GameActivity's `kotlin-stdlib-jdk7/8 1.6.21` at `checkDebugDuplicateClasses`; `1.9.0` matches AppCompat's transitive version and links cleanly.

The host class is optional: when no host-side behaviour is needed, the manifest can name `com.google.androidgamesdk.GameActivity` from the AAR directly and pass `android.app.lib_name`. A Java or Kotlin subclass is needed when the host must add behaviour; the [sample manifest](https://github.com/android/games-samples/blob/main/agdk/agdktunnel/app/src/main/AndroidManifest.xml) uses its own `.AGDKTunnelActivity` for that reason. Subclassing does not change who loads the `.so` or owns JNI.

One version-specific constraint is worth keeping with the backend choice: in `eframe` 0.37, enabling `accesskit` together with `android-native-activity` is a compile error; `android-game-activity` is the compatible choice. See the [eframe 0.37 source](https://github.com/emilk/egui/blob/0.37.0/crates/eframe/src/lib.rs).

## Other backend paths

| Path | Concrete limitation |
|---|---|
| `cargo-apk` without Gradle | No `.aab`, so the Play/Fastlane path is blocked. Fine for a local prototype, not for shipping. |
| `android-native-activity` | With `eframe` 0.37 + `accesskit`, a compile error. |
| [sagebind/egui-android](https://github.com/sagebind/egui-android) | Its [README](https://github.com/sagebind/egui-android/blob/master/README.md) calls it highly experimental. Its [Cargo.toml](https://github.com/sagebind/egui-android/blob/master/Cargo.toml) uses `egui`/`egui_glow` 0.33 and adds `android_clipboard`, `bincode`, `jni`, `ndk`, `raw-window-handle`, `webbrowser`, `glutin`, `android_logger` and `log-panics`; it is not on crates.io. The [demo](https://github.com/sagebind/egui-android/blob/master/crates/egui-android-demo/Cargo.toml) targets SDK 35, NDK 27.2 and has no arm64 entry. Revisit only after a measured `winit` lifecycle or keyboard defect that this backend fixes. |

## From crate to native library

A crate that targets Android needs a `cdylib` output. Cargo produces `lib<crate_name>.so`; Gradle packages it under an ABI such as `arm64-v8a` or `armeabi-v7a`. The same `rlib` output continues to serve Rust tests and the desktop binary.

The Android entry point is not `main`. It is a native function called by the Activity's glue code; `eframe` passes the Android application handle into `NativeOptions::android_app` and then runs the same `eframe::App` implementation used on desktop. That is what keeps the UI code single-source.

`eframe` 0.37 does not re-export `winit`, so a target-scoped `winit` dependency is needed only to name `winit::platform::android::activity::AndroidApp`. Keep that table after all general `[dependencies]` entries: moving it above an entry such as `image` makes that crate Android-only and breaks the native build. Do not add `android-activity`, `android_logger` or `log` just to reproduce the bridge; `eframe`/`winit` already owns the handle and routes stderr to logcat.

## Three different SDK levels

| Setting | Meaning |
|---|---|
| `minSdk` | Oldest Android version the APK can be installed on. |
| `compileSdk` | SDK API level used at build time; does not change runtime behaviour by itself. |
| `targetSdk` | The behaviour contract the app opts into on newer devices. |

Play sets a moving requirement for `targetSdk` on new apps and updates. Do not hard-code that rule into a general note: check the [current Play target API help](https://support.google.com/googleplay/android-developer/answer/11926878) whenever a target is bumped.

Raising `targetSdk` can also change UI behaviour. Starting with target 35 on Android 15+, apps are displayed edge-to-edge, so status-bar and navigation-bar insets must be handled instead of assuming the system reserves space. See [edge-to-edge layout](https://developer.android.com/develop/ui/views/layout/edge-to-edge). For a `SurfaceView`-backed renderer, `match_parent` is not enough: the view still spans the whole window and content is drawn behind the bars. Apply system-bar and display-cutout insets to the surface rect; the renderer then sees the safe area without hiding system UI. The temporary opt-out used for target 35 is [disabled for target 36 on Android 16](https://developer.android.com/about/versions/16/behavior-changes-16#edge-to-edge), so inset handling is the stable path. Do not gate that handling on API 35: some hosts make the window edge-to-edge on older devices too. `GameActivity` sets `Window.setFormat(TRANSLUCENT)`, so on Android 12 its window frame already covers the full display and the SurfaceView starts at y=0. Applying insets unconditionally is safe because a window that already excludes the bars delivers zero insets.

## 16 KB page size

Historically Android used 4 KB memory pages. Android 15 introduced devices configured for 16 KB pages. Any app that ships native `.so` files must rebuild and package them with 16 KB alignment; 4 KB-aligned binaries can fail to load or be rejected on newer devices.

- NDK r28 and newer produce 16 KB-aligned libraries by default.
- CI runners often export `ANDROID_NDK_HOME` pointing at a preinstalled older NDK. Resolve the pinned SDK path (`$ANDROID_HOME/ndk/<revision>`) before trusting that variable; otherwise a correctly installed r28 can be bypassed silently.
- With NDK r27 or older, add `-Wl,-z,max-page-size=16384` and `-Wl,-z,common-page-size=16384` to the linker.
- AGP 8.5.1+ handles 16 KB zip alignment for uncompressed shared libraries.
- Verify the library with `llvm-objdump -p lib*.so | grep LOAD` (`align 2**14`), the APK with `zipalign -c -P 16 -v 4 app.apk`, and the device with `adb shell getconf PAGE_SIZE` (expected `16384` on a 16 KB test device).

Google Play requires apps targeting API 35+ to support 16 KB page sizes on 64-bit devices; from **1 February 2027**, updates that do not support it cannot be released. See [Support 16 KB page sizes](https://developer.android.com/guide/practices/page-sizes).

## Packaging and distribution

| Target | Artifact | Notes |
|---|---|---|
| Local device | APK | Built by `assembleDebug` / `assembleRelease`; useful for fast iteration. |
| Google Play | signed `.aab` | Uploaded with an upload key; Play App Signing manages the release key. Fastlane `supply` can automate upload. |
| F-Droid | source + build metadata | F-Droid builds from source; keep app metadata shared and do not duplicate version facts. |

Signing is not optional: Android requires every installed APK to be signed. For Play, configure Play App Signing and keep keystores out of the repository. See [app signing](https://developer.android.com/studio/publish/app-signing), [app bundles](https://developer.android.com/guide/app-bundle), [Fastlane supply](https://docs.fastlane.tools/actions/supply/) and [F-Droid documentation](https://f-droid.org/docs/).

Fastlane does not get a user session or a public key. `supply` authenticates with a Google Play service-account JSON key whose account has release-manager access, then uploads the signed AAB you give it. CI decodes that JSON and the upload keystore from secrets at job time; neither belongs in the repository. With Play App Signing, the keystore used by the build is the upload key and Play re-signs the delivered app with the app-signing key.

## Sources

- [Android platform guide](https://developer.android.com/guide/platform)
- [NDK guides](https://developer.android.com/ndk/guides) and [NDK concepts](https://developer.android.com/ndk/guides/concepts)
- [JNI tips](https://developer.android.com/ndk/guides/jni-tips)
- [GameActivity](https://developer.android.com/games/agdk/game-activity) and [get started](https://developer.android.com/games/agdk/game-activity/get-started)
- [GameActivity text input](https://developer.android.com/games/agdk/game-activity/use-text-input)
- [Rust Android platform support](https://doc.rust-lang.org/rustc/platform-support/android.html)
- [eframe documentation](https://docs.rs/eframe/0.37.0/eframe/)
- [cargo-ndk](https://github.com/bbqsrc/cargo-ndk)
- [Android build](https://developer.android.com/build)
- Links above to Play, page size, signing, edge-to-edge, Fastlane and F-Droid.
