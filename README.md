# NEXCAM

A native Android camera and video creator. Kotlin, Jetpack Compose, CameraX, Media3 and ML Kit.
Black-and-blue UI, 16 languages (English, Bengali, Hindi and more, with right-to-left support), no login, everything runs on the device.
Every library used is free and open source. AdMob is wired in with Google's test ids.

> **Status: not yet compiled.** The code was written without access to the Android SDK
> and Maven, so it has not been built or run. Kotlin syntax, XML, and string resources were
> checked, and the riskiest API calls (dual camera, Media3 export) were checked against the
> upstream library sources. Expect to fix a handful of small compile errors on your first
> build. See "If the first build fails" below.

---

## 0. Beginner quick start: get an APK for free

**Only have a phone?** Read `README_BN.md` (Bengali, phone-only build with GitHub Actions).

See section 10 for two free routes (Android Studio on your PC, or GitHub's free build servers). Section 1 below is the detailed Android Studio setup.

## 1. Set up (about 30 minutes, all free)

1. **Install Android Studio** (current stable release, free): https://developer.android.com/studio
   It bundles JDK 17, which this project needs.
2. **Open the project:** *File > Open* and pick the `NEXCAM` folder.
   Studio reads `gradle/wrapper/gradle-wrapper.properties` and downloads Gradle 8.9 by itself.
3. **Install the SDK:** if Studio prompts, accept *Android SDK Platform 35* and the build tools.
4. **Sync:** wait for "Gradle sync" to finish (first run downloads about 1 GB of libraries).
5. **Use a real phone.** Emulators have fake cameras and no dual-camera or 4K.
   On the phone: *Settings > About phone > tap Build number 7 times*, then
   *Developer options > USB debugging*. Plug it in and accept the prompt.
6. **Run:** pick your phone in the device list and press the green Run button.

Command line alternative (needs JDK 17 and Gradle installed):

    gradle wrapper --gradle-version 8.9
    ./gradlew assembleDebug        # APK: app/build/outputs/apk/debug/app-debug.apk

## 2. What is real, and what each feature uses

| Feature | How it is built | Notes and limits |
|---|---|---|
| Photo and video camera | CameraX Preview / ImageCapture / VideoCapture | Tap to focus, pinch zoom, exposure, flash and torch, timer, grid. Saves to Pictures/NEXCAM and Movies/NEXCAM. |
| Front / back | CameraX lens selector | Switch button is disabled if the phone has only one camera. |
| Dual camera | CameraX concurrent cameras, composited into one recording (front camera as picture-in-picture) | Only on phones whose hardware allows two cameras at once (Android 11+). The Dual button tells you if it is not supported. Capped by hardware, typically 1080p. Not tested on a device. |
| HD / Full HD / 4K | Chips are generated from what `QualitySelector.getSupportedQualities()` reports for the active camera | Nothing is hard-coded, so a phone without 4K simply does not show 4K. |
| **8K** | **Not available yet** | CameraX has no 8K quality level. Supporting it needs a Camera2 recording pipeline. This is the main gap against your feature list. |
| Photo editor | Android Canvas colour matrices | 8 filters, brightness / contrast / saturation, rotate, crop ratios. |
| "AI" photo features | **Background remover:** ML Kit Selfie Segmentation, on device. **Auto enhance:** histogram auto-levels, plain maths, not a neural network. | Background removal works best on people. Blur and colour backgrounds use the same mask. |
| Teleprompter | Compose overlay on the camera | Auto-scroll always works. "Follow my voice" uses Android's SpeechRecognizer to move through the script as you read (the recognizer language is picked from the script of your script text: Bengali, Hindi, Arabic, Japanese, Korean, Chinese, Russian and others, otherwise the app language). Some phones will not share the mic with video recording, so use Auto-scroll if it stops. Not recorded into the video. |
| Video editor | Media3 Transformer + ExoPlayer preview | Trim (range slider), cut at playhead, merge any number of clips, reorder, delete, background music (looped, volume), text overlay, 7 colour effects. |
| Export | Media3 Transformer, H.264 + AAC | Resolution chips only offer sizes at or below your first clip. If the phone's encoder cannot do a size, Transformer falls back to the nearest one it can. |
| Social sharing | Android share intents (WhatsApp, Instagram, Facebook, YouTube buttons plus the system sheet) | No API keys and no login, so you pick the destination inside each app. |
| 16 languages | One `values-xx/strings.xml` per language, AppCompat per-app locales | Settings (gear icon in Studio) > Language. Follows the phone language on first launch. See section 8. |
| AdMob | Adaptive banner on Studio and Library only (never on the camera) | Uses Google's **test** ids. See section 3. |
| No login | Nothing needs an account | The app has no server. |

Known limits of v1: text overlay shows for the whole video, music cannot be trimmed, clips with
different sizes are scaled to fit the first clip, and the photo editor works at up to 3072 px on the long edge.

## 3. Going live with AdMob

1. Create an AdMob account and add an Android app, then a **Banner** ad unit.
2. Put your real ids in `~/.gradle/gradle.properties` (not in the project, so they never reach git):

       ADMOB_APP_ID=ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY
       ADMOB_BANNER_ID=ca-app-pub-XXXXXXXXXXXXXXXX/ZZZZZZZZZZ

3. Before publishing in the EEA, UK or Switzerland, add Google's **User Messaging Platform**
   consent form and wait for consent before loading ads. It is free but is not included here.
4. Never click your own live ads. Test with the default test ids until release.

## 4. Release to Google Play

1. Change `applicationId` in `app/build.gradle.kts` to your own (for example `com.yourname.nexcam`).
2. *Build > Generate Signed App Bundle*, create a keystore, and **back it up**.
3. Upload the `.aab` in Play Console (one-time $25 developer fee). Fill in the data-safety form:
   the app collects no data itself, but AdMob does collect device and advertising data.

## 5. Test checklist (do this on a real phone)

- [ ] First launch asks for camera and mic, photo saves, appears in Library
- [ ] Video records with sound; the quality chips match your phone's real options
- [ ] Switch camera, timer, flash / light, pinch zoom, tap-to-focus
- [ ] Dual mode (only if your phone supports it)
- [ ] Teleprompter: Auto-scroll, then voice mode in English and Bengali
- [ ] Photo editor: filter, auto enhance, remove background, save, share
- [ ] Video editor: add two clips, trim, cut, add music and text, export, share
- [ ] Settings > Language: switch to Bengali, Arabic (right-to-left) and Japanese; check nothing is clipped or mirrored wrongly (arrows, trim bar and timeline stay left-to-right by design)
- [ ] Pick "System default" and confirm it follows the phone language
- [ ] Android 13+: phone Settings > Apps > NEXCAM > Language lists the same languages

## 6. If the first build fails

Send the Gradle error text and the fix is usually one line. Most likely places:
`CameraEngine.kt` (CameraX dual-camera calls), `VideoExporter.kt` (Media3 experimental APIs),
and Compose icon names. Library versions are pinned in `app/build.gradle.kts`.

## 7. Project map

    app/src/main/java/com/nexcam/app/
      MainActivity.kt        navigation + per-app language
      camera/CameraEngine.kt CameraX session, capabilities, capture, recording
      ui/                    Camera, Studio, Library screens, Teleprompter, theme, ads
      editor/                ImageOps + PhotoEditorScreen, VideoExporter + VideoEditorScreen
      util/                  MediaStore saving, share helpers, LanguageManager
    app/src/main/res/        values/ (English) + values-xx/ (one per language), xml/app_languages.xml, icon, theme
    tools/i18n/              i18n.py (check / status / add) and languages_catalog.csv

## 8. Languages

**Shipped (16):** English, Bengali (বাংলা), Hindi (हिन्दी), Spanish, French, German, Portuguese (Brazil),
Russian, Arabic, Urdu, Indonesian, Japanese, Korean, Chinese (Simplified), Turkish, Italian.
Arabic and Urdu are right-to-left and double as the RTL test.

**How it works**
- Every language is a plain Android resource folder: `app/src/main/res/values-xx/strings.xml`.
  English (`values/`) is the default and the fallback.
- `res/xml/app_languages.xml` is the list shown in Settings > Language (native + English name).
- Build time: `generateLocaleConfig` turns the `values-*` folders into Android's per-app language list
  (Android 13+ system settings). `autoStoreLocales` keeps the choice on older Android.
- First launch: nothing is stored, so Android picks the phone language. If the app has no translation for
  it, English is shown. "System default" in the picker returns to this behaviour.
- Switching language is instant, with no reinstall (`AppCompatDelegate.setApplicationLocales`).
- RTL: `supportsRtl` is on, arrows mirror, and the focus ring, trim bar, timeline and video player are
  deliberately kept left-to-right because time runs left to right on a timeline.
- Brand names and the resolution labels (480p, 4K) are intentionally not translated.

**Missing translations**
A string missing from a language shows in English, never blank, and lint treats it as a warning.
Check coverage any time:

    python3 tools/i18n/i18n.py check          # per-language coverage, missing/extra keys, placeholder errors
    python3 tools/i18n/i18n.py check --strict # also fail on missing strings
    ./gradlew checkTranslations               # same checks inside the build (runs before every build)

The build fails if a translation has a key English lacks, a broken `%1$s` / `%1$d` placeholder, or a language
folder that is missing from `app_languages.xml` (or the reverse). Missing strings only fail with
`-PstrictTranslations=true`.

**Add a language (about 5 minutes)**

    python3 tools/i18n/i18n.py status --todo        # about 80 more languages are in the catalog
    python3 tools/i18n/i18n.py add nl               # empty scaffold: uncomment and translate each line
    python3 tools/i18n/i18n.py add nl --machine     # free offline draft with Argos Translate
    python3 tools/i18n/i18n.py check

The tool creates `values-nl/strings.xml` and adds the picker entry. For a language not in the catalog pass
`--native "..." --english "..."`. By hand it is the same two steps: make the folder, add one `<language>` line.
Folder names: `values-fr`, `values-pt-rBR` (region), `values-b+zh+Hans` (script). Hebrew uses `values-iw`.
Nothing else in the code changes, so hundreds of languages are possible.

**Free machine translation:** `pip install argostranslate` (offline, open source) or point `--engine libretranslate --url`
at your own LibreTranslate server. Placeholders are protected, and any string the engine damages is left in English.
No paid API is used anywhere.

**Honest notes**
- The 14 added translations were written by an AI model, not professional translators. Have a native speaker review
  them, especially Arabic, Urdu, Hindi, Japanese, Korean and Chinese, before a public release. The wording is short UI text.
- The Argos / LibreTranslate path was not run here (no model download in the build sandbox). The scaffold, `check`,
  `status` and placeholder protection were tested with a stand-in engine.
- Hebrew (`values-iw`) and the folder-name mapping for rarer scripts are untested on a real device.
- Voice-follow in the teleprompter depends on the speech engine on your phone supporting that language.
- Like the rest of the project, this update has not been compiled; the Gradle checker was tested in a scratch Gradle project.

## 9. Build the updated APK

1. Open the `NEXCAM` folder in Android Studio (Ladybug or newer) and let Gradle sync, or on the command line run
   `gradle wrapper --gradle-version 8.9` once, then `./gradlew assembleDebug`.
2. Output: `app/build/outputs/apk/debug/app-debug.apk`. For release see section 4.
3. The build runs `checkTranslations` first. If it reports an error, fix the named language file and rebuild.

## 10. Beginner guide: build and install the debug APK (free)

**Honest status:** this project has never been built. The APK does not exist yet, and nobody has tested it
on a phone. The build must happen on your computer or on GitHub; both are free.

### Route A: Android Studio on your computer
1. Download **Android Studio** (free) from developer.android.com/studio and install it. Accept the defaults;
   it downloads the Android SDK and a Java runtime for you. Needs about 8 GB of disk and an internet connection.
2. Unzip `NEXCAM.zip`. In Android Studio choose **File > Open** and pick the `NEXCAM` folder.
3. Wait for "Gradle sync" (progress bar at the bottom). The first sync downloads libraries and takes 5 to 15 minutes.
   If it asks to install an SDK platform or "Android SDK Platform 35", click the link and accept.
4. Menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**. When done, click **locate** in the popup.
   The file is `app/build/outputs/apk/debug/app-debug.apk`.
5. If a red error appears, open the **Build** panel at the bottom, copy the first red lines, and send them to me.
   The first build of unbuilt code often needs one or two small fixes, which is normal.

### Route B: GitHub's free build servers (no Android Studio needed)
1. Create a free account at github.com, then **New repository** (Public is free with unlimited build minutes).
2. Upload the unzipped NEXCAM folder contents (**Add file > Upload files**; include the hidden `.github` folder,
   or use GitHub Desktop, which is free).
3. Open the **Actions** tab, choose **Build debug APK**, click **Run workflow**.
4. After about 5 to 10 minutes open the finished run and download **NEXCAM-debug-apk** under Artifacts. Unzip it.
   If the run is red, open it and send me the red lines.

### Install on your phone
1. Copy `app-debug.apk` to the phone (USB, Google Drive, or email to yourself).
2. Tap it. Android asks to allow "Install unknown apps" for that app (Files, Chrome or Drive). Allow it, then Install.
3. Or with a USB cable: enable **Developer options > USB debugging**, then `adb install app-debug.apk`.
4. Open NEXCAM, allow camera and microphone, and go through the test checklist in section 5.

### Performance notes
- A debug APK is slower and larger than a release build. Judge speed on a release build (section 4); release
  already has code shrinking and resource shrinking turned on.
- 8K, dual camera and background removal depend on the phone hardware. The app only offers what the phone reports.
- Everything used is free: Android Studio, CameraX, Media3, ML Kit on-device segmentation, Coil. AdMob only shows
  Google's test ads and needs no account until you publish. There is no paid SDK or subscription.
