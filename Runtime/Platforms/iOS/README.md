# iOS

[← RiseOn.Vibration](../../../README.md)

## Plugin maintenance

Keep native `__Internal` declarations in the separate iOS assembly. IL2CPP links these functions for iOS and WebGL; sharing the assembly would cause linker failures on platforms without the native plugin.

Retain `[assembly: AlwaysLinkAssembly]` in [AssemblyInfo.cs](AssemblyInfo.cs) so UnityLinker preserves the bootstrap when installed as a package. In Xcode builds, check that CoreHaptics is linked and [ROVibration.mm](ROVibration.mm) belongs to the target.

## Device and system limitations

Pattern designers test on the target iPhone. iPhones with Core Haptics preserve pulse duration; iPhone 7 produces one impact at the start of each pulse without preserving duration. iPads and iPhone 6s or earlier lack this vibration hardware.

When the game does not vibrate, testers check *System Haptics* in Settings → Sounds & Haptics and whether the app is recording audio. Core Haptics initialization errors retain `NSError` in the Xcode log; play the pattern again after the error condition clears to verify engine recreation.

## Before release

Release maintainers compile Obj-C++ with Xcode on Mac and run the main README sample on a physical iPhone. Check Core Haptics devices and devices with system impacts only, including an engine creation failure followed by a successful subsequent play. C# compilation on Windows does not verify the native plugin or vibration feel.
