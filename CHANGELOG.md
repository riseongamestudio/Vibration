# Change log

All significant changes to `com.riseon.vibration` are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with [Semantic Versioning](https://semver.org/).

## [4.1.1] - 2026-12-25

- Android: the app no longer asks for the phone state permission and the two storage permissions. The library did not name its Android versions, so the build added them. Only `VIBRATE` stays.

## [4.1.0] - 2026-12-23

- A NaN or infinite intensity and an undefined level throw `ArgumentException`.
- `Vibration.Enabled` returns to true on each Play when the Editor skips the domain reload.
- The Android library compiles with the game's own SDK version, so a fresh Unity install needs no extra Android platform.

## [4.0.1] - 2026-12-19

### Changed

- Target Unity 6000.7 and require the single ODIN_INSPECTOR_4_1 define.

## [4.0.0] - 2026-12-17

- **Breaking:** Unity 6000.7.0f1 is now the minimum supported Editor version.

## [3.1.2] - 2026-12-16

### Changed

- Installation examples target `com.riseon.vibration@3.1.2`; package documentation is now in English. Package ID, namespace, assembly names, public API and serialized fields remain unchanged.

### Fixed

- Android ignores undefined `VibrationLevel` values before queuing work, matching iOS. An invalid cast can no longer replace a pending valid request or reach the worker as an invalid array index or empty waveform.


## [3.1.1] - 2026-12-09

- Released version headings no longer carry proposal labels.

## [3.1.0] - 2026-12-07

### 3.1.0

- Maintainers keep tooling `.meta` files outside Git following PackageTemplate; package asset metadata remains tracked.
- Developers read `Vibration.IsSupported` before offering vibration controls; desktop/WebGL log one initialization error and Play calls do not invoke native APIs. Editor game testing still works without vibration effects.

## [3.0.0] - 2026-12-03

### Fixed

- Launcher, lint, and release use the same tooling revision; the validator checks metadata/GUIDs at `.androidlib` plugin roots.

### Shared tooling alignment

- Launcher, checklist, and lint/release workflows share a UPM revision with SHA/digest verification. Developers run `python tools/riseon.py check` as described in CONTRIBUTING; the source repository excludes tooling from package archives.
- Users can find the source repository in package metadata and install the manifest version shown in README examples. Maintainers check C# bytes in the worktree, Git blobs, and archive before release; versions remain unchanged until the release step.

### Changed

- API consumers create pulses through the `VibrationPulse` constructor or edit serialized fields in the Inspector. The `DelayMs`, `DurationMs`, and `Intensity` getters are reserved for the package's platform assemblies. Games reading these getters must retain their own configuration values before creating a pulse; serialized field names, types, ordering, and values are unchanged.
- Each pulse's Inspector uses Odin value limits; the constructor still clamps duration, delay, and intensity for pulses created in code.
- Platform READMEs describe device measurements, limitations, and build checks; sample comments are in English.
- The Android initialization helper is a static local function inside its worker caller.

### Fixed

- Games can play a pattern again after a Core Haptics engine creation failure: the next call attempts engine creation again and logs retain `NSError`. Only devices without Core Haptics support substitute system impacts for patterns.

## [2.0.1] - 2026-11-20

### Changed

- Require Unity 6000.3, the development version. `package.json` declares `unity`, preventing installation in older Unity projects.

## [2.0.0] - 2026-11-20

### Changed

- Require Odin Inspector like every RiseOn package: all assemblies compile only with `ODIN_INSPECTOR_4_1`; missing Odin produces one error from `RiseOn.Vibration.Requirements`. The package does not call Odin APIs; this shared rule gives all packages the same installation requirements.
- Rename the iOS assembly and namespace to `RiseOn.Vibration.IOS`, and native functions to `ROVibrationPlayLevel` and `ROVibrationPlayPattern`. Update asmdef references to `RiseOn.Vibration.iOS` accordingly.

## [1.0.1] - 2026-11-09

### Fixed

- Android `Vibration.Play` no longer blocks the main thread. All Java calls, including initialization, run on a dedicated background thread; `Play` records the request and returns. Previously each call waited 4–60 ms for the vibration service on Samsung A30s, with more than 150 ms on the first call. When requests arrive rapidly, a new request replaces one that has not yet run.

## [1.0.0] - 2026-09-25

Initial release.

### Added

- `Vibration.Play` overloads for predefined `VibrationLevel` values (`Light`, `Medium`, `Heavy`), a pulse with duration/intensity, `VibrationPulse` sequences, and serializable `VibrationPattern`; the `Vibration.Enabled` switch.
- Android implementation using `Vibrator`, with the package declaring `VIBRATE`, and iOS implementation using UIKit for predefined levels and Core Haptics for pulses.
- MIT license.
