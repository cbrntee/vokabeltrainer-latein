# Latein-Übungsplattform

Statische Seite (kein Build, kein Server nötig außer GitHub Pages oder ein lokaler Webserver).

## Öffnen

- Über GitHub Pages: `…/uebungsplattform/`
- Lokal: im Repo-Ordner `python3 -m http.server` starten und `http://localhost:8000/uebungsplattform/` öffnen.
- Nicht per Doppelklick auf `index.html`: der Browser blockiert dann das Laden der Daten.

## Inhalte ergänzen

Alle Inhalte liegen in `data/`. Neue Einträge einfach anhängen.

### Vokabeln: `data/vokabeln.csv`

Trennzeichen `;`, Kopfzeile `begriff;uebersetzung;lektion;notiz`.

```
begriff;uebersetzung;lektion;notiz
cognitum;erkannt;78;
decernere, decerno, decrevi, decretum;beschließen;78;Stammformen
```

- Mehrere deutsche Bedeutungen mit `|` oder `,` trennen. Beide Richtungen werden abgefragt.
- Der lateinische Eintrag darf die Stammformen enthalten. Abgefragt wird auch nur der Infinitiv bzw. die Grundform.

### Grammatik: `data/grammatik.json`

Eine Liste von Aufgaben. Zwei Typen:

Auswahl (Antwort wird aus den Optionen gewählt):
```json
{"id":"kas-regnum-2","kategorie":"kasus","typ":"auswahl",
 "frage":"Welchen Kasus hat „regnum“ in seinem Satz?",
 "optionen":["Akkusativ Singular","Genitiv Plural","Nominativ Plural"],
 "loesung":"Akkusativ Singular","erklaerung":"Objekt zu capiemus."}
```

Text (Antwort wird eingetippt):
```json
{"id":"pf-capere-0","kategorie":"tempus","typ":"text",
 "frage":"capere – Perfekt, 1. Sg.","loesung":"cepi","erklaerung":"cepi, cepisti, cepit, …"}
```

- `kategorie`: `partizip`, `kasus`, `tempus` oder `stamm`.
- `id` muss eindeutig sein. Sie speichert den Lernstand, deshalb nicht umbenennen, wenn der Fortschritt erhalten bleiben soll.
- Bei Stammformen zusätzlich `"reihenfolge": true` setzen, dann werden die Formen mit Komma getrennt geprüft.
- Mehrere richtige Antworten bei Textaufgaben: mit `|` trennen, z. B. `"loesung":"Plan|Rat"`.

### Übersetzungen: `data/uebersetzung.json`

```json
{"titel":"…","saetze":[
  {"la":"Lateinischer Satz.","de":"Musterübersetzung.","fallen":["Hinweis 1","Hinweis 2"]}
]}
```

Die Sätze erscheinen in der Reihenfolge der Liste. Es gibt nur einen Titel pro Datei; für ein zweites Set lieber eine eigene Datei anlegen und in `index.html` die Ladeanweisung ergänzen.

### Texte: `data/texte.json`

Eine Liste von Texten, jeweils mit Fragen (Musterlösung und Zitat) und Aussagen (wahr/falsch).

## Vokabeln aus einem Foto

1. Tab „Neu aufnehmen“ öffnen, Foto hochladen.
2. Der erkannte Text erscheint im Feld darunter. Gedruckte Listen werden meist gut erkannt, Handschrift oft nicht. Bitte jede Zeile prüfen und in das Format `latein;deutsch` bringen.
3. „In meine Vokabeln übernehmen“ speichert im Browser. „Als CSV herunterladen“ liefert eine Datei, die man an `data/vokabeln.csv` anhängt.

Grammatik- und Übersetzungsaufgaben lassen sich aus einem Foto nicht zuverlässig übernehmen. Diese am besten als Foto (oder abgetippt) an die Person schicken, die die Plattform pflegt; sie werden dann in die JSON-Dateien übertragen.

## Fortschritt

Der Lernstand (Boxen, Wiederholungstermine), der Wochenplan, die Übersetzungseingaben und die eigenen Vokabeln werden im Browser gespeichert (`localStorage`). Er gilt pro Gerät und Browser und wird nicht ins Repo geschrieben.

## Fehlerheft

Das Fehlerheft wird **von Hand auf Papier** geführt und ist nicht Teil der Plattform. Nach jeder Arbeit Fehler mit Originalsatz, falscher Lösung, richtiger Lösung und Grund notieren und daraus die Aufgaben für den Wochenplan ableiten.

## Hinweis zum Repo

Das Repo ist öffentlich und wird über GitHub Pages veröffentlicht. Keine Schulaufgaben als Scan oder Foto einchecken und keine Namen von Schülerinnen oder Schülern in die Dateien schreiben.
