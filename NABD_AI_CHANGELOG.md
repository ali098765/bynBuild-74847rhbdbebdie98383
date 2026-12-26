# Nabd AI – changes applied to the supplied project

This is an in-place update of the supplied `bynBuild-procedure-main` project. The existing audio, Gemini Live, floating-caption, transcript, settings, and Quick Settings implementations have been retained rather than replaced with a new application.

## Updated

- Android application ID: `com.nabdai.translator`.
- Project name: `NabdAI`.
- App label and notification branding: `نبض الترجمة`.
- Build targets: compile/target SDK 35, minimum SDK 29, Java 17, version 1.0.0.
- Kotlin 2.0.21, Compose compiler plugin, serialization plugin, Compose BOM and Material 3 dependencies are configured alongside the original UI dependencies.
- Debug and release builds are non-minified; release uses the debug signing key so GitHub Actions can produce an installable APK without a custom keystore.
- GitHub Actions builds on pushes to `main`/`master` and on manual dispatch, then uploads the APK as an artifact.
- Arabic is the default application locale and the initial translation target; the previous Chinese default and implicit two-way pairing were removed for new/default settings.
- Gemini API key storage now uses Android Keystore-backed `EncryptedSharedPreferences`, migrating the old plaintext preference when possible and retaining a compatibility fallback for devices where Keystore setup fails.
- System audio capture excludes Nabd AI's own UID to reduce feedback loops.
- Audio processing now applies a gentle 75 Hz high-pass filter before adaptive quiet-speech gain and the existing soft limiter.
- Silence warning threshold is set to approximately 6 seconds (about 60 x 100 ms chunks).
- Gemini WebSocket client ping interval is 20 seconds and connect timeout is 12 seconds.
- Added Nabd AI adaptive launcher icons and a dedicated status-bar icon.

## Important implementation notes

- The supplied project uses its existing Android Views/ViewBinding UI. Compose and Material 3 build support has been added, but the existing screens have not been rewritten into a new Compose application; keeping the supplied project intact was prioritized.
- Android playback capture remains subject to each source app's capture policy and DRM restrictions. It cannot capture protected playback that Android/the source app blocks.
- The requested model identifiers and any Google voice-catalog endpoint must be verified against the API models and features enabled for the user's Google project. The app does not fabricate access to unavailable models or a nonexistent 2,000-voice catalog.
- A full Android Gradle build could not be run in this environment because no Android SDK/Gradle installation was available and the Gradle distribution could not be downloaded. XML resources were parsed successfully; the GitHub Actions workflow is configured to perform the actual SDK build and APK signature check.
