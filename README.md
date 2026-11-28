# F1 · Österreich – Kalender, Livestreams & Ergebnisse

Formel-1-Saisonübersicht aus österreichischer Sicht: Rennkalender mit Links zu den Livestreams und Replays auf **ORF ON** und **ServusTV On**, komplette Ergebnislisten pro Session (inkl. Startaufstellung und Strafen) sowie Fahrer- und Team-WM.

## Aufbau

```
index.html        Die komplette Website (HTML, CSS und JS in einer Datei)
data/seasons.json Liste der Saisons + Standard-Saison
data/2026.json    Saison 2026: Kalender, Sender, Links, Ergebnisse, WM-Stand
data/2027.json    Saison 2027: Kalender und Senderaufteilung
```

Die Website lädt die JSON-Dateien direkt von GitHub:
`https://raw.githubusercontent.com/hambergercode/F1/main/data/…`
Ist GitHub nicht erreichbar, nimmt sie den lokalen Ordner `./data/`. Eine Datenbank ist nicht nötig.

## Auf den eigenen Server laden

1. `index.html` in das gewünschte Verzeichnis auf dem Webserver hochladen (z. B. `hamberger.me/f1/`).
2. Optional zusätzlich den Ordner `data/` daneben hochladen, damit die Seite auch ohne GitHub funktioniert.

Daten-Updates landen nur im Repo – die Website zeigt sie automatisch an (Cache max. ca. 5 Minuten).

## Datenformat (Kurzfassung)

Jede Saison-Datei enthält:

- `standingsNote`, `standingsAfterRound`: Text und Runde, nach der der WM-Stand gilt (für die Berechnung der Restpunkte).
- `drivers`: `{ "VER": {"n":"Max Verstappen","no":3,"team":"redbull","pts":304}, … }`
- `teams`: `{ "mercedes": 666, … }`
- `extraDrivers`: Testfahrer (nur Name/Team, keine Punkte).
- `races[]`: pro Wochenende `id, round, name, flag, circuit, tv ("orf" | "servus" | "tbd"), note, teamOverride, sessions[]`.
- `sessions[]`: `t` (FP1, FP2, FP3, SQ, S, Q, R), `start` (UTC, ISO), optional `est` (Zeit geschätzt),
  `live` / `replay` (Direktlinks), `alt` (`{"tv":"servus","url":…}` = Re-Live beim anderen Sender), `until` (Replay-Ablauf),
  `res` (Top 3 als Kürzel), `results` (komplette Liste), `notes` (Strafen), bei `R` zusätzlich `grid` und `gridNotes`.

Format von `results`:
- Training: `[pos, kürzel, zeit/abstand, runden]`
- Qualifying / Sprint-Quali: `[pos, kürzel, Q1, Q2, Q3]`
- Sprint / Rennen: `[pos, kürzel, runden, zeit/abstand/status, punkte]`

Quellen: formula1.com (Ergebnisse), ORF ON, ServusTV On.
