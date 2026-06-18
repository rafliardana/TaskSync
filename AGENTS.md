# AGENTS.md

## Project snapshot
- Android app in Kotlin, single-module `:app`, package `com.example.tasksync`.
- Current app shape is intentionally minimal: one launcher activity (`app/src/main/java/com/example/tasksync/MainActivity.kt`) inflates `R.layout.activity_main`.
- UI is XML-based, not Compose. The starter screen is `app/src/main/res/layout/activity_main.xml` with a centered `TextView`.

## Architecture and data flow
- Entry point: `AndroidManifest.xml` declares `.MainActivity` as the `MAIN`/`LAUNCHER` activity.
- `MainActivity` uses `enableEdgeToEdge()` and applies window insets to the root view id `@+id/main`; keep that id in sync if you replace the layout root.
- Theme and app metadata come from resources (`@style/Theme.TaskSync`, `@string/app_name`), so prefer resource-based updates over hardcoded values.

## Dependency and build conventions
- Gradle Kotlin DSL is used everywhere (`*.kts`), with versions centralized in `gradle/libs.versions.toml`.
- `build.gradle.kts` in the root only declares plugins; module-level dependencies live in `app/build.gradle.kts`.
- `dependencyResolutionManagement` in `settings.gradle.kts` uses `RepositoriesMode.FAIL_ON_PROJECT_REPOS`, so add repositories only there.
- When adding libraries, add the version/plugin alias in `gradle/libs.versions.toml` first, then reference the alias in `app/build.gradle.kts`.

## Developer workflow
- Use the Gradle wrapper from the repo root: `gradlew.bat build`, `gradlew.bat test`, `gradlew.bat connectedAndroidTest`, `gradlew.bat installDebug`, `gradlew.bat clean`.
- For local UI debugging, run the app from Android Studio or install a debug build and launch the single activity.
- The project targets SDK 36, min SDK 24, Java 11 / Kotlin JVM target 11 (`app/build.gradle.kts`).

## Testing
- Unit tests live under `app/src/test/java/...` and currently use JUnit 4 (`ExampleUnitTest.kt`).
- Instrumented tests live under `app/src/androidTest/java/...` and use `AndroidJUnit4` + Espresso dependencies (`ExampleInstrumentedTest.kt`).

## Code/style patterns to preserve
- Keep package names aligned with `com.example.tasksync` unless you intentionally rename the app namespace.
- Prefer AndroidX components already in use: `AppCompatActivity`, `ConstraintLayout`, `androidx.activity.enableEdgeToEdge`, `ViewCompat`/`WindowInsetsCompat`.
- Resource IDs are simple and descriptive (`main`, `app_name`); if you rename them, update all references together.

## Guidance for future changes
- This repo currently has no existing `README.md` or agent-instructions files; treat this document as the source of local AI guidance.
- Before large changes, inspect `MainActivity.kt`, `activity_main.xml`, `AndroidManifest.xml`, and `app/build.gradle.kts` together because they define the app’s startup path and runtime wiring.

