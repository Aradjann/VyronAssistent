<img src="assets/vyron_icon.svg" alt="VYRON Assistent" width="72" />

# VyronAssistent

Companion- und Bridge-App für **VYRON** (`de.yggdrasil.player`) unter Android, um Sprachbefehle (z. B. über Smartwatch/Bluetooth) abzufangen, per Overlay anzuzeigen und als Such-/Abspiel-Intent weiterzuleiten.

## Release-Download

- Repository: `https://github.com/Aradjann/VyronAssistent`
- Asset-Name: `VyronAssistent.apk`
- Paketname: `de.vyron.assistent`

Geplante Integration in **VYRON** (Info-Reiter): Option **„VYRON Assistent installieren“**, die `VyronAssistent.apk` aus dem Release lädt und den Installer startet.

## Funktionen

- **Einstellungen (`SettingsActivity`)**: Ziel-App wählen, Sprachmodus (`AUTO`, `DE`, `RU`, `EN`), Fallback-Verhalten, Stille-Fenster & Weiterleitungs-Verzögerung.
- **Modell-Engines & Offline-Pakete**: System (`SpeechRecognizer` / SODA) sowie `Vosk`, `Whisper` und `Sherpa-ONNX` inkl. ZIP-Import und Download-Verwaltung (mit `User-Agent`, HTTP-Statusprüfung & Zip-Slip-Schutz).
- **Live-Overlay (`BridgeActivity`)**: Dunkles Overlay mit Pegelanzeige, Teiltext, Kandidaten-Chips und Direkt-Senden.
- **Bluetooth-Audio-Routing (`VyronAudioRouter`)**: Nutzt bei verbundenem Headset oder Smartwatch das aktive HFP/SCO-Mikrofon (wie beim Telefonieren) über `MODE_IN_COMMUNICATION` bzw. `setCommunicationDevice` und gibt die Route danach sauber frei.
- **TTS-Sprachantwort (`VyronSpeechResponder`)**: Spricht zur Kontrolle *„Spiele <Suchergebnis>“* per `TextToSpeech` (`USAGE_VOICE_COMMUNICATION` inkl. Pending-Queue), bevor `MEDIA_PLAY_FROM_SEARCH` an die Ziel-App gesendet wird.
- **System-Assistent (`VyronVoiceInteractionService`)**: In den Android-Einstellungen unter **Standard-App digit. Assistent** auswählbar.

## Hinweis zu Android Auto

Android Auto bindet die Lenkrad- und Display-Mikrofontaste fest an Googles eigenen Assistenten (Google Assistant / Gemini) und erlaubt keinen direkten Wechsel auf Drittanbieter. Im Auto funktionieren daher zwei Wege:
- **Über VYRON direkt:** `MEDIA_PLAY_FROM_SEARCH` per Sprachbefehl (*„Spiele [Titel] auf VYRON“*).
- **Über separaten Trigger:** `BridgeActivity` (`ACTION_VOICE_COMMAND`) per Smartwatch-Shortcut, Automate-Flow oder Bluetooth-Taste starten (nutzt dabei das HFP/SCO-Mikrofon).

## Build & Release über Windows Manager

1. Fine-Grained PAT mit `Contents: Read and write` (nur für `VyronAssistent`) in `VYRON_release_token.txt` hinterlegen (ist in `.gitignore` ausgeschlossen).
2. `VYRON_Assistent_Manager.ps1` starten.
3. **Release APK bauen** ausführen.
4. **GitHub Release Upload** klicken → lädt `VyronAssistent.apk` in das Release unter `Aradjann/VyronAssistent`.

*Hinweis:* Der Manager lädt ausschließlich das Release-Asset `VyronAssistent.apk` hoch. Änderungen an `README.md`, `assets/` und den Kotlin-Quellen werden separat per `git push` ins Repository geschoben.