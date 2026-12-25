Symptomtagebuch – Version 2.1 (PWA)

Neu in Version 2.1:
- Separate Symptomgrafik für jedes der sechs Symptome.
- Tagesansicht für 7, 14 oder 30 Tage sowie Wochenübersicht für 12 Wochen.
- Balken zeigen den Mittelwert aller Einträge des Symptoms im Zeitraum; ein Punkt markiert den höchsten Einzelwert.
- Nicht dokumentierte Tage bleiben leer und werden nicht als Stärke 0 gewertet.
- Das Medikamentenfeld übernimmt beim neuen Eintrag automatisch den Medikamententext des vorherigen neu gespeicherten Eintrags. Das Feld bleibt jederzeit editierbar. Wird ein neuer Eintrag ohne Medikamente gespeichert, ist die Vorlage für den nächsten Eintrag leer.
- Die Grafiken werden auch in den PDF-Bericht übernommen.

Weiterhin enthalten: Symptomprotokoll, Stimmungsskala 1–6, optionale Blutdruck-/Puls-/Gewichtsangaben, CSV-Export, JSON-Sicherung und integrierter druckbarer PDF-Bericht.

Installation/Aktualisierung: Dateien unverändert in das GitHub-Pages-Repository hochladen und vorhandene Dateien ersetzen. Danach die Seite im Browser neu laden. Falls noch die alte Version erscheint, die PWA einmal vollständig schließen und erneut öffnen; bei Bedarf den Browser-Cache aktualisieren.

Datenschutz: Einträge werden lokal im Browser (localStorage) gespeichert. Keine Cloud-Synchronisierung. Vor Browserdaten-Löschung unbedingt JSON-Sicherung exportieren. CSV und PDF können sensible Gesundheitsdaten enthalten und sollten nur bewusst geteilt werden.

Hinweis: Dies ist eine PWA-Version. Eine APK-Verpackung mit Capacitor ist ein separater nächster Schritt und erfordert Android-Build-Werkzeuge.
