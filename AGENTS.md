# Tennis Referee App
Idle as of 2027-01-01. Court officials import orders of play, manage timers, scores and violations, and review match history on Android.
README.md lists current features. Compare the original docs/plans/2026-02-25-mvp-android-foundation.md with docs/mechanics before changing match rules.
Use JDK 17 and Android Studio with SDK 34. Run ./gradlew assembleDebug and launch the app module on a device or emulator.
Run ./gradlew testDebugUnitTest. Load a preloaded order, record a score and reopen history to verify persistence.
A not-before time is only a lower bound. Check player availability too. Preserve existing Room data when changing schemas.
Use Android Studio to generate a signed release bundle with the distribution key. No automated publishing workflow is present.
