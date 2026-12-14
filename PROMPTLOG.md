# Prompt-Log

> **Ihr KI-Journal.** Halten Sie hier **jeden** KI-Einsatz fest – kurz, aber ehrlich.
> Das Prompt-Log ist Teil der Bewertung. Am wichtigsten ist die letzte Zeile:
> **Was habe ich selbst geprüft, geändert oder verworfen?**
>
> **Modus:** Browser-Chat · Ask · Inline-Chat · Agent · Cloud-Agent
>
> Diese Datei schreiben Sie selbst – nicht die KI.

## Vorlage (kopieren für jeden neuen Eintrag)

```
### #N · Tag X
Ziel:      Was wollte ich erreichen?
Modus:     Welcher KI-Modus / welches Werkzeug?
Prompt:    (kurz, oder die wichtigste Zeile)
Ergebnis:  Was kam heraus – brauchbar?
Korrektur: Was habe ich geprüft, geändert, verworfen?
```

---

## Einträge

### #1 · Tag 1
Ziel:      Projektidee schärfen und vor dem Programmieren kritische Fragen klären
Modus:     Ask (Copilot Chat)
Prompt:    «Hier ist meine Projektidee aus SPEC.md: … Stelle mir 5 kritische Fragen, die ich vor dem Programmieren klären sollte. Schlage noch keine Lösung vor.»
Ergebnis:  5 Fragen erhalten: Speicherung, Navigation zwischen Karten, Bearbeiten/Löschen, leere Kartenliste, Zählung «gewusst».
Korrektur: Erster Prompt war ohne Kontext und lieferte nur allgemeine Fragen. Danach SPEC.md ausgefüllt und den Prompt mit dem vollständigen SPEC-Text wiederholt. Die 5 Fragen beantwortet und in SPEC.md unter «Offene Fragen» eingetragen. Kategorien als Frage verworfen, weil nicht im Umfang von v0.

### #2 · Zusammenfassung der bisherigen Entwicklung Tag 2
Ziel:      Lernfunke schrittweise zu einer Lernkarten-App ausbauen.
Modus:     Copilot Chat / Agent in VS Code
Prompt:    Serien und Karten verwalten, verschiedene Lernmodi ergänzen und Backups ermöglichen.
Ergebnis:  Die App wurde mit HTML, CSS und Vanilla JavaScript umgesetzt. Serien und Karten können erstellt, bearbeitet und gelöscht werden. Karten unterstützen optionale Definitionen und Fotos. Daten und Lernfortschritt werden im localStorage gespeichert. Es gibt drei Lernmodi: Karteikarten, Antworten schreiben und umgekehrte Karten. Die Karten erscheinen zufällig; Fotos werden vor der Antwort gezeigt und schwierige Karten können wiederholt werden. Die Oberfläche bleibt auf Deutsch; ein Wechsel zwischen Deutsch und Italienisch wurde vorerst zurückgestellt. JSON-Backups lassen sich für das gesamte Archiv oder einzelne Serien exportieren und importieren. Importe werden geprüft; das Ersetzen des Archivs oder einer bestehenden Serie muss bestätigt werden. SPEC.md wurde ergänzt.
Korrektur:  Die KI hat Syntax- und Browserprüfungen durchgeführt, auch für Lernmodi, Backups, ungültige Dateien und mobile Darstellung. Eigene Prüfung oder Änderungen: [hier selbst ergänzen].

### #3 · Tag 3
Ziel:      Datenmodell prüfen
Modus:     Ask
Prompt:    Prüfe das Datenmodell in SPEC.md gegen meine User Stories …
Ergebnis:  KI weist auf fehlendes Beispiel für Lernserie und unklaren Typ von bild ("" vs. Base64-Data-URL) hin; bestätigt, dass Zähler und schwierige Karten berechnet werden.
Korrektur: Beispiel für Lernserie inkl. Karten-Array und Kommentar zum Base64-Bildformat in SPEC.md ergänzt; optionale JSON-Version für v0 abgelehnt.

### #4 · Tag 3
Ziel:      Karten als «gewusst» / «noch nicht gewusst» markieren und Serienfortschritt unter Speicher-Key "lernkarten-serien" speichern
Modus:     Agent (Plan → Umsetzen)
Prompt:    Plane (noch nicht umsetzen) die User Story zum Bewerten von Karten und Anzeigen des Fortschritts gemäss SPEC.md und AGENTS.md.
Ergebnis:  Bewertung (gewusst: true/false), Fortschrittsanzeige pro Serie und Speicherung unter lernkarten-serien funktionieren ohne Konsolenfehler.
Korrektur: Diff geprüft (keine ungefragten Extras, SPEC.md und AGENTS.md eingehalten) → Keep.

