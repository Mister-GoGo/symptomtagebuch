Symptomtagebuch PWA – Version 2.3

Neu in Version 2.3:
- Gemeinsame Symptomübersicht: alle sechs Symptome werden in einem Diagramm nebeneinander dargestellt.
- Balkenhöhe = Mittelwert im jeweiligen Tag bzw. in der Kalenderwoche; orangefarbener Punkt = Maximum.
- Tagesverlauf: pro Tag eine Zeitachse von 00:00 bis 24:00 Uhr. Jeder Symptomwert wird als senkrechter Balken an seiner Erfassungszeit dargestellt; die Balkenhöhe entspricht der Stärke 1–5.
- Mehrere Symptome zur gleichen Uhrzeit werden nebeneinander dargestellt.
- PDF-Bericht enthält beide Diagramme.
- JSON-Sicherungen erhalten automatisch einen Dateinamen mit lokalem Datum und Uhrzeit, z. B. 2026-12-27_10-57_sicherung.json.
- Beim PDF-Druck wird der Dokumenttitel mit Datum und Uhrzeit versehen, damit der Browser diesen Namen als vorgeschlagenen PDF-Dateinamen verwenden kann, z. B. 2026-12-27_10-57_auswertung.pdf.

Installation:
1. Vor dem Austausch eine JSON-Sicherung exportieren.
2. ZIP entpacken und alle enthaltenen Dateien im GitHub-Repository ersetzen.
3. Die PWA vollständig schließen und erneut öffnen. Der Service-Worker-Cache wurde geändert, damit die neue Version geladen wird.

Daten bleiben lokal im Browser. Keine Daten werden hochgeladen.
