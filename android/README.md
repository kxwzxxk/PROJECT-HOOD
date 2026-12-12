# Android / APK preparation

Demo 0.9 remains a browser build for Acode Preview. A Capacitor configuration and `www/index.html` web entry point are included as preparation for Version 1.0; this is **not** a generated native Android project and no APK is included.

Planned build workflow in a Node.js + Android SDK environment:
1. Install compatible stable versions of `@capacitor/core`, `@capacitor/cli`, and `@capacitor/android`.
2. Run `npx cap add android` once to generate the native project.
3. After web changes, run `npx cap sync android`.
4. Open the generated `android/` project in Android Studio, configure app icon/orientation/permissions, then build and test a debug APK.
5. Test touch input, audio policy, pause/resume, safe areas, memory use, and performance on several Android devices before release.

The native build requires external tooling and has not yet been executed in this archive.
