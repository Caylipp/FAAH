# FAAH

Kleine iOS-Soundboard-App: ein großer Knopf auf schwarzem Grund, ein Tippen spielt `faah.mp3` ab (auch im Stumm-Modus, Audio-Kategorie `playback`).

## Aufbau

| Datei | Inhalt |
|---|---|
| `FAAH/FAAHApp.swift` | App-Einstieg (SwiftUI) |
| `FAAH/ContentView.swift` | Knopf und `SoundPlayer` (AVAudioPlayer) |
| `FAAH/faah.mp3` | der Ton |
| `project.yml` | XcodeGen-Projektbeschreibung |
| `.github/workflows/build-ipa.yml` | baut bei jedem Push auf `main` eine unsignierte IPA |

## IPA bekommen

Ohne Apple-Developer-Abo: GitHub → Actions → „Build IPA“ → letzten Lauf öffnen → Artefakt `FAAH-ipa` herunterladen,
entpacken und die IPA per LiveContainer/SideStore installieren. Manuell anstoßen: `gh workflow run build-ipa.yml`.

Lokal (braucht Xcode und `brew install xcodegen`): `xcodegen generate`, dann `FAAH.xcodeproj` öffnen.

## Stand

Siehe `STAND.md`. Der CI-Bau läuft grün; auf dem iPhone ist die App ungetestet.
