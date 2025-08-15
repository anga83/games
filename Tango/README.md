# Tango (Plain JS Version)

Leichtgewichtige Implementierung des Tango / Binary Puzzle Spiels (ähnlich Takuzu) ohne Build-Tooling: nur HTML, CSS, ES-Module und optional ein einfacher Static-Server (z.B. Python http.server).

## Features
- Größen: 4x4, 6x6, 8x8, 10x10 (gerade N)
- Schwierigkeiten: easy / medium / hard (steuert Anzahl gegebener Zellen & Constraint-Dichte)
- Regeln: max zwei gleiche in Folge, gleich viele Sonnen / Monde je Zeile & Spalte, Gleich/Unterschied-Constraints
- Generator garantiert eindeutige Lösung (Backtracking + Reduktion)
- Aktionen: Neu, Zurücksetzen, Prüfen, Fehler entfernen, Lösung anzeigen, Auto-Check
- Optik & Controls an Sudoku Vorlage angelehnt für konsistente UI
- Dark/Light Theme Toggle

## Nutzung
Im Verzeichnis `TangoPlain` einen lokalen Server starten (wegen ES-Modules):

```bash
cd TangoPlain
python3 -m http.server 8010
```

Danach im Browser: http://localhost:8010/

(Alternativ jeden einfachen Static-Server verwenden.)

## Struktur
- `index.html` – UI und Controls
- `styles.css` – basiert auf Sudoku Styles, plus Tango-spezifische Ergänzungen
- `src/generator.js` – Puzzle-Erzeugung & Solver
- `src/board.js` – DOM Rendering & Interaktion
- `src/main.js` – Bootstrapping & Event-Logik
- `src/utils.js` – Helfer

## Weiteres / Ideen
- Visuelle Hilfen (automatische Hinweise) für erzwungene Züge
- Teilen-Export (Emoji Grid) ähnlich Wordle
- Zeitmessung & Highscore lokal
- Mobile Gesten (Swipe für Sonne/Mond)
- Accessibility & Tastatur-Shortcuts

Viel Spaß!
