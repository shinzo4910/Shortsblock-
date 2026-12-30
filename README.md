# ShortsBlock (Android MVP)

A Kotlin Android Studio starter project that uses an AccessibilityService to detect accessibility nodes in the official YouTube app and cover matching Shorts-labelled elements with opaque overlays.

## Build
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder as an existing Android Studio project.
3. Let Gradle sync.
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Run the `app` configuration.

## Enable
1. Open ShortsBlock on the phone.
2. Tap **Enable ShortsBlock**.
3. In Android Accessibility settings, find ShortsBlock under installed/downloaded services and enable it.
4. Return to YouTube and test.

## Important limitations
- This is an MVP, not a guaranteed complete blocker. YouTube's UI/accessibility labels vary by version, region, language and A/B test.
- It covers nodes whose text, content description or view ID contains Shorts-related terms. It may miss unlabeled thumbnails, and may cover unrelated elements containing the word "Shorts".
- The first version does not inspect or intercept YouTube network traffic, and cannot guarantee that every Shorts URL is blocked.
- Android accessibility services are powerful. This service is scoped in code to `com.google.android.youtube`, does not upload data, and does not record screen contents.
- Test on a device before relying on it. Accessibility-based UI blocking may need updates when YouTube changes.
