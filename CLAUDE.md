# Dart (zuhause) – Projektgedächtnis

Private Offline-PWA zum Zählen von Dartspielen zuhause, mit Spielerprofilen und Statistiken. Kein Login, keine Cloud, Daten nur auf dem Gerät. Erstellt nach Skill `app-handy-offline`.

- Repository: https://github.com/MOTDF2/Dart (öffentlich)
- Hosting-URL: https://motdf2.github.io/Dart/
- Stand: Phase 1, Version 1 (CACHE_NAME `dart-zuhause-v1`)

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | gesamte App (HTML, CSS, JS inline) |
| `sw.js` | Service Worker, network-first für HTML, Icons cache-first |
| `manifest.json` | PWA-Manifest |
| `icon-192.png`, `icon-512.png` | Icons (Variante 1 «Volltreffer»: Scheibe mit Pfeil im Bull auf Grün) |
| `CLAUDE.md` | diese Datei |

## Pflichtschritte bei jeder Änderung
1. `CACHE_NAME` in `sw.js` hochzählen (App zeigt Version daraus an).
2. Prüfskript (Skill Anhang D) laufen lassen, Browsertest 390 × 844.
3. Diese Datei nachführen.
4. Git: Branch → PR → selbst mergen (sobald Repo erreichbar). Commit-Nachricht deutsch mit Version.

## Datenmodell (IndexedDB `dart-zuhause-db`, Store `kv` – Namen NIE ändern)
- `players`: `[{id, name, color, archived, created}]`
- `games`: `[{id, mode:'x01', cfg:{start, inRule:'single'|'double', outRule:'double'|'master'|'single', legsBo, setsBo}, players:[ids in Wurfreihenfolge], turns:[...], pending:[[s,m]...], inputMode:'total'|'dart', status:'running'|'done'|'aborted', winner, created, updated, ended}]`
  - Aufnahme pro Pfeil: `{d:[[segment, multiplikator], ...]}` – Segment 0 = Miss, 25 = Bull-Ring (m=2 → Bull 50)
  - Aufnahme Gesamt: `{t:punkte, fd?:pfeile beim Finish, dd?:pfeile aufs Doppel}`
- `settings`: `{inputMode, askDouble, backupDays (Standard 180), lastBackup, firstUse, lastCfg}`

**Wichtig:** Spielstand, Legs, Sets, Bust usw. werden nie gespeichert, sondern immer per `replay(game)` aus `turns` neu berechnet. Undo = letzte Aufnahme entfernen. Statistiken werden ebenso aus den Aufnahmen berechnet (`collectStats`).

## Backup-Format
JSON `{app:'dart-zuhause', version:1, exported, players, games, settings}`. Import prüft `app` und `version`, überspringt fehlerhafte Einträge, fragt vor dem Ersetzen. `lastBackup` des Geräts bleibt beim Import erhalten.

## Fachregeln
- Legs/Sets als «Best of N» → zum Sieg nötig `floor(N/2)+1`. Leg-Anwurf rotiert mit jedem Leg.
- Bust: Rest < 0; Rest 1 bei Double-/Master-Out; Rest 0 ohne gültigen Schlusspfeil.
- Double-In: Pfeile vor dem ersten Doppel zählen 0 (Pfeile zählen trotzdem). Bei Gesamteingabe gilt: Wert > 0 = eingestiegen.
- Unmögliche Aufnahmen: 163, 166, 169, 172, 173, 175, 176, 178, 179, > 180.
- Checkout-Vorschlag wird algorithmisch berechnet (wenigste Pfeile, Präferenz T20/T19, Finish D20/D16/D8…), keine feste Tabelle.
- Checkout-Quote = Finishes ÷ Pfeile aufs Doppel. Pro Pfeil automatisch (Doppelchance = Rest gerade ≤ 40 oder 50). Bei Gesamteingabe Nachfrage beim Finish und bei Rest ≤ 50 (abschaltbar); Aufnahmen ohne Angabe zählen nicht. Näherung: Doppelversuche bei Rest > 50 innerhalb einer Gesamtaufnahme werden nicht erfasst.
- Abgebrochene Partien («Statistik behalten») zählen für Average usw., nicht für Spiele/Siege.
- Spieler werden archiviert statt gelöscht.

## iOS
Layout nach Skill Anhang A (fixe Kopfzeile, fixe Fusszeile bzw. Eingabefeld `#pad`, Höhen per JS gemessen, Sheets auf visualViewport). Status-Bar `default`.

## Offene Punkte / Phasen
- Phase 2: Cricket (Standard, No Score, Cut-Throat), Around the Clock, Killer, Shanghai, Halve-It, Cricket-MPR, Gastspieler.
- Phase 3: Bob's 27, Checkout-Training, 121, Count Up, Heatmap/Trefferquote pro Feld (nur Pfeil-Eingabe), Direktvergleich, CSV-Export, Sprachansage (offline auf iOS ungeprüft).
