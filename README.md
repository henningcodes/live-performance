# live-performance

Dieser Ordner enthält die Webseite mit der realisierten Live-Performance unserer
systematischen Futures-Strategien **S183**, **MBC** und **IFS** (seit 03.12.2026),
zusammengerechnet und in Prozent.

Die Seite liegt unter **https://henningcodes.github.io/live-performance/**
(GitHub Pages, aus `main`, Wurzelverzeichnis).

## Was hier liegt

| Datei | Inhalt |
|---|---|
| `index.html` | die Seite selbst: Gesamtrendite, Monat, Jahr, Sharpe, Vol, Max. Drawdown, Verlauf, Drawdown, Monatstabelle |
| `data.json` | die Tagesrenditen in Prozent; keine Euro-Beträge, kein Kapital |
| `erweitert.json` | erweiterter Modus (Reihen einzeln, in Euro, Positionen nach Gruppen), mit Passwort verschlüsselt, wird erst im Browser entschlüsselt |
| `.nojekyll` | GitHub Pages liefert die Dateien unverändert aus |

Hier liegt **nur das Ergebnis**, kein Code. Das Skript, das die Zahlen rechnet, liegt im
privaten Code-Ordner (`live/track.py`). Ebenfalls dort, auf dem Laufwerk, liegen die Kurse und
die Euro-Werte je Tag.

## Wie die Seite aktualisiert wird

- **Von selbst:** Nach dem ersten Abruf von IB am Tag rechnet das Skript die ganze Reihe neu.
  Danach committet und pusht es hier `index.html`, `data.json` und `erweitert.json`.
  Die Seite zeigt nur abgeschlossene Handelstage.
- **Von Hand:** im Code-Ordner `uvr python -m live.track --abruf --push`.
- Die echte Reihe beginnt am **02.12.2026**. Davor standen hier Beispieldaten.

## Neuer Rechner

1. Dieses Repo nach `C:\dev\live-performance` klonen.
2. Dort `git config user.email` auf die GitHub-Noreply-Adresse setzen.
3. Im Code-Ordner die Datei `track_pfad.txt` mit dem Pfad `C:\dev\live-performance` anlegen.

Ohne diese drei Schritte rechnet der Lauf zwar, veröffentlicht aber nichts.

## Achtung

Dieses Repo ist **öffentlich**, und jeder Stand bleibt im Git-Verlauf. Hier gehören keine
Euro-Beträge, kein Kapital, keine Kontonummern und kein Passwort hinein.
