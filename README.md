# Wörtel – deutsches Wordle fürs iPhone

Eine Web-App (PWA): läuft im Vollbild vom Home-Bildschirm und auch offline.

## Dateien
- `index.html` – das komplette Spiel inkl. Wortliste
- `manifest.json`, `sw.js` – App-Beschreibung und Offline-Speicher
- `icon-*.png` – App-Icons

## Aufs iPhone bringen
1. Das Spiel unter `https://teijan.github.io/woertel/` aufrufen.
2. Auf dem iPhone in **Safari** öffnen → Teilen-Symbol → **Zum Home-Bildschirm**.

Ab dann startet Wörtel wie eine App und funktioniert ohne Internet.

## Anpassen
- Wörter ergänzen: in `index.html` in der Liste `RAW` (Großbuchstaben, genau 5 Zeichen, Umlaute erlaubt, kein ß).
- Nach Änderungen in `sw.js` die `VERSION` hochzählen, damit das iPhone die neue Fassung lädt.
