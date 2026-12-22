# Dart (zuhause) – Projektgedächtnis

Private Offline-PWA zum Zählen von Dartspielen zuhause, mit Spielerprofilen und Statistiken. Kein Login, keine Cloud, Daten nur auf dem Gerät. Erstellt nach Skill `app-handy-offline`.

- Repository: https://github.com/MOTDF2/Dart (öffentlich)
- Hosting-URL: https://motdf2.github.io/Dart/
- Stand: Version 6 (CACHE_NAME `dart-zuhause-v6`)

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
- `players`: `[{id, name, color, archived, created, guest?, hidden?, bot?}]` – Gäste: `guest:true, archived:true`, nicht in Ranglisten, wiederverwendbar; `hidden` = entfernt, aber mit Partien. Computer: `id:'bot0'…'bot4'`, `bot:true, guest:true`
- `games`: `[{id, mode, cfg, players, turns, pending, inputMode, status, winner, created, updated, ended, nextTarget?, teams?, shortPad?}]`
  - `teams`: `[[ids],[ids]]` in Wurfreihenfolge, `players` enthält alle. `winner` ist dann `T0`/`T1`, sonst eine Spieler-ID
  - Cricket: `cfg.legsBo`, `cfg.setsBo` (fehlt = 1)
  - `mode`: `x01`, `cricket`, `atc`, `killer`, `shanghai`, `halveit`, `countup`, `bobs27`, `cotrain`, `g121` (fehlt = `x01`)
  - X01: `cfg:{start, inRule:'single'|'double', outRule:'double'|'master'|'single', legsBo, setsBo}, players:[ids in Wurfreihenfolge], turns:[...], pending:[[s,m]...], inputMode:'total'|'dart', status:'running'|'done'|'aborted', winner, created, updated, ended}]`
  - Aufnahme pro Pfeil: `{d:[[segment, multiplikator], ...]}` – Segment 0 = Miss, 25 = Bull-Ring (m=2 → Bull 50)
  - Aufnahme Gesamt: `{t:punkte, fd?:pfeile beim Finish, dd?:pfeile aufs Doppel}`
  - Andere Modi: `cfg` = Optionen des Modus (siehe `MODES[..].fields`), Killer zusätzlich `cfg.numbers {playerId: zahl}`. Aufnahmen `{d:[...]}`; Count Up auch `{t}`; Checkout-Training `{t:rest, res:0–3}` (`nextTarget` = aktueller Rest); 121 `{res:0|3|6|9}`.
- `settings`: `{inputMode, askDouble, speak, keepAwake (Standard true), backupDays (Standard 180), lastBackup, firstUse, lastCfg, lastMode, modeCfg{mode:opts}, lastOrder}`

**Wichtig:** Spielstand, Legs, Sets, Bust usw. werden nie gespeichert, sondern immer per `replay(game)` (X01) bzw. `replayGen(game)` (übrige Modi, Engine in `MODES`) aus `turns` neu berechnet. Neuer Modus = Eintrag in `MODES` (init, dart/total, turnStart/turnEnd, maxRounds, isOut, score, main, sub, pad) plus `MODE_ORDER` und `MODE_METRICS`. Undo = letzte Aufnahme entfernen. Statistiken werden ebenso aus den Aufnahmen berechnet (`collectStats`).

## Datensicherheit (v5, nicht wieder vereinfachen)
- `Storage.get/set` werfen bei Fehlern, nach 3 Versuchen mit neu geöffneter Verbindung (WebKit-Bug 277615: iOS kappt die Verbindung im Hintergrund).
- Schreibfehler → Warnung `#storageAlert` und Notkopie in `localStorage` (`dart-zuhause-notkopie`), wird beim nächsten Start eingespielt und gelöscht.
- Lesefehler beim Start → Fehlerseite, `storageReady` bleibt `false`, es wird nichts geschrieben.
- `validGame` prüft jede Partie beim Laden und beim Import. Nicht lesbare landen in `badGames`: unsichtbar, aber mitgespeichert.
- `sw.js`: Neue Version übernimmt nur, wenn alle Dateien im Cache liegen.

## Backup-Format
JSON `{app:'dart-zuhause', version:3, exported, players, games, settings}` (v3 seit Teams und Computer-Gegner; v1 und v2 werden weiterhin gelesen). Import prüft `app` und `version`, überspringt fehlerhafte Einträge, fragt vor dem Ersetzen. `lastBackup` des Geräts bleibt beim Import erhalten.

