# RiseOn.Vibration

Short vibrations for Android and iOS through one static class: choose a predefined level or define individual pulses.

Package `com.riseon.vibration`, namespace `RiseOn.Vibration`. Apart from Odin, the package uses only built-in Unity modules.

## Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Overview](#overview)
- [Quick start](#quick-start)
- [Components](#components)
- [Change log](#change-log)
- [License](#license)

## Requirements

| Dependency | Installation | Purpose |
|---|---|---|
| Unity 6000.7.0f1 | Unity Hub | Version used for development |
| [Odin Inspector](https://odininspector.com) | Install a licensed copy manually from the Asset Store | Draw pulse value limits in the Inspector |
| `com.unity.modules.androidjni` 1.0.0 | Installed through `package.json`, included in Unity | Call Android's `Vibrator` |

Odin is unavailable on UPM; install it in the project first. Without Odin, the project reports an error from `RiseOn.Vibration.Requirements`.

The package declares Android's `VIBRATE` permission and the iOS Core Haptics framework; integrators need no additional project declarations.

## Installation

**RiseOn registry** (recommended): add the RiseOn registry with scope `com.riseon` to `Packages/manifest.json`, then add the package:

<!-- riseon:self-install -->
```json
{
  "scopedRegistries": [
    {
      "name": "RiseOn",
      "url": "https://upm.riseongamestudio.com",
      "scopes": ["com.riseon"]
    }
  ],
  "dependencies": {
    "com.riseon.vibration": "4.0.1"
  }
}
```
<!-- /riseon:self-install -->

**Git URL**: *Package Manager → + → Add package from git URL*:

```text
https://github.com/riseongamestudio/Vibration.git
```

**Local directory**: `"com.riseon.vibration": "file:D:/path/to/Vibration"`.

## Overview

Both Android and iOS support two call styles:

- **Predefined levels**, `VibrationLevel`: `Light`, `Medium`, `Heavy`. These correspond to the three system impact levels on iOS and three package-defined pulses on Android.
- **Custom pulses**: a pulse with duration and intensity, or a sequence of `VibrationPulse` values in a `VibrationPattern`. Each pulse has an initial delay, a duration in milliseconds, and intensity from 0 to 1.

| Platform | Predefined levels | Pulses and patterns |
|---|---|---|
| Android | Package-defined waveforms that retain the intended strength ordering across devices | Waveforms matching the pulses |
| iOS | System impacts (`UIImpactFeedbackGenerator`) | Core Haptics from iPhone 8; iPhone 7 substitutes one impact per pulse |
| Editor and other platforms | No effect | No effect |

Devices without vibration hardware, including most tablets and iPads, also produce no effect. Many Android devices cannot control amplitude: all pulses run at full strength and differ only in duration.

Each platform has its own assembly and registers with `Vibration` at startup; the main assembly contains only the API.

Developers read `Vibration.IsSupported` to hide vibration controls on desktop/WebGL. Unsupported Players log one error during initialization; Play calls do not invoke native SDKs. Editor testers can continue playing with vibration having no effect.

## Quick start

```csharp
using RiseOn.Vibration;

Vibration.Play(VibrationLevel.Light);   // A ready-made level
Vibration.Play(50);                     // One 50 ms pulse at full strength
Vibration.Play(50, 0.6f);               // One 50 ms pulse at 0.6 intensity

// Two pulses: 40 ms, a 100 ms pause, then 60 ms.
Vibration.Play(new VibrationPulse(40), new VibrationPulse(60, 1f, delayMs: 100));
```

Create and retain one `VibrationPattern` for repeated use. It is also serializable, so individual pulses can be edited in the Inspector:

```csharp
[SerializeField] VibrationPattern hit;

Vibration.Play(hit);
```

`Vibration.Enabled` enables or disables all vibrations and defaults to enabled. The package does not persist it: the game reads its own settings at startup and assigns the value. Call every method from the main thread.

## Components

| Component | Assembly | Purpose | Details |
|---|---|---|---|
| `Vibration`, `VibrationLevel`, `VibrationPulse`, `VibrationPattern` | `RiseOn.Vibration` | Shared API | This README |
| Android | `RiseOn.Vibration.Android` | Vibrate through `Vibrator`, converting every call style to a waveform | [Android](Runtime/Platforms/Android/README.md) |
| iOS | `RiseOn.Vibration.IOS` | Vibrate through UIKit and Core Haptics | [iOS](Runtime/Platforms/iOS/README.md) |

## Change log

See [CHANGELOG.md](CHANGELOG.md).

## License

MIT; see [LICENSE.md](LICENSE.md).
