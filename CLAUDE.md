# CLAUDE.md – ErsteHilfe (QuickAid)

Offline-fähiger Erste-Hilfe-Leitfaden (Notfälle, Leitfäden, Wiederbelebung mit Taktgeber) unter `/ErsteHilfe/` auf GitHub Pages.
Kein Build, kein npm, kein Login, keine externen Requests: reines HTML/CSS/JS. Vorlage für Design und Muster von Cupulator.
Sprache in UI, Kommentaren und Commits: Deutsch. Ausführliche Beschreibung: `README.md`.

## Arbeitsweise
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push.
- Nicht das ganze Repo einlesen: per `grep -n` gezielt die betroffene Stelle öffnen.
- Vor dem Push selbst prüfen: JS-Syntax (`node --check`, Inline-Skripte), IDs/Referenzen, Hell + Dunkel, alle drei Anzeigearten.
- **Bei Änderungen an gecachten Dateien die Version in `sw.js` hochzählen** (Konstante `CACHE = 'quickaid-vN'`, neue Datei in `ASSETS`).
- Bei Änderung an Architektur oder Dateistruktur diese Datei im selben Commit anpassen (max. 150 Zeilen).
- Keine Secrets. Keine Schlüssel oder privaten Daten im Repo.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | komplette App: CSS (`<style>`), Markup aller Ansichten, Logik |
| `sw.js` | Service Worker (Seite Netz zuerst, Rest aus dem Cache) |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `manifest.json`, `icon.svg`, `icons/` | PWA |

## Hinweise
- Inhalte sind medizinische Hinweise: Texte nur mit Bedacht ändern, Notruf 112 immer sichtbar lassen (`.header-call-btn`, `.mini-call`).
- Symbole aus dem SVG-Sprite am Anfang des `<body>` (`<svg class="em"><use href="#i-…">`), keine Emojis. Suche baut sich aus `.card`/`.trauma-acc` auf, Alltagswörter in `WORDS`.
- Vorlesen (`startSay`) liest den Text der Karte, `SPOKEN` ändert nur die Aussprache. Persönliches nur lokal: `quickaid-zeiten` (Zeiten merken), `quickaid-pass` (Notfallpass), nie senden oder in Links aufnehmen.
- Theme in `localStorage['overall-theme']`, Bootstrap-Skript im `<head>`.

## Design
- Apple-Designsprache wie das mvs2-Dashboard: Systemschrift, Karten auf Grau, Linien-Symbole statt Emojis, Theme in `localStorage['overall-theme']`.
- Akzent Signalrot `#c62828`: `--accent` für Schrift/Symbole (dunkel heller), `--accent-fill` (auch `--blue-fill`, `--green-fill`) für Flächen mit weißer Schrift. Icon flach mit 45°-Langschatten.
- Neue Farben nur als CSS-Variable (hell **und** dunkel), nicht hart im Markup. `prefers-reduced-motion` beachten.

## Anzeigearten (Handy · Tablet · Desktop)
- Umsetzung hier: bewusst eine Spalte (720 px) auf allen Geräten, ab 1600 px Schrift größer; Touch-Block `(pointer: coarse)` am Ende des `<style>`.
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
