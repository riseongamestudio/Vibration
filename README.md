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
| Unity 6000.7.0f1 or newer | Unity Hub | Editor and builds |
| [Odin Inspector](https://odininspector.com) 4.1 | By hand from the Asset Store, before this package | Pulse value limits in the Inspector |
| `com.unity.modules.androidjni` | Automatic, built into Unity | Calls Android's `Vibrator` |

The package declares the Android `VIBRATE` permission and the iOS Core Haptics framework. The game declares nothing.

## Installation

Install Odin Inspector first. Then add this to `Packages/manifest.json`. Keep the registries and packages the project already has.

<!-- riseon:self-install -->
```json
{
  "scopedRegistries": [
    { "name": "RiseOn", "url": "https://upm.riseongamestudio.com", "scopes": ["com.riseon"] }
  ],
  "dependencies": {
    "com.riseon.vibration": "4.1.1"
  }
}
```
<!-- /riseon:self-install -->

Git: in Package Manager, choose **Add package from git URL** and enter `https://github.com/riseongamestudio/Vibration.git`.

Local: set the dependency to a `file:` path, `"com.riseon.vibration": "file:D:/path/to/Vibration"`.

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

public sealed class Buzz  {
    public static void Run() {
        Vibration.Play(VibrationLevel.Light);   // a ready-made level
        Vibration.Play(50);                     // one 50 ms pulse at full strength
        Vibration.Play(50, 0.6f);               // one 50 ms pulse at 0.6 intensity

        // Two pulses: 40 ms, a 100 ms pause, then 60 ms.
        Vibration.Play(new VibrationPulse(40), new VibrationPulse(60, 1f, delayMs: 100));
    }
}
```

Create and retain one `VibrationPattern` for repeated use. It is also serializable, so individual pulses can be edited in the Inspector:

```csharp
using RiseOn.Vibration;
using UnityEngine;

public sealed class HitFeedback : MonoBehaviour {
    [SerializeField] private VibrationPattern hit;   // edit it in the Inspector

    public void Hit() => Vibration.Play(hit);
}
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
