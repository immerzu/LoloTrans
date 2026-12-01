# LoloTrans

[English](README.md) · **Deutsch** · [Русский](README.ru.md)

Android-Übersetzer mit schwebender Bubble: Text kopieren oder markieren, Bubble antippen,
Übersetzung im verschiebbaren Fenster lesen.

**App-ID:** `de.lolo.lolotrans` · **Version:** 2.5 (16) · **Android ab:** 8.0 (API 26)

<p>
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="220" alt="Bubble und Hauptbildschirm">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="220" alt="Übersetzungsfenster">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" width="220" alt="Einstellungen">
</p>

## Funktionen

- Schwebende Bubble über anderen Apps — antippen zum Übersetzen, frei verschieben, auf den
  Papierkorb ziehen zum Schließen
- Langes Drücken auf die Bubble öffnet die Einstellungen
- Übersetzt den kopierten oder den aktuell markierten Text
- Quellsprache wird automatisch erkannt
- Übersetzung wahlweise on-device mit ML Kit (`full`) oder über einen selbst konfigurierten
  LibreTranslate-Server (`fdroid`), optional FreeTranslations (`github`)
- Verschiebbares Ergebnisfenster mit Kopieren und Schließen
- Fünf Bubble-Größen (XS, S, M, L, XL)
- 18 Zielsprachen
- Schwarz-Weiß-Design, keine Tracker, keine Werbung
- Bubble und Fenster laufen als Overlay der Bedienungshilfe — keine `SYSTEM_ALERT_WINDOW`-Berechtigung

## Build-Varianten

| Variante | Übersetzung | Google-Bibliotheken | Verbreitung |
|---|---|---|---|
| `full` | ML Kit on-device + Telegram | ja | **nur lokal**, nie veröffentlicht |
| `fdroid` | LibreTranslate (eigene Server-URL) | nein | F-Droid bis 2.2 (versionCode 13) |
| `github` | LibreTranslate + FreeTranslations | nein | GitHub-Releases |

Die `full`-Variante enthält Telegram-Zugangswerte als Build-Konstanten und darf nicht
weitergegeben werden.

## Installation

1. APK aus den [Releases](https://github.com/immerzu/LoloTrans/releases) herunterladen:
   `LoloTrans-v2.5-fdroid-debug.apk` (LibreTranslate) oder `LoloTrans-v2.5-github-debug.apk`
   (LibreTranslate + FreeTranslations).
2. Installation aus unbekannten Quellen erlauben und die APK installieren.
3. Unter *Einstellungen → Bedienungshilfen* **LoloTrans markierter Text** aktivieren.
4. App öffnen und **Bubble starten** antippen.

Die `full`-Variante (ML Kit, Telegram) wird ausschließlich lokal gebaut.

**Voraussetzungen:** Android 8.0 oder neuer, `arm64-v8a` oder `armeabi-v7a`.

## Bedienung

1. In einer beliebigen App Text kopieren — oder markieren, ohne zu kopieren.
2. Die Bubble antippen.
3. Die Übersetzung erscheint im Fenster. Langes Drücken auf die Bubble öffnet die Einstellungen.

Reihenfolge: markierter Text → Zwischenablage → Bildschirm-Scan (letzter Ausweg).

## Datenschutz

- **Keine Überwachung der Zwischenablage im Hintergrund.** Sie wird erst gelesen, wenn du die
  Bubble antippst.
- **`full`:** Die Übersetzung läuft auf dem Gerät. Internet wird nur für den Download des
  ML-Kit-Sprachmodells eines neuen Sprachpaares gebraucht.
- **`fdroid` / `github`:** Der Text wird an den eingestellten Übersetzungsdienst gesendet. Ohne
  konfigurierten Dienst wird nichts gesendet, weil dann nicht übersetzt wird.
- **Keine Tracker, Analytics oder Werbung.**
- **Bedienungshilfe statt Overlay-Berechtigung.** Kein `SYSTEM_ALERT_WINDOW`.

## Bekannte Grenzen

- **Markieren ohne Kopieren** wird von WebViews (z. B. RSS-Readern) nicht weitergegeben. Kopiere
  den Text — dieser Weg ist zuverlässig.
- **Bildschirm-Scan:** ML Kit liest nur lateinische Schrift, und eine kräftig blaue Bildfläche
  (Himmel, Foto) kann als Markierung gelten. Treffer unter 3 Zeichen werden verworfen.
- Bubble und Fenster brauchen einen aktiven Bedienungshilfe-Dienst; ohne ihn bleiben beide unsichtbar.
- Google ML Kit ist ein proprietäres Google-SDK; deshalb nutzt das offizielle F-Droid die
  `fdroid`-Variante.

## Sprachen

Zielsprachen: Englisch, Deutsch, Französisch, Spanisch, Italienisch, Portugiesisch, Niederländisch,
Polnisch, Russisch, Japanisch, Koreanisch, Chinesisch, Arabisch, Türkisch, Hindi, Thailändisch,
Vietnamesisch, Schwedisch. Die Quellsprache kann automatisch erkannt werden.

## Build

```bash
./gradlew assembleFullDebug    # ML Kit + Telegram (nur lokal)
./gradlew assembleFdroidDebug  # ohne Google-Bibliotheken, LibreTranslate
./gradlew assembleGithubDebug  # ohne Google-Bibliotheken, LibreTranslate + FreeTranslations
```

Benötigt JDK 17 und das Android SDK. Telegram-Zugangswerte gehören in `local.properties`
(Vorlage: `local.properties.example`) und werden nie committet.

## Lizenz

Apache License 2.0 — siehe [LICENSE](LICENSE).

## Autor und Quellcode

immerzu (kesselflickerei@gmx.de)

- GitHub: https://github.com/immerzu/LoloTrans
- Releases: https://github.com/immerzu/LoloTrans/releases
- GitLab-Spiegel: https://gitlab.com/immerzu46/LoloTrans
