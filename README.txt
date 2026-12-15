# Symptomtagebuch PWA – Version 1.0

## Inhalt
- index.html: App
- manifest.webmanifest: Installationsdaten und Icon
- sw.js: Offline-Cache
- icons/: App-Icons

## Installation auf Android
Die Dateien müssen auf einer HTTPS-Adresse bereitgestellt werden. Danach:
1. HTTPS-Adresse in Chrome auf dem Fold öffnen.
2. Chrome-Menü (drei Punkte) öffnen.
3. „App installieren“ oder „Zum Startbildschirm hinzufügen“ wählen (Bezeichnung je nach Chrome-Version).
4. Installation bestätigen.

Nach erfolgreicher Installation kann die App offline gestartet werden. Einmal online laden, damit der Offline-Cache eingerichtet wird.

## Datenschutz / Datenspeicherung
Einträge werden lokal im Browser-Speicher (localStorage) dieses Geräts gespeichert. Es gibt keine Konten, keine Analyse und keine Cloud-Synchronisierung. Vor dem Löschen von Browserdaten bitte über „Datensicherung (JSON)“ sichern.

## Funktionen
- Mehrere Symptome pro Eintrag
- Individuelle Stärke 1–5 und Beschreibung je Symptom
- Datum und Uhrzeit automatisch, aber änderbar
- Verlauf, Bearbeiten und Löschen
- CSV-Export (in Excel zu öffnen)
- JSON-Sicherung und -Import

Hinweis: Dies ist eine PWA, keine native APK. Sie wird über Chrome installiert.
