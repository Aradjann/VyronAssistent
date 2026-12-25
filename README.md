$repoRoot = "C:\Android\Projects\VYRON Assistent"
$utf8NoBom = New-Object System.Text.UTF8Encoding($false)

$gitignore = @'
# Gradle & Android
.gradle/
local.properties
*.iml
.idea/
captures/
.externalNativeBuild/
.cxx/
**/build/
*.ap_
*.aab
*.dex

# Secrets / Tokens / Keystores
VYRON_release_token.txt
*.keystore
*.jks
key.properties
'@

$readme = @'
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
'@

$workflowDir = Join-Path $repoRoot ".github\workflows"
New-Item -ItemType Directory -Force -Path $workflowDir | Out-Null

$workflow = @'
name: Build Release APK

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
      - uses: android-actions/setup-android@v3
      - name: Assemble Release APK
        run: ./gradlew assembleRelease
      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: VyronAssistent-apk
          path: app/build/outputs/apk/release/*.apk
'@

[System.IO.File]::WriteAllText((Join-Path $repoRoot ".gitignore"), $gitignore, $utf8NoBom)
[System.IO.File]::WriteAllText((Join-Path $repoRoot "README.md"), $readme, $utf8NoBom)
[System.IO.File]::WriteAllText((Join-Path $workflowDir "release.yml"), $workflow, $utf8NoBom)

Write-Host "GitHub-Dateien (.gitignore, README.md, .github/workflows/release.yml) erstellt."