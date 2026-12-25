Symptomtagebuch PWA – Version 2.1.1

Korrekturen gegenüber 2.1:
- Medikamenten-Vorlage wird bei älteren Installationen zuverlässig aus dem letzten vorhandenen Eintrag übernommen, sofern noch keine Vorlage ausdrücklich initialisiert wurde.
- Neue Einträge übernehmen die zuletzt gespeicherte Medikamentenangabe. Das Feld bleibt editierbar; auch eine bewusst leere Vorlage bleibt erhalten.
- Symptomdiagramme erhalten feste SVG-Abmessungen und zusätzliche Druckregeln, damit sie im PDF-/Druckbericht sichtbar ausgegeben werden.

Installation:
1. Vor dem Austausch eine JSON-Sicherung exportieren.
2. ZIP entpacken und alle enthaltenen Dateien im GitHub-Repository ersetzen.
3. Die PWA vollständig schließen und erneut öffnen. Der Service-Worker-Cache wurde geändert, damit die neue Version geladen wird.

Daten bleiben lokal im Browser. Keine Daten werden hochgeladen.