### #5 · Tag 3
Ziel:      JSON-Import/-Export und vollständige Karten-Prüfung beim Laden aus localStorage ("lernkarten-serien") absichern
Modus:     Agent (Plan → Umsetzen)
Prompt:    Plane und prüfe Randfälle beim JSON-Import und Laden aus localStorage gemäss SPEC.md und AGENTS.md.
Ergebnis:  ladeSerien() nutzt jetzt die vollständige Validierung (sindGueltigeSerien); beschädigte Daten im Speicher oder ungültige Backups werden abgefangen, ohne bestehende Serien zu überschreiben.
Korrektur: Diff in app/script.js geprüft, keine ungefragten Extras, Konsole fehlerfrei → Keep.

Mein Agent heute: Er hat beim Prüfen gegen SPEC.md und beim Absichern der Datenprüfung im localStorage geholfen. Eingreifen musste ich beim Einfordern eines reinen Plans vor der Umsetzung und bei der Randfall-Kontrolle. Für Tag 4 nehme ich mit: Immer erst planen lassen, Diff und Randfälle prüfen und klare Regeln in AGENTS.md nutzen.

### #6 · Tag 4
Ziel:      Neue User Story «Lernfortschritt einer Serie zurücksetzen» als GitHub Issue #1 spezifizieren und an den Cloud-Agenten delegieren
Modus:     Cloud-Agent (GitHub Issue #1)
Prompt:    Issue #1 mit Ziel, Kontext (SPEC.md, AGENTS.md), 6 prüfbaren Akzeptanzkriterien inkl. Randfall (0 Karten / 0 gewusst) und klaren Grenzen angelegt und Copilot zugewiesen.
Ergebnis:  Cloud-Agent hat das Issue übernommen und auf einem eigenen Branch den Pull Request #2 erstellt.
Korrektur: Kriterien vor dem Zuweisen anhand der Checkliste geschärft (Bestätigung per confirm, Randfall 0 Karten und keine fremden Pakete ergänzt).

### #7 · Tag 4
Ziel:      Pull Request #2 des Cloud-Agenten prüfen, testen und entscheiden
Modus:     Cloud-Agent Review (GitHub PR #2 + lokaler Browser-Test)
Prompt:    Diff in «Files changed» auf GitHub gelesen und den Branch lokal im Browser mit offener Konsole gegen alle Akzeptanzkriterien aus Issue #1 geprüft.
Ergebnis:  Alle Kriterien erfüllt, keine ungefragten Extras, Konsole fehlerfrei -> Pull Request #2 gemergt und lokal auf main gepullt.
Korrektur: Randfall mit 0 Karten / 0 gewussten Karten und Abbruch im confirm-Dialog manuell nachgetestet.

### #8 · Tag 4
Ziel:      Eigene Hilfsfunktion ohne KI schreiben und Testliste mit Randfällen durchführen
Modus:     Ohne KI (Stufe 0)
Prompt:    Ohne KI geschrieben: kleine Hilfsfunktion `erstelleId()` zur Erzeugung eindeutiger Karten- und Serien-IDs sowie vollständige Testliste (`TESTLISTE.md`) mit 4 Randfällen erstellt und im Browser (inkl. GitHub Pages) geprüft.
Ergebnis:  Alle 9 Testfälle in `TESTLISTE.md` bestehen ohne Konsolenfehler.
Korrektur: Testliste um den Randfall für deaktivierten Reset-Button bei 0 gewussten Karten erweitert.

## Reflexion · Tag 4
Mein KI-Einsatz: drei Erkenntnisse
1. Am stärksten war die KI beim Strukturieren von wiederkehrendem Code, bei der Datenvalidierung und beim Umsetzen klar spezifizierter User Stories aus SPEC.md und Issues.
2. Ohne Prüfen hätte ich ungefragte Extras, unvollständige Randfall-Prüfungen (z. B. beim Laden aus dem localStorage) oder fehlerhafte Schlüsselnamen übernommen. Gefunden habe ich es durch Plan-Prüfung, Diff-Lesen und gezieltes Testen mit offener Browser-Konsole.
3. Nächstes Mal definiere ich das Datenmodell, die Akzeptanzkriterien und die Grenzen in AGENTS.md und Issues noch präziser, bevor ich delegiere, und teste Randfälle sofort mit einer Testliste.
