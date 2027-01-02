# OPPADOT source changes

- App display name remains `OPPADOT` in the active app build configurations.
- Accent color and the Settings switch tint are purple.
- Package manager picker contains Sileo, Zebra, and `Cydia*`.
- `Cydia*` is intentionally marked experimental. The supplied Cydia 1.1.28~b14 package is an old `iphoneos-arm` package with legacy dependencies and has not been validated for Dopamine rootless.
- The bootstrapper deliberately skips package entries marked `Experimental`, so selecting Cydia cannot cause the jailbreak bootstrap to attempt an incompatible install. Sileo and Zebra retain the original installation path.

This is a modified source tree, not a compiled or signed IPA. Build and device testing require a compatible macOS/Xcode environment. Cydia remains unavailable for installation until a rootless-compatible package and all dependencies are verified.
