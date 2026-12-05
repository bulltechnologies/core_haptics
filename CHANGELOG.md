## 0.0.10

* Engine events no longer crash the app. Core Haptics runs the engine's
  stopped and reset handlers on its own dispatch queue; the Dart callback was
  isolate-local, and the VM aborts the process when such a callback is called
  from another thread ("Cannot invoke native callback outside an isolate").
  The callback is now a `NativeCallable.listener`, so events from any thread
  are queued and delivered on the isolate. It does not keep the isolate alive.

## 0.0.9

* `HapticPlayer.setParameter` now sends Core Haptics' dynamic parameter
  identifiers (`HapticIntensityControl`, `HapticSharpnessControl`, …). It sent
  the event parameter names (`HapticIntensity`, …), which a playing pattern
  does not accept, so live changes such as an intensity ramp had no effect.
  Intensity control scales each event's intensity (0.0–1.0); author the event
  at its loudest and raise the control to ramp up. `sustained` has no dynamic
  counterpart and is now rejected.

## 0.0.8

* Remove unused `dart:typed_data` import.

## 0.0.7

* Use stub on web/WASM, native implementation when `dart:io` is available.

## 0.0.6

* Cross-platform support.
  - On iOS/macOS: Uses native Core Haptics via FFI
  - On Android/Windows/Linux/Web: Falls back to Flutter's `HapticFeedback`
* Added `supportsAdvancedHaptics` property to check if full Core Haptics API is available.
* Advanced features (`HapticEngine.create()`, patterns, players) now throw `HapticsException(notSupported)` on non-Apple platforms with a helpful message.
* Updated documentation with platform support matrix.

## 0.0.5

* Update documentation with Swift Package Manager setup instructions.

## 0.0.4

* Remove `library core_haptics` directive.

## 0.0.3

* Static methods now auto-check `isSupported` and silently no-op on unsupported devices.
* No need to wrap one-liner calls in `isSupported` checks anymore.

## 0.0.2

* Improve documentation.

## 0.0.1

* Initial release with basic Core Haptics API.
