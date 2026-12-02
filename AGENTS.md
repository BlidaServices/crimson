# AGENTS.md — CrimsonFeed

Native Android RSS reader: Kotlin, Jetpack Compose, Room, Retrofit/OkHttp, KSP. MVVM + Repository.
Builds on a headless Debian machine with ~3.7GB RAM; never suggest Android Studio or GUI steps.

## Build Instructions (STRICT)
1. FORBIDDEN: NEVER run any build command yourself. Provide the command for me to run manually.
2. When I ask you to build, or after you finish modifying code, you MUST analyze if the changes require new dependencies (new libraries in build.gradle.kts).
3. When I ask for a build, ALWAYS give me this exact command to run manually (not any previous variant):
   `./gradlew assembleRelease -x minifyReleaseWithR8 -x lintVitalRelease -x lintVitalAnalyzeRelease --offline --build-cache --no-daemon --console=plain`
4. This command skips R8/minify and the release lint-vital tasks for speed; use it as the default build command.
5. If the changes require new dependencies that are not cached, tell me to enable internet first, then provide the same command without `--offline`.
6. Always let me run the command myself; never execute it.

## Build & verify
- SDK: set `sdk.dir` in a local, gitignored `local.properties`.
- JDK: use JDK 17 (no `org.gradle.java.home` pin in `gradle.properties`).
- Gradle 9.3.1 is provided by the wrapper (first build needs internet to download it).
- The build commands above are for the user to run manually (see Build Instructions (STRICT)); do not execute them yourself.
- Release builds normally run R8/minify and resource shrinking (`isMinifyEnabled`/`isShrinkResources` are `true`), but the default command above skips R8 and lint-vital. Expect ~2 min.
- Tests are Robolectric + Compose UI tests (`app/src/test/java/com/example/`); they need network access on first run to resolve Robolectric Android artifacts.
- If new libraries are truly needed, ask the user to enable internet first, then rebuild.

## Secrets / API keys
- The secrets plugin **is** applied (`libs.plugins.secrets` in `app/build.gradle.kts`), but keys are injected via `buildConfigField` dummy values, not resolved from `.env`.
- Runtime key priority in `AppSettings` (`data/model/AppModels.kt`): user override -> `BuildConfig` value -> ignored placeholder (`MY_*`). Add new keys as `buildConfigField`; do not rework the secrets setup.
- `.env` exists but is gitignored and has duplicate keys; it is not a reliable source of truth.

## Build config quirks
- `compileSdk 36.1`, `minSdk 24`, `targetSdk 36`; AGP 9.1.1, Kotlin 2.2.10, Compose BOM 2024.09.00.
- `namespace = "com.example"` but `applicationId = "com.aistudio.applet.lqgvcd"` — keep package paths under `com.example`.
- Signing is mandatory for installs/updates: release uses `my-upload-key.jks`, debug uses `debug.keystore`. Do not remove the `signingConfig` lines in `app/build.gradle.kts`.
- Firebase/Google Services is applied with a `WARN` missing-services strategy and no `google-services.json`; Firebase deps are commented out. Don't assume Firebase works.
- `app/build.gradle.kts` defines `archiveReleaseApk` and `stageProtectedRelease`. They write APKs/zips/HTML to absolute paths (including `/.aistudio/...` outside the repo) and hardcode `v4.9` filenames. Don't run them casually; update version strings there when bumping the app.

## Repository / CI
- Active remote is `https://github.com/BlidaServices/crimson` (public); `origin` points here. The old repository `BlidaServices/CrimsonFeed` is forgotten: never touch, inspect, push to, or delete anything there.
- `.github/workflows/build-release.yml` runs on `workflow_dispatch` only. When I ask, you may trigger and watch this remote GitHub Action with `gh`; local Gradle builds are still forbidden for you to run.
- The workflow publishes one fixed release tag `latest` (old release/tag and APK asset are deleted first, so only `app-release.apk` remains). Do not switch back to per-run tag names.
- Build notifications go to ntfy topic `crimsonfeed`: title `نجح البناء ✅`, body `تم بناء crimson بنجاح`, plus a `تثبيت` button pointing to the `latest` APK download URL. Keep that format and topic.

## Codebase map
- Entry: `MainActivity` -> `ui/CrimsonFeedApp.kt` (nav/scaffold) -> `ui/viewmodel/MainViewModel.kt`.
- Data: `data/repository/RssRepository.kt` (sync/parse), `data/local/*` (Room), `data/remote/*` (Gemini, DeepL, Telegram, SmartRssParser), `data/backup`, `data/opml`, `data/preferences/SettingsRepository.kt`.
- Large god-files to expect: `RssRepository.kt` (~2.3k lines), `MainViewModel.kt` (~2.1k), `CrimsonFeedApp.kt` (~1k). Read the relevant section before editing.
- Room DB is at version 14 with migrations for every prior version plus `fallbackToDestructiveMigration(true)`. When changing entities, add a new `Migration` and bump the version instead of relying on destructive fallback.
- UI is Compose with `testTag` hooks used heavily by Robolectric tests (e.g. `btn_saved_cycle_layout`, `btn_notifications_cycle_layout`). Preserve existing tags when refactoring.

## Conventions
- Keep changes minimal and direct; no long explanations.
- No comments unless asked.
- App UI mixes English string resources with Arabic/RTL content; don't hardcode direction assumptions.

## 🚫 Critical Off-Limits (DO NOT TOUCH)
1. NEVER delete, modify, or move any directories or files inside `~/.gradle/` or `~/.android/`. These are crucial caches (modules-2 and wrapper/dists) that took hours to download and are needed for fast offline builds. Treat them as read-only.
2. NEVER run `./gradlew clean` unless I explicitly ask for it, as it destroys the build cache we rely on for speed.
3. NEVER create, modify, or delete files outside the project root directory (the current workspace root). This includes the old `BlidaServices/CrimsonFeed` repository — forget it entirely.
4. If a task requires modifying build configuration (like build.gradle.kts), warn me first and ask for permission.
