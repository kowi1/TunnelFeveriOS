# TunnelFever iOS

iOS port of TunnelFever, a C++ OpenGL ES game. A SwiftUI app hosts the game engine, which is shared with the Android version, and adds Google Mobile Ads and StoreKit in-app purchases.

## Project layout

| Path | What it is |
|---|---|
| `TunnelFever/` | SwiftUI app: `OpenGLView.swift` (OpenGL ES view and render loop), `TouchLocatingView.swift` (touch input), `AdView.swift` / `InterstitialView.swift` (AdMob), `PurchaseView.swift` (StoreKit) |
| `test-wrapper.h/.mm`, `swift_call.h`, `TunnelFever-Bridging-Header.h` | Objective-C++ bridge between Swift and the C++ engine (`testWrapper` class) |
| `Test.cpp/.hpp` | Standalone OpenGL ES test renderer (a spinning cube) used by the wrapper |
| `cpp/` | Game engine source (scenes, renderers, obstacles), plus the bundled `glm/` math library and `cpp/CMakeLists.txt` |
| `cpp/data/` | Data compiled into the engine (`.inl` geometry, strings, shaders) |
| `cpp/assets/` | Shaders and textures copied into the app bundle |
| `Pods/`, `Podfile` | CocoaPods dependencies (Google Mobile Ads), committed to the repo |
| `TunnelFeverConfig.storekit` | StoreKit test config for local IAP testing |

Firebase is currently disabled: there are no Firebase pods, and `FirebaseApp.configure()` is commented out.

## Requirements

- macOS with Xcode (iOS deployment target is 15.0)
- CMake: `brew install cmake`
- **Firebase C++ SDK.** `cpp/CMakeLists.txt` calls `add_subdirectory()` on it, so CMake fails if the SDK is missing. The path is hard-coded:
  ```cmake
  set(FIREBASE_CPP_SDK_DIR /Users/admin/firebase_cpp_sdk)
  ```
  Change this line to point to your copy of the SDK, for example `~/firebase_cpp_sdk`.

## Getting started

The app target links `libgame.a` and `libglm.a` from a CMake-generated Xcode project at `cpp/build/Project.xcodeproj`. That project is not committed (`build/` is gitignored), so generate it first:

```sh
cmake -S cpp -B cpp/build -G Xcode \
  -DCMAKE_SYSTEM_NAME=iOS \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5
```

`-DCMAKE_POLICY_VERSION_MINIMUM=3.5` is required with CMake 4.x, because `cpp/CMakeLists.txt` declares `cmake_minimum_required(VERSION 3.4.1)`.

Then open **`TunnelFever.xcworkspace`**, not the `.xcodeproj`, and build and run the `TunnelFever` scheme. The app target uses `libgame.a` and `libglm.a` from `cpp/build/Project.xcodeproj`.

Re-run the `cmake` command whenever you add or remove files in `cpp/CMakeLists.txt`.

## CocoaPods

`Pods/` is committed, so you don't need `pod install` just to build. If you change the `Podfile`, run `pod install`.

## Testing in-app purchases

To test purchases locally, select `TunnelFeverConfig.storekit` under **Scheme → Run → Options → StoreKit Configuration**.
