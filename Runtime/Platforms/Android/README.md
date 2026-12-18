# Android

[← RiseOn.Vibration](../../../README.md)

## Package integration

Maintainers must retain `[assembly: AlwaysLinkAssembly]` in [AssemblyInfo.cs](AssemblyInfo.cs). UnityLinker can strip an unreferenced platform assembly when installed as a package, even with Minimal stripping; the game would then call `Vibration.Play` without producing vibration.

For IL2CPP builds, check the `RiseOn.Vibration.Android` DLL under `Library/Bee/artifacts/Android/ManagedStripped/` and the `AndroidVibration` bootstrap in the generated C++ to confirm the platform code remains in the build.

## Measurements and effect selection

Game optimization must account for vibration service latency. Measurements on Samsung A30s (Android 11) were 4–60 ms per `Vibrator.vibrate` call, with more than 150 ms including first-call startup. These are measurements for that device, not a guarantee for every device; calling the service on the main thread stalls a frame for that duration.

Tune vibration on the target device. Manufacturers determine the strength ordering of system `TICK`, `CLICK`, and `HEAVY_CLICK` effects. On Oppo CPH2121 (Android 12), `CLICK` ran for 34 ms without a perceptible effect, while `TICK` was perceptible; this is why the package uses timed pulses instead.

On Oppo CPH2121 without amplitude control, a 20 ms pulse was barely perceptible and 30 ms produced a very light vibration. Pattern designers must also test devices without amplitude control: these distinguish only duration, and every pulse with positive intensity runs at full strength.

## Device verification

Integrators run the main README sample on a physical device with vibration hardware, checking all three levels, patterns, and the game's vibration switch. `VIBRATE` is a normal permission granted at installation; players receive no permission dialog.
