# environment_notes.md

- OS + version:            macOS 26.5.2 (build 25F84)
- Host CPU architecture:   arm64 (Apple Silicon)
- JDK:                     openjdk version "17.0.21.1" 2026-11-17 (Eclipse Temurin-17.0.21.1+2)
- Android platform:        android-36 (revision 2)
- Build-tools:             36.0.0
- System image:            system-images;android-36;google_apis;arm64-v8a (revision 7)
- AVD name:                Pixel_6 (device pixel_6, 2048 MB RAM, created by ./scripts/setup-emulator.sh)
- Node.js:                 v25.9.0
- Appium:                  2.16.2
- uiautomator2 driver:     uiautomator2@3.9.8 [installed (npm)]
- APK build variant:       stableDebug (app/build/outputs/apk/stable/debug/app-stable-debug.apk)
- Test run command:        bash ./scripts/run-suite.sh --tests tests.RideAndHistoryE2ETest
                           ./gradlew :api-tests:test --rerun --tests tests.ApiSmokeTest
- Allure CLI:              2.43.0
- Date of setup:           2026-12-14

Additional:
- Android Emulator:        37.3.10
- Platform-tools:          37.0.3
- Gradle (wrapper):        9.5.1
- Environment doctor:      ./scripts/bootstrap.sh → Passed: 14, failed: 0
- Smoke results:           RideAndHistoryE2ETest PASSED; ApiSmokeTest PASSED
