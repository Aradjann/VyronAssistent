# VyronAssistent

Companion- und Bridge-App für **VYRON** (`de.yggdrasil.player`) unter Android, um Sprachbefehle (z. B. über Smartwatch/Bluetooth) abzufangen, per Overlay anzuzeigen und als Such-/Abspiel-Intent weiterzuleiten.

## Release-Download

Die aktuelle Release-APK wird im Manager als **`VyronAssistent.apk`** an GitHub Releases gehängt:

- Repository: `https://github.com/Aradjann/VyronAssistent`
- Asset-Name: `VyronAssistent.apk`

Geplante Integration in **VYRON** (Info-Reiter): Option **„VYRON Assistent installieren“**, die `VyronAssistent.apk` aus dem Release lädt und den Installer startet.

## Funktionen

- **Einstellungen (`SettingsActivity`)**: Ziel-App wählen, Sprachmodus (`AUTO`, `DE`, `RU`, `EN`), Fallback-Verhalten, Stille-Fenster & Weiterleitungs-Verzögerung.
- **Modell-Engines**: System (`SpeechRecognizer` / SODA) sowie Vorbereitung für `Vosk`, `Whisper` und `Sherpa-ONNX` inkl. ZIP-Import/-Verwaltung.
- **Live-Overlay (`BridgeActivity`)**: Dunkles Overlay mit Pegelanzeige, Teiltext, Kandidaten-Chips und Direkt-Senden.

## Build & Release über Windows Manager

1. Token in `VYRON_release_token.txt` hinterlegen (ist in `.gitignore` ausgeschlossen).
2. `VYRON_Assistent_Manager.ps1` starten.
3. **Release APK bauen** ausführen.
4. **GitHub Release Upload** klicken → lädt `VyronAssistent.apk` in das Release unter `Aradjann/VyronAssistent`.
