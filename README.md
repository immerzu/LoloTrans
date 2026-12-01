# LoloTrans

**English** · [Deutsch](README.de.md) · [Русский](README.ru.md)

Android translator with a floating bubble: copy or select text, tap the bubble, read the
translation in a movable overlay.

**App ID:** `de.lolo.lolotrans` · **Version:** 2.5 (16) · **Min Android:** 8.0 (API 26)

<p>
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="220" alt="Bubble and main screen">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="220" alt="Translation overlay">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" width="220" alt="Settings">
</p>

## Features

- Floating bubble above other apps — tap it to translate, drag it anywhere, drop it on the trash
  to close it
- Long-press the bubble to open the settings
- Translates the text you copied, or the text currently selected
- Automatic source-language detection
- On-device translation with ML Kit (`full`) or translation through a LibreTranslate-compatible
  server you configure yourself (`fdroid`), plus optional FreeTranslations (`github`)
- Movable result overlay with copy and close
- Five bubble sizes (XS, S, M, L, XL)
- 18 target languages
- Black-and-white design, no trackers, no ads
- Bubble and overlay run as an accessibility overlay — no `SYSTEM_ALERT_WINDOW` permission

## Build variants

| Variant | Translation backend | Google libraries | Distribution |
|---|---|---|---|
| `full` | ML Kit on-device + Telegram | yes | **local only**, never published |
| `fdroid` | LibreTranslate (own server URL) | no | F-Droid up to 2.2 (versionCode 13) |
| `github` | LibreTranslate + FreeTranslations | no | GitHub releases |

The `full` variant includes Telegram API credentials as build constants and must not be
distributed.

## Installation

1. Download an APK from [Releases](https://github.com/immerzu/LoloTrans/releases):
   `LoloTrans-v2.5-fdroid-debug.apk` (LibreTranslate) or `LoloTrans-v2.5-github-debug.apk`
   (LibreTranslate + FreeTranslations).
2. Allow installation from unknown sources and install the APK.
3. Enable **LoloTrans selected text** under *Settings → Accessibility*.
4. Open the app and tap **Start bubble**.

The `full` variant (ML Kit, Telegram) is built locally only.

**Requirements:** Android 8.0 or newer, `arm64-v8a` or `armeabi-v7a`.

## Usage

1. Copy text in any app — or select it without copying.
2. Tap the bubble.
3. The translation appears in the overlay. Long-press the bubble for settings.

The order is: selected text → clipboard → screen scan (last resort).

## Privacy

- **No background clipboard monitoring.** The clipboard is read only after you tap the bubble.
- **`full`:** translation runs on the device. Internet is used only to download the ML Kit language
  model for a new language pair.
- **`fdroid` / `github`:** the text is sent to the translation service you configured. Without a
  configured service nothing is sent, because nothing is translated.
- **No trackers, analytics or ads.**
- **Accessibility service instead of overlay permission.** No `SYSTEM_ALERT_WINDOW`.

## Known limitations

- **Selection without copying** is not delivered by WebViews (e.g. RSS readers). Copy the text
  instead; that path is reliable.
- **Screen scan:** ML Kit reads Latin script only, and a strongly blue image area (sky, photo) can be
  mistaken for a selection. Matches shorter than 3 characters are discarded.
- Bubble and overlay need an active accessibility service; without it both stay invisible.
- Google ML Kit is a proprietary Google SDK, which is why the official F-Droid uses the `fdroid`
  variant.

## Languages

Target languages: English, German, French, Spanish, Italian, Portuguese, Dutch, Polish, Russian,
Japanese, Korean, Chinese, Arabic, Turkish, Hindi, Thai, Vietnamese, Swedish.
Source language can be detected automatically.

## Build

```bash
./gradlew assembleFullDebug    # ML Kit + Telegram (local only)
./gradlew assembleFdroidDebug  # no Google libraries, LibreTranslate
./gradlew assembleGithubDebug  # no Google libraries, LibreTranslate + FreeTranslations
```

Requires JDK 17 and the Android SDK. Telegram credentials belong in `local.properties`
(see `local.properties.example`) and are never committed.

## License

Apache License 2.0 — see [LICENSE](LICENSE).

## Author and source

immerzu (kesselflickerei@gmx.de)

- GitHub: https://github.com/immerzu/LoloTrans
- Releases: https://github.com/immerzu/LoloTrans/releases
- GitLab mirror: https://gitlab.com/immerzu46/LoloTrans
