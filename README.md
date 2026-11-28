# TunnelFever iOS

iOS port of TunnelFever, a C++ OpenGL ES game. A SwiftUI app hosts the game engine, which is shared with the Android version, and adds Firebase, Google Mobile Ads and StoreKit in-app purchases.

## Project layout

| Path | What it is |
|---|---|
| `TunnelFever/` | SwiftUI app: `OpenGLView.swift` (OpenGL ES 3 view and render loop), `TouchLocatingView.swift` (touch input), `AdView.swift` / `InterstitialView.swift` (AdMob), `PurchaseView.swift` (StoreKit), `AppDelegate.swift` (Firebase setup) |
| `GameBridge.h/.mm`, `swift_call.h`, `TunnelFever-Bridging-Header.h` | Objective-C++ bridge between Swift and the C++ engine |
| `cpp/` | Game engine source (scenes, renderers, obstacles, audio), plus the bundled `bullet/` physics and `glm/` math libraries. Some Android-only files (`android_*`, `jni_util.cpp`) are kept here but not built for iOS. |
| `cpp/data/` | Data compiled into the engine (`.inl` geometry, animation, strings, shaders) |
| `assets/` | Shaders and textures copied into the app bundle |
| `TunnelFeverCPP/` | CMake project that builds the engine as a static library (`libTunnelFeverCPP.a`) plus Bullet (`BulletDynamics`, `BulletCollision`, `LinearMath`) |
| `TunnelFeverCPP/stubs/` | `apple_compat.h` (force-included) and stub Firebase GMA headers. The engine includes these headers, but ads on iOS go through Swift. |
| `Pods/`, `Podfile` | CocoaPods dependencies (Firebase, Google Mobile Ads), committed to the repo |
| `TunnelFeverConfig.storekit` | StoreKit test config for local IAP testing (consumable `life_heart_572023`) |

## Requirements

- macOS with Xcode (iOS deployment target is 15.0)
- CMake 3.19+ and Ninja: `brew install cmake ninja`
- CocoaPods, only needed if you change the `Podfile`
- **Firebase C++ SDK** headers. The path is hard-coded in [TunnelFeverCPP/CMakeLists.txt](TunnelFeverCPP/CMakeLists.txt):
  ```cmake
  set(FIREBASE_INCLUDE_DIR "/Users/mac/firebase_cpp_sdk/include")
  ```
  If your SDK is somewhere else, edit this line before running setup.

## Getting started

1. Build the C++ engine (run once after cloning, and again whenever engine code changes):
   ```sh
   ./setup.sh
   ```
   This does the following:
   - generates `TunnelFeverCPP/build/TunnelFeverCPP.xcodeproj`, which the workspace references so you can browse engine code in Xcode
   - builds the engine and Bullet libraries with Ninja for the **iOS Simulator (arm64)** into `TunnelFeverCPP/build-iphonesimulator/`
   - builds the same libraries for **iOS devices (arm64)** into `TunnelFeverCPP/build-iphoneos/`

2. Open **`TunnelFever.xcworkspace`**, not the `.xcodeproj`, then build and run the `TunnelFever` scheme.

The app target links the prebuilt libraries from `TunnelFeverCPP/build-$(PLATFORM_NAME)/$(CONFIGURATION)`. Xcode does **not** rebuild the engine for you. After editing anything in `cpp/`, rebuild it:

```sh
cmake --build TunnelFeverCPP/build-iphonesimulator --target TunnelFeverCPP --config Debug
cmake --build TunnelFeverCPP/build-iphoneos        --target TunnelFeverCPP --config Debug
```

### Release / Archive builds

`setup.sh` only builds the `Debug` configuration. Before you archive or build in Release, build the device libraries in Release too:

```sh
cmake --build TunnelFeverCPP/build-iphoneos \
  --target TunnelFeverCPP BulletDynamics BulletCollision LinearMath --config Release
```

## CocoaPods

`Pods/` is committed, so you don't need `pod install` just to build. If you change the `Podfile`, run `pod install`. The `post_install` hook patches several pods so they build with recent Xcode versions (Xcode 15 and newer, including Xcode 26): the `DT_TOOLCHAIN_DIR` rename, BoringSSL-GRPC compiler flags, gRPC-Core template warnings and FirebaseAuth `xros` availability.

## Testing in-app purchases

To test purchases locally, select `TunnelFeverConfig.storekit` under **Scheme → Run → Options → StoreKit Configuration**.
