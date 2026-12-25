![VYRON Assistent](./vyron_icon.svg)

# VYRON Assistent

Companion- und Bridge-App für **VYRON** (\de.yggdrasil.player\) unter Android. Die App nimmt Sprachbefehle entgegen, erkennt sie und leitet sie als Such- und Abspielbefehl an die gewünschte Musik-App weiter.

## Funktionen

- **Spracherkennung & Live-Overlay:** Dunkles Overlay mit Pegelanzeige, Live-Teiltext, Kandidaten-Chips und Direkt-Senden.
- **Ziel-App-Steuerung:** Freie Auswahl der Ziel-App, an die erkannte Befehle übergeben werden.
- **Sprachen & Offline-Modelle:** Unterstützung für \AUTO\, \DE\, \RU\ und \EN\ sowie System-Spracherkennung und Verwaltung eigener Offline-Modelle (Vosk, Whisper, Sherpa-ONNX via ZIP-Import oder Download).
- **Bluetooth-Mikrofon-Routing:** Nutzt bei verbundenem Headset oder Smartwatch automatisch das aktive HFP/SCO-Mikrofon (wie beim Telefonieren) und gibt die Audio-Route danach wieder frei.
- **Sprachbestätigung (TTS):** Optional kurze Rückmeldung (*„Spiele …“*) über Text-to-Speech, bevor der Abspielbefehl ausgeführt wird.
- **System-Assistent:** Kann unter Android als Standard-App für den digitalen Assistenten ausgewählt werden.

## Wie es funktioniert

1. **Auslösen:** Der Assistent wird per Overlay-Trigger, Shortcut oder System-Assistenten-Aktion (\ACTION_VOICE_COMMAND\) gestartet.
2. **Audio-Route & Aufnahme:** Bei aktivem Bluetooth-Headset oder Smartwatch schaltet die App auf das HFP/SCO-Kommunikationsmikrofon um und startet die Spracherkennung.
3. **Verarbeitung:** Der erkannte Text wird im Overlay angezeigt und optional kurz per TTS (*„Spiele <Suchergebnis>“*) bestätigt.
4. **Weiterleitung:** Die App sendet einen \MEDIA_PLAY_FROM_SEARCH\-Intent direkt an die konfigurierte Ziel-App (z. B. **VYRON**).

## Hinweis zu Android Auto

Android Auto bindet die Mikrofontaste am Lenkrad und auf dem Display fest an Google Assistant / Gemini. Im Auto kann die Musikwiedergabe daher direkt über \MEDIA_PLAY_FROM_SEARCH\ (*„Spiele [Titel] auf VYRON“*) oder durch einen separaten Trigger auf dem Smartphone/der Smartwatch gestartet werden.