## Parteien, Teams, Computer (v6)
- Spielstände laufen pro Partei (`sidesOf`, `sideOf`, `sideName`), Aufnahmen gehören dem Werfer (`rec.p`), Partei in `rec.side`. In den `MODES`-Funktionen sind `g.players` und `pid` immer Parteien.
- Im Team wechseln sich die Mitglieder ab, auch über Legs hinweg (`throwerOf`). Teams nicht bei `noTeams` (Bob's 27, Checkout-Training, 121).
- Teampartien: Average, Checkouts und MPR pro Werfer, Sieg fürs ganze Team, kein «Bestes Leg», keine Punkte-Bestwerte.
- Partien mit Computer zählen für Averages, nicht für Siegquote und Direktvergleich (`isRanked`).
- Computer: Zielwahl `botAim`, Streuung `sigma` (mm) in `BOT_LEVELS`, per Simulation auf den angegebenen X01-Average abgestimmt. ↶ nimmt seine Würfe mit zurück.
- Cricket mit Legs: `endLeg` in `replayGen`; unentschiedenes Leg zählt für niemanden.
- Matchstatistik: `matchStatsHtml` (Spielende und Partiedetails).

## Fachregeln
- Legs/Sets als «Best of N» → zum Sieg nötig `floor(N/2)+1`. Leg-Anwurf rotiert mit jedem Leg.
- Bust zählt für Averages immer 3 Pfeile (beide Eingabearten).
- Gleichstand am Spielende: kein Sieger (`winner` null, «Unentschieden»). Alte Partien korrigiert `fixWinner` beim Laden.
- «Bestes Leg» und «Pfeile pro Leg» getrennt nach Startpunkten und Regeln (`legKey`).
- Bust: Rest < 0; Rest 1 bei Double-/Master-Out; Rest 0 ohne gültigen Schlusspfeil.
- Double-In: Pfeile vor dem ersten Doppel zählen 0 (Pfeile zählen trotzdem). Bei Gesamteingabe gilt: Wert > 0 = eingestiegen.
- Unmögliche Aufnahmen: 163, 166, 169, 172, 173, 175, 176, 178, 179, > 180.
- Checkout-Vorschlag wird algorithmisch berechnet (wenigste Pfeile, Präferenz T20/T19, Finish D20/D16/D8…), keine feste Tabelle.
- Checkout-Quote = Finishes ÷ Pfeile aufs Doppel. Pro Pfeil automatisch (Doppelchance = Rest gerade ≤ 40 oder 50, bei Master-Out auch Triple-Rest ≤ 60). Single-Out zählt nicht. Bei Gesamteingabe Nachfrage beim Finish und bei Rest ≤ 50 (abschaltbar); Aufnahmen ohne Angabe zählen nicht. Näherung: Doppelversuche bei Rest > 50 innerhalb einer Gesamtaufnahme werden nicht erfasst.
- Abgebrochene Partien («Statistik behalten») zählen für Average usw., nicht für Spiele/Siege.
- Spieler werden archiviert statt gelöscht.
- Weitere Modi ausser Cricket immer 1 Leg. Regeln stehen im Modus-Eintrag (`rules`) und in der App (Neues Spiel, Menü ⋯ → Regeln). Gregi hat die Regeln nicht einzeln abgenommen; gewählte Standardregeln:
  - Cricket: 15–20 + Bull, 3 Marks schliessen; Standard/No Score/Cut-Throat; optionales Rundenlimit, danach entscheiden Punkte. MPR = Marks ÷ Pfeile × 3 (alle Marks inkl. Überzählige).
  - Around the Clock: 1–20, Bull; Varianten jedes Segment / nur Doppel / nur Triple (beim Bull dann Bull 50).
  - Killer: zufällige Zahlen, eigenes Doppel → Killer, Doppel der Gegner nimmt Leben, eigenes Doppel als Killer kostet eigenes Leben.
  - Shanghai: 7 oder 20 Runden, S+D+T in einer Aufnahme = Sofortsieg.
  - Halve-It: 12, 13, 14, Doppel, 15, 16, 17, Triple, 18, 19, 20, Bull; ohne Treffer halbieren (abgerundet), Start 0.
  - Bob's 27: Start 27, D1–D20, Bull; Treffer +Wert, Runde ohne Treffer −Wert; optional raus bei ≤ 0.
  - 121: 9 Pfeile pro Versuch; geschafft → +1, sonst gleiche Zahl.
- «Neues Spiel» gegliedert in Modus / Einstellungen / Spieler. Jeder Titel hat einen Info-Knopf (ⓘ); Texte in `INFO` (Schlüssel `modus.feld`, `grp.Gruppe`, `players`), Kurzbeschreibungen der Modi in `MODE_SHORT`. Neue Einstellung → auch INFO-Text ergänzen.
- Siegquote ohne Solo-Spiele. Trefferbild nur aus Pfeil-Eingabe mit vollem Tastenfeld (X01, Halve-It, Count Up; Cricket nur alte Partien ohne `shortPad`).
- Nach Spielende zeigt `#pad` die Tasten Zurück / Übersicht / Revanche. Textfarbe auf Akzentfarbe immer `var(--on-accent)`.

## iOS
- Display wach halten: Screen Wake Lock API (`updateWakeLock`), aktiv nur bei laufendem Spiel in der Spielansicht; wird bei Rückkehr in die App neu angefordert. In der iPhone-Homescreen-App erst ab iOS 18.4 (WebKit-Bug 254545), ältere iOS ohne Wirkung.
- Spielerfarben: 16 Farben in `COLORS` (Reihenfolge nicht ändern, neue nur anhängen).
Layout nach Skill Anhang A (fixe Kopfzeile, fixe Fusszeile bzw. Eingabefeld `#pad`, Höhen per JS gemessen, Sheets auf visualViewport). Status-Bar `default`.

## Offene Punkte
- Phasen 1–3 umgesetzt (v2). Sprachansage nutzt `speechSynthesis` (de-DE); offline auf iOS ungeprüft.
- Mögliche Erweiterungen: Querformat/Tablet-Ansicht, genauere Checkout-Quote bei Gesamteingabe.
- Auf echtem iPhone ungeprüft: Teilen-Menü, Sprachansage, Wake Lock.
