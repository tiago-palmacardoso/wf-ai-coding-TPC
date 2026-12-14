# Testliste – Lernkarten-App

| # | Wenn ich … | dann erwarte ich … | Status |
| --- | --- | --- | --- |
| 1 | eine neue Serie «Geografie» erstelle und die Seite neu lade | bleibt die Serie im localStorage unter `"lernkarten-serien"` erhalten | ✓ |
| 2 | eine Lernkarte mit Begriff und Übersetzung speichere | erscheint sie in der Serie und die Kartenanzahl steigt um 1 | ✓ |
| 3 | im Lernmodus «Karteikarten» eine Karte als «Gewusst» bewerte | aktualisiert sich der Fortschrittsbalken der Serie (z. B. `1 von 2 Karten gewusst`) | ✓ |
| 4 | eine gültige JSON-Archivdatei importiere und bestätige | werden die Serien geladen und ohne Konsolenfehler angezeigt | ✓ |
| 5 | bei einer Serie mit Fortschritt auf «Fortschritt zurücksetzen» klicke und bestätige | werden alle Karten auf `gewusst: false` gesetzt (`0 von X Karten gewusst`) | offen |
| R1 (leer) | eine Serie mit leerem Namen oder eine Karte ohne Frage/Antwort speichern will | erscheint ein Validierungshinweis und es wird nichts gespeichert | ✓ |
| R2 (falsch) | eine ungültige JSON-Datei oder eine Karte ohne `id` importiere | wird der Import abgelehnt und bestehende Serien bleiben unverändert | ✓ |
| R3 (Ende/leer) | im Bereich «Lernen» eine Serie mit `0` Karten auswähle | bleibt der Button «Lernen starten» deaktiviert (`disabled`) | ✓ |
| R4 (Randfall) | bei einer Serie mit `0` Karten oder `0` gewussten Karten auf «Fortschritt zurücksetzen» klicke | ist der Button deaktiviert bzw. es entsteht kein Fehler | offen |