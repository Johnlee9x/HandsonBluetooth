# Repository Guidelines

## Project Structure and Module Organization

HandsonBluetooth is a single-module Android app. Kotlin source lives in `app/src/main/java/com/duylee/handsonbluetooth/`. `MainActivity.kt` loads the XML layout in `app/src/main/res/layout/activity_main.xml`. Keep strings, colors, and themes in `res/values/`, with graphics in `res/drawable/` and launcher icons in `res/mipmap-*/`. Declare app components and permissions in `app/src/main/AndroidManifest.xml`. Module configuration lives in `app/build.gradle.kts`, and dependency versions live in `gradle/libs.versions.toml`.

## Build, Test, and Development Commands

Open the project in Android Studio and install Android SDK 36.1. The Gradle daemon is configured for JDK 21. Keep the machine-specific SDK path in the ignored `local.properties` file.

- `./gradlew :app:assembleDebug` builds the debug APK.
- `./gradlew :app:installDebug` installs it on a connected device or running emulator. Use Android Studio’s Run action to install and launch it.
- `./gradlew :app:testDebugUnitTest` runs local JVM tests.
- `./gradlew :app:connectedDebugAndroidTest` runs instrumented tests on a connected device or emulator running API 24 or later.
- `./gradlew :app:lintDebug` runs Android Lint for the debug variant.

## Coding Style and Naming Conventions

Use four-space indentation and follow the surrounding Kotlin and XML formatting. Use PascalCase for Kotlin types, lowerCamelCase for functions and properties, and lowercase snake_case for Android resource names such as `activity_main`. Add user-facing text to `strings.xml`.

## Testing Guidelines

Place JUnit 4 unit tests under `app/src/test/java/` and AndroidX instrumented tests under `app/src/androidTest/java/`, mirroring the app package. Espresso is available for UI interactions. Name test classes with a `Test` suffix and use descriptive method names such as `addition_isCorrect`. Add regression coverage for behavior changes. The build defines no coverage threshold.

## Commits and Pull Requests

Git history is unavailable in this workspace. Use short, imperative commit subjects. In pull requests, summarize the change, list the checks you ran, link related issues when available, and include screenshots for visible UI changes.
