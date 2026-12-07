# Wörtel – deutsches Wordle fürs iPhone

Eine Web-App (PWA): läuft im Vollbild vom Home-Bildschirm und auch offline.

## Dateien
- `index.html` – das komplette Spiel inkl. Wortliste
- `manifest.json`, `sw.js` – App-Beschreibung und Offline-Speicher
- `icon-*.png` – App-Icons

## Aufs iPhone bringen (GitHub Pages, kostenlos)
1. Auf github.com ein neues öffentliches Repository anlegen, z. B. `woertel`.
2. Alle Dateien dieses Ordners hochladen („Add file → Upload files“).
3. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
4. Nach ca. 1 Minute ist das Spiel unter `https://<dein-name>.github.io/woertel/` erreichbar.
5. Auf dem iPhone in **Safari** öffnen → Teilen-Symbol → **Zum Home-Bildschirm**.

Ab dann startet Wörtel wie eine App und funktioniert ohne Internet.

## Anpassen
- Wörter ergänzen: in `index.html` in der Liste `RAW` (Großbuchstaben, genau 5 Zeichen, Umlaute erlaubt, kein ß).
- Nach Änderungen in `sw.js` die `VERSION` hochzählen, damit das iPhone die neue Fassung lädt.
