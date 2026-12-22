# Breathe Well

Multi-Technik-Atemapp als reine Web-App, die per [apk-builder](../apk-builder)
zu einer Android-APK wird. Läuft komplett offline, ohne Abhängigkeiten, alles
in einer Datei. Ziel: qualitativ mit den Bezahlversionen von
Othership/Breathwrk mithalten, ohne Internetzugriff und ohne
Gerätedaten-Zugriff. Seit v2.0 (2026-11-29) ist Wim Hof aus
[ice-breath](../ice-breath) als eigener Sitzungstyp hier eingebaut; Ice
Breath wird nach dem Gerätetest stillgelegt (siehe "Wim Hof" unten).

## Bauen

```powershell
cd "D:\claude code projects\breathe-well"
.\build.ps1 -Release
```

Baut *nicht* direkt mit `apk-builder`s eigenen Skripten, sondern über den
eigenen `build.ps1`-Wrapper, der nach dem Erzeugen des Projekts alles
nachpatcht/-kopiert, was apk-builder selbst nicht kann:

- **Portrait-Lock** (`android:screenOrientation="portrait"` im Manifest) -
  eine Atem-Session soll bei Drehung nicht neu aufgebaut werden.
- **Bildschirm bleibt während der Session wach**
  (`FLAG_KEEP_SCREEN_ON` in `MainActivity.onCreate`) - braucht anders als
  `WAKE_LOCK` keine Manifest-Permission. Zusätzlich fragt die Web-App selbst
  per `navigator.wakeLock` einen Screen-Wake-Lock an (Backup, falls der
  native Flag aus irgendeinem Grund nicht greift).
- **Predictive-Back-Handler** für die Zurück-Wischgeste (Details siehe
  [apk-builder/CLAUDE.md](../apk-builder/CLAUDE.md)).
- **Tägliche Erinnerung**: kopiert `android-src/*.java`
  (`ReminderScheduler`/`ReminderReceiver`/`BootReceiver`) ins generierte
  Projekt und registriert eine JS-Bridge (`AndroidReminders`) - Details im
  Abschnitt "Erinnerung" unten.

`-VersionCode` bei jeder Auslieferung hochzählen, sonst sind zwei
APK-Versionen für Android nicht unterscheidbar:

```powershell
.\build.ps1 -VersionName "1.1" -VersionCode 2 -Release -Install
```

Das Icon liegt bewusst **neben** `web\`, nicht darin - sonst wanderte es
zusätzlich als Web-Asset in die APK.

Getestet wird primär im Desktop-Browser über `node tools/serve.mjs` und
`http://localhost:8270/web/` (unter `file://` speichert localStorage nicht
zuverlässig). Selbsttest in der Konsole: `bwResTests()`. `?fast=1` an die URL anhängen, um alle Phasen-Dauern durch
10 zu teilen und eine komplette Session in Sekunden durchzuklicken.

## Technik-Engine

Eine Atemtechnik ist ein Eintrag in `TECHNIQUES` (Sekunden pro Phase +
Rundenzahl). Fünf Phasen-Slots in fester Reihenfolge -
`inhale → inhale2 → hold1 → exhale → hold2` - jede mit `seconds: 0`
überspringbar (`inhale2` ist ein optionaler kurzer zweiter Einatmer direkt
nach `inhale`, einzig für den Physiological Sigh gebraucht):

- **Box Breathing**: 4-4-4-4.
- **4-7-8**: 4s ein / 7s halten / 8s aus (kein zweiter Hold).
- **Coherent Breathing**: 5.5s ein / 5.5s aus (keine Holds).
- **Physiological Sigh**: 2s ein, 1s kurz nachatmen, 6s aus - Balban et al.
  2023 (Cell Reports Medicine): mit 5 min täglich über einen Monat das beste
  Ergebnis für die Stimmung; als 1-Minuten-Akuthilfe so gut wie Box.
- **Verlängertes Ausatmen**: 4s ein / 8s aus, keine Holds - einfaches
  1:2-Verhältnis, aktiviert über den langen Ausatem den Vagusnerv (Nestor,
  *Breath*).
- **Wechselatmung** (Nadi Shodhana): 4s ein / 2s halten / 4s aus, Seite
  (links/rechts) wechselt pro Runde - klassische Yoga-Technik.
- **Bienenatmung** (Bhramari): 4s ein / 6s aus mit Summen - erhöht laut
  Forschung das Stickstoffmonoxid in der Nase (Nestor, *Breath*).
- **Eigenes Muster**: `inhale`/`hold1`/`exhale`/`hold2` + Rundenzahl frei
  einstellbar (`settings.customPattern`; `inhale2` bewusst nicht im
  Custom-Editor, um das Formular einfach zu halten).
- **Bellows Breath** (Bhastrika): 1s ein / 1s aus, 20 Runden - energetisierend
  statt beruhigend, füllt die "Energize"-Kategorie, die sonst in keiner
  anderen Technik hier vorkommt. Immer im Sitzen, bei Schwindel abbrechen.
- **Sitali**: 5s ein durch die aufgerollte Zunge (Alternative Sitkari:
  durch die Zähne) / 5s aus durch die Nase. Seit 2.11 nicht mehr
  "Kühlatmung": die einzige Messstudie (Telles 2020) fand steigende statt
  sinkende Körpertemperatur.
- **Löwenatem** (Simhasana): 4s ein durch die Nase / 2s kräftiges "Ha" durch
  den Mund mit rausgestreckter Zunge - löst Kiefer-/Halsspannung und baut
  Frust ab; anderer Mechanismus als Bellows (Ausdruck/Lösen statt
  Stoffwechsel-Stimulation), deshalb kein Duplikat.

`resolveTechnique(id)` löst das auf ein Phasen-Array auf; die
Session-Engine (`startSession`/`tickActive`/`advancePhase`) kennt keine
technik-spezifischen Fälle, sondern läuft nur die Phasenliste ab - eine neue
Technik braucht in der Regel nur einen neuen `TECHNIQUES`-Eintrag, keine
neue Engine-Logik. Einzige Ausnahme ist die Wechselatmung: ihr
`alternates: true`-Flag lässt `beginPhaseVisuals()` den Hinweistext für
Ein-/Ausatmen abhängig von `session.roundIndex` (gerade/ungerade) per
`nostrilHint()` statt per `phase.hint` berechnen, weil die Seite pro Runde
wechselt statt technik-fest zu sein.

Anders als bei ice-breaths Wim-Hof-Zyklus endet hier jede Runde immer in
einem "leere Lunge"-Zustand (Ausatmen oder Halten-nach-Ausatmen), die
nächste Runde kann also direkt mit Einatmen weitermachen - kein
Übergangs-Gap zwischen Runden nötig.

Der Pacer-Kreis nutzt reines CSS `transform: scale()` mit geeastem Progress
(`easeInOut(t) = 0.5 - 0.5*cos(π·t)`); die Farbe (`.pacer-circle.empty`)
spiegelt nur, ob die Lunge gerade voll oder leer ist - kein WebGL (siehe
[hopper](../hopper): WebGL-Shader liefen im Desktop-Browser sauber, ruckelten
aber stark auf dem echten Gerät).

Timing läuft über Wall-Clock-Epoch-Deltas (`Date.now() - phaseStartEpoch`),
nicht akkumulierte Frame-Deltas, um Drift bei Throttling zu vermeiden.

## Datenmodell (localStorage)

Namespace `breathewell.*`, getrennt von ice-breaths `wimhof.*`:

- `breathewell.settings.v1` - Theme (`system`/`light`/`dark`), zuletzt
  verwendete Technik, Rundenzahl pro Standard-Technik, Custom-Pattern.
- `breathewell.sessions.v1` - Array abgeschlossener Sessions:
  ```js
  { techniqueId, params /* aufgelöste Phasenliste */, startedAt, endedAt,
    plannedRounds, completedRounds }
  ```

Wim Hof hat eigene Keys `breathewell.wimhof.settings.v1`, `.sessions.v1`,
`.badgesSeen.v1`, `.coldBest.v1`, `.safetyAccepted.v1`. Die Records sind
1:1 die von ice-breath (`wimhof.sessions.v1`):
```js
{ id, startedAt, endedAt, config: { breathsPerRound, roundCount, inhaleMs,
  exhaleMs, recoveryHoldSec }, rounds: [{ retentionMs, recoveryHoldMs,
  breathsCompleted }], avgRetentionMs, longestRetentionMs, totalDurationMs }
```
(sehr alte ice-breath-Records haben nur `medianRetentionMs`; `whAvgMs()`
rechnet dann aus `rounds`).

Nur `finishSession()` (vollständiger Abschluss aller Runden) schreibt einen
Record, `cancelSession()` nie - dieselbe Konvention wie bei ice-breath, weil
die Streak-Logik genau darauf aufbaut.

## Erinnerung (Android-Bruecke)

Eine reine WebView-App kann keine zuverlässige Erinnerung stellen, wenn die
App geschlossen ist - `setTimeout`/Service-Worker-Background-Sync sind in
Android-WebView (anders als vollem Chrome) nicht verlässlich. Deshalb gibt
es hier zum ersten Mal eine kleine native Bruecke:

- `MainActivity` registriert `webView.addJavascriptInterface(new
  ReminderBridge(), "AndroidReminders")` - sicher, weil die WebView
  ausschließlich das eigene gebündelte Asset lädt (`LocalWebViewClient`
  leitet jeden externen Link an den Browser weiter, lädt ihn nie selbst).
- `window.AndroidReminders.setReminder(hour, minute)` /
  `.cancelReminder()` werden aus den Einstellungen aufgerufen
  (`applyReminderSchedule()`); existiert nur in der echten APK, im
  Desktop-Browser bleibt es ein no-op (die UI ist trotzdem testbar, nur die
  tatsächliche Benachrichtigung nicht).
- `ReminderScheduler` (eigene `SharedPreferences`, nicht `localStorage` -
  die Receiver laufen außerhalb der WebView und könnten das nicht lesen)
  plant über `AlarmManager.setAndAllowWhileIdle(...)` genau einen Alarm für
  den nächsten Zeitpunkt - bewusst kein exaktes Repeating, das würde
  `SCHEDULE_EXACT_ALARM` brauchen; ein paar Minuten Drift sind für eine
  Atem-Erinnerung egal.
- `ReminderReceiver` zeigt die Benachrichtigung und plant direkt den
  nächsten Tag neu ein (Selbstverkettung statt Repeating-Alarm).
- `BootReceiver` plant nach einem Geräte-Neustart neu, weil
  `AlarmManager`-Alarme das nicht überleben.
- `POST_NOTIFICATIONS` (API 33+) wird erst angefragt, wenn der Nutzer die
  Erinnerung tatsächlich anschaltet - nicht beim App-Start.

Die drei Java-Klassen liegen als Quelldateien unter `android-src/` und
werden von `build.ps1` unverändert in das generierte Projekt kopiert (statt
als PowerShell-String-Patch generiert zu werden).

## Streak

Ohne Argument zählen Technik- und Wim-Hof-Sessions gemeinsam (Home, Verlauf).
Die Wim-Hof-Bestenliste und die Abzeichen rechnen nur mit `whSessions`,
damit der aus Ice Breath übernommene Streak gleich bleibt.

Kalendertagbasiert (`dayKey()` + sortierte Menge distinkter Tage), DST-sicher
über Tages-Arithmetik statt roher Millisekunden-Differenzen - identisch zu
ice-breaths Implementierung.

## Aktueller Stand

Die Versionen 2.1 bis 2.10 sind in CLAUDE.md ("Aktueller Stand") beschrieben.

**v2.11 (code 24, 2026-12-13) - Studienlage und Fixes**: aus der
Studien-Recherche (Claude-Doc "Breathe Well: Studienlage zu den
Atemtechniken") und dem Repo-Check:
- **Standard-Dauer ~5 min** für die beruhigenden Techniken (Box 19,
  Coherent 27, Physiological Sigh 33, Verlängertes Ausatmen 25, Wechselatmung
  30, Bienenatmung 30 Runden; vorher 40-110 s). Studien finden Wirkung ab
  etwa 5 min/Tag (Bentley 2023, Balban 2023). Wer noch die alten
  Voreinstellungen hatte, bekommt einmalig die neuen (`settings.rounds511`),
  selbst gewählte Werte bleiben. Stepper und "zu leicht/zu schwer" springen
  dort um `ROUNDS_META[id].step` (2-3 Runden, etwa eine halbe Minute).
  4-7-8, Bellows, Sitali, Löwenatem bleiben kurz.
- **Pause**: Knopf in der Session, außerdem pausiert der Abbrechen-Dialog
  und das Verlassen der App (`visibilitychange` hidden). Weiter nur per
  Knopf. `record.pausedMs` wird über `sessionDurMs()` von der Dauer
  abgezogen (Export `atmung_min`, Tagesminuten, Abend-Studie, Verlauf).
  Nicht im Resonanz-Finder (Knopf ausgeblendet), Wim Hof unverändert.
- **Serie und "Min. heute"** zählen das Apnoe-Training mit, wie der Export
  (`atmung_ok`). BOLT allein zählt weiterhin nicht.
- **Sicherheit**: allgemeiner Hinweis einmal auf der Startseite
  (`settings.safetyOk`) und dauerhaft in den Einstellungen; Hinweis vor der
  ersten Bellows-Session (`settings.bellowsOk`); Wim-Hof-Hinweise um
  Panikstörung, Essen/Schlafen und "eine Stunde kein Apnoe" ergänzt; Apnoe
  warnt, wenn Wim Hof weniger als eine Stunde her ist.
- **Texte ohne unbelegte Versprechen**: Sitali ohne "Kühlatmung", 4-7-8 ohne
  "hilft beim Einschlafen", Löwenatem ohne Wirkversprechen, Coherent und
  Resonanz mit "ruhig, nicht zu tief", Apnoe-Tabellen ehrlich eingeordnet.
- Export-Format unverändert (nur das Label "Sitali" statt "Sitali
  (Kühlatmung)").
Selbsttest 37/37, im Browser durchgespielt; am Gerät offen.

**v2.12 (code 25, 2026-12-13) - Üben leichter machen, Wirkung sichtbar**
(Roadmap-Punkte 2.12 bis 2.15 aus dem App-Vergleich, in einer Version):
- **Ruhemodus**: Knopf ☾ in der Session (und "Ruhemodus als Standard" in den
  Einstellungen, `settings.quietMode`) legt einen schwarzen Schleier über
  alles; Tippen zeigt den Kreis 4 s (`quietPeek`). Der Bildschirm bleibt an
  (OLED-Schwarz), denn gesperrt pausiert die Session wie in 2.11: die WebView
  hat im Hintergrund keine verlässliche Uhr, ein Vordergrund-Dienst würde
  daran nichts ändern. Nicht bei Kamera-Puls und Finder. Dazu optional
  **Sekunden-Ticks** (`settings.ticksOn`, `cueTick`).
- **Programme** (`PROGRAMS`, `settings.program = {id, start}`): "28 Tage
  zyklisches Seufzen" (5 min, Balban 2023), "4 Wochen Resonanz-Training"
  (10 dann 15 min), "Einstieg: 7 Tage, 7 Techniken". Fortschritt nur aus dem
  Verlauf (`programProgress`: Technik des Tages mit mindestens 80 % der
  Minuten), verpasste Tage setzen nicht zurück. Startkarte unter der
  Heute-Karte; `startProgramStep` setzt die Runden aus den Minuten
  (`programRounds`), `record.program` markiert die Session.
- **Check-in** (`settings.checkinOn`, Standard an): Anspannung 1-5 vor dem
  Countdown (Stage `checkin`, Zeit beginnt erst danach) und auf der
  Zusammenfassung, `record.checkin = {pre, post}`. Verlauf zeigt "Was dir
  hilft" (`checkinStats`, ab 3 Check-ins je Technik, 60 Tage). Export: nur
  im Textteil ", Anspannung 4→2", JSON unverändert.
- **Kohärenz-Trend**: Tageswert aus Resonanz-Sessions mit gutem Signal
  (`cohDaily`), Ø 7 gegen 7 Tage (`cohTrend`) und 30-Tage-Kurve
  (`trendChart`) im Verlauf.
- Fix: `renderHome` stolperte über Karten ohne "Zuletzt"-Marke.
Selbsttest 42/42, Abläufe im Browser durchgespielt; am Gerät offen.

**v2.13 (code 26, 2026-12-15) - Fixes aus dem Gerätetest 2.12**
- **Wim Hof pausiert jetzt** wie die Techniken: Knopf "Pause"/"▶ Weiter",
  automatisch beim Verlassen der App (Bildschirm aus) und im
  Abbrechen-Dialog (`whPause`/`whResume`, `wh.pausedMs` geht nicht in
  `totalDurationMs` ein). Nicht im Atem-Halt: dessen Zeit ist echte Zeit.
- **BOLT, zweite Messung am Tag**: Tageswert bleibt die erste Messung
  (Gewöhnung macht spätere Messungen länger), aber die Auswertung sagt es
  jetzt (`boltFirstNote`), und die Startkarte nennt die späteren Werte
  ("erste Messung; danach 28 s").
- **Statusleiste**: fester Streifen in Höhe der Statusleiste (`body::before`,
  hell in Petrol), damit gescrollter Inhalt nicht mehr unter Uhrzeit/Akku
  läuft. Nicht in den Sessions.
Selbsttest 43/43; Wim-Hof-Pause (Knopf und Verlassen), BOLT-Texte und
Streifen im Browser geprüft; am Gerät offen.

**v2.14 (code 27, 2026-12-15) - BOLT auf der Startseite**
Gerätetest 2.13: Wim-Hof-Pause und Statusleiste ok, aber die Startseite blieb
nach einer zweiten BOLT-Messung beim ersten Wert. Jetzt zeigen Heute-Karte und
BOLT-Karte die letzte Messung (`boltLast`), die Karte nennt alle des Tages
("Heute 10 s → 22 s. Tageswert ist die erste Messung"). Tageswert für Trend,
Verlauf und Export bleibt die erste Messung (`boltDaily`). Selbsttest 43/43.

**v2.15 (code 28, 2026-12-15) - Puls vor und nach der Übung**
Statt eines eigenen Morgen-Checks (Puls/HRV am Morgen misst schon das
Körper-Labor, Daniels Entscheidung): Einstellung "Puls vor und nach der
Übung" (`settings.pulseCheck`, Standard aus). Nach dem Check-in 30 s
Kamera-Puls (Stage `pulsecheck`, `pulseMeasure`, `PC_SEC`, im Browser
`?pcSec=16`), die Zeit der Übung beginnt erst danach; auf der
Zusammenfassung "Nachher messen". Ergebnis nur bei Signal ≥ `MIN_Q`.
`record.puls = {pre, post}`; Export nur im Text ", Puls 72→64", JSON
unverändert. Nicht bei Sessions mit Live-Puls und nicht im Finder.
Selbsttest 44/44; Ablauf mit Kamera-Attrappe im Browser durchgespielt.

**v2.16 (code 29, 2026-12-16) - Fix Pulsmessung**
Gerätetest 2.15 am Pixel: Messung mit Finger ok (69 → 69/min), kein Signal,
Überspringen und Abbrechen ok, Kamera wird freigegeben. Fehler: im
Abbrechen-Dialog (und bei Pause) lief die Vorher-Messung weiter. Jetzt stoppt
Pause die Kamera, "Weiter" misst neu. Außerdem zählen die 30 s erst, wenn ein
brauchbares Signal da ist (`tGo`); ohne Signal nach `PC_WAIT` (45 s) geht es
ohne Puls weiter. Selbsttest 44/44, Pause/Weiter mit Attrappe geprüft.

**v2.17 (code 30, 2026-12-22) - Code-Durchsicht**
Alle Punkte vor der Änderung im Browser nachgestellt, danach geprüft:
- **Resonanz-Finder hing nach App-Wechsel fest**: er pausierte, hatte aber
  keinen Weiter-Knopf. Jetzt erscheint "Weiter", und die laufende Stufe
  beginnt von vorn (Einschwingen).
- **Kamera und Blitz** gehen bei jeder Pause aus, ebenso wenn man die
  Nachher-Messung mit "Fertig", Zurück oder App-Wechsel verlässt.
- **Session-Uhr** (`sessS`, `session.skipS`): Takt, Puls und Atem-Sensor
  rechnen ohne Pausen, eine Pause verfälscht die Auswertung nicht mehr.
- **Check-in/Puls vorher**: App-Wechsel oder Pause davor verlängerten den
  Countdown um die Wartezeit und kürzten die gespeicherte Dauer.
- **Apnoe**: Töne kamen nur, wenn vorher eine andere Übung lief (`audioInit`
  fehlte). Im Hintergrund steht die Tabelle still, ein laufender Halt zählt
  als nicht gehalten (`apnAway`/`apnBack`). Apnoe steht jetzt im Verlauf.
- **Zurück** schließt einen offenen Dialog oder den Export, ohne die Seite zu
  verlassen.
- **Startseite** rechnet bei Rückkehr in die App neu (nach Mitternacht stand
  dort noch der Vortag); ein Programm-Start in der Zukunft stürzt nicht ab.
- **HealthLog** bekommt den Export sofort beim Verlassen der App.
- **Akku**: die Animationsschleife läuft nur noch während einer Session.
- Kleines: Doppeltipp beendet den Wim-Hof-Halt nicht (1 s Sperre), "1 Tag",
  "1 Runde", "< 1 Min", Seiten öffnen oben.
Export-Format und Datenmodell unverändert. Selbsttest 46/46; am Gerät offen.

Früherer Stand (v1.x bis 2.0):

**Stage 1** (device-getestet auf dem Pixel 11 Pro, Feedback eingearbeitet):
Box, 4-7-8, Coherent, Custom; rein visueller Pacer ohne Audio; Verlauf mit
Streak + Technik-Breakdown; Theme System/Hell/Dunkel; Nase/Mund-Hinweise pro
Technik; Predictive-Back-Fix für die Zurück-Wischgeste (siehe
[apk-builder/CLAUDE.md](../apk-builder/CLAUDE.md)).

**Stage 2 - mehr Techniken** (gebaut, noch nicht geräte-getestet): vier
recherchierte, evidenzbasierte Techniken ergänzt - Physiological Sigh,
Verlängertes Ausatmen, Wechselatmung, Bienenatmung (Details siehe
"Technik-Engine" oben).

**Stage 3 - Vibration**: kurzer Puls bei Einatmen/Ausatmen, doppelter Puls
bei Halten-Phasen, langes Abschluss-Muster bei Session-Ende (`VIB`-Tabelle +
`vibrateForPhase()`), per Toggle in den Einstellungen abschaltbar (Default
an). Nutzt dieselbe `navigator.vibrate()`-API wie ice-breath.

**Stage 7 - Audio**: wie bei ice-breath per Web Audio API zur Laufzeit
synthetisierte Töne, keine Audiodateien - aufsteigender Ton bei Einatmen,
absteigender bei Ausatmen, tieferer Ton bei Halten-Phasen
(`cueInhale`/`cueExhale`/`cueHoldStart`/`cueSessionDone`, `audioForPhase()`
parallel zu `vibrateForPhase()`), eigener Toggle "Ton bei Phasenwechsel"
(Default an). `audioInit()` erzeugt den `AudioContext` in `startSession()` -
muss aus einer echten Nutzergeste laufen (Browser-Autoplay-Policy), Klick
auf "Starten" erfüllt das.

Stage 2 + 3 device-getestet auf dem Pixel 11 Pro, vom Nutzer bestätigt
("klappt gut").

**Stage 2b - Bellows Breath**: energetisierende Technik ergänzt (siehe
"Technik-Engine" oben), schließt die bis dahin fehlende "Energize"-Kategorie.

**Stage 4 - Tägliche Erinnerung** (gebaut, noch nicht geräte-getestet -
braucht echten Geräte-Neustart-Test): siehe Abschnitt "Erinnerung" oben.
Erste Stage, die über reines WebView-JS hinausgeht (JS-Bridge,
AlarmManager, BroadcastReceiver, Laufzeit-Permission).

**Stage 6 - Adaptive Rundenzahl** (gebaut, noch nicht geräte-getestet):
siehe Abschnitt oben. Apnoe-Training kam später doch dazu (v2.10), mit eigener
Engine statt über die fest getaktete Session-Engine.

Audio (Stage 7) ist gebaut, siehe oben - noch nicht mit echtem Ton auf dem
Gerät gehört (nur im Browser auf Fehlerfreiheit geprüft).

**Review-Fixes (v1.7, 2026-09-15, im Browser verifiziert)**: Physiological
Sigh - der Kreis springt zwischen Einatmen und Nachatmen nicht mehr auf klein
zurück (Phasen haben jetzt `fromScale`/`toScale`, Einatmen 0.55→0.85,
Nachatmen 0.85→1.0); Feedback-Knöpfe rechnen vom Ausgangswert der Summary
aus statt zu kumulieren (dreimal "Zu leicht" = +1, nicht +3); Verlängertes
Ausatmen behält 1:2 (siehe unten); höchstens ein Verlaufseintrag "weg vom
Home" (`goHome()` baut ihn per `history.back()` ab) - vorher musste man auf
dem Home mehrfach Zurück drücken, bis die App schließt.

**Edge-to-Edge (v1.10, versionCode 11, 2026-10-25)**: ab targetSdk 35 liegt
die App hinter Status- und Navigationsleiste, `env(safe-area-inset-*)`
liefert im WebView 0. `.screen` und `.session-top` polstern jetzt mit
`var(--sat)` / `var(--sab)`; die echten Werte setzt das apk-builder-Template
(siehe [apk-builder/CLAUDE.md](../apk-builder/CLAUDE.md)). Im Browser mit
simulierten Leisten geprüft, noch nicht auf dem Gerät.

**v2.0 (versionCode 13, 2026-11-29) - Wim Hof, Health-OS-Export, Import aus
Ice Breath**: siehe die drei Abschnitte unten. Im Browser-Pane durchgespielt:
alle elf Techniken bis zur Summary, eine Wim-Hof-Session mit frühem Halt in
Runde 1 und vollen Atemzügen in Runde 2/3 (Hold-Chips, Erholungsatem,
Ausatmen-Übergang, Summary mit Abzeichen), Bestenliste/Abzeichen/Kälte-Timer,
Zurück-Geste (Abbrechen-Dialog in der Session, Sicherheitshinweise →
Einstellungen, Kälte-Timer stoppt), Tagesexport, Import mit Duplikat- und
Fehlerfällen. Release-APK in `apk-builder\out\BreatheWell-release-20261129-2158.apk`,
per `aapt2` geprüft (kein INTERNET). **Am Gerät noch nicht getestet.**

## Wim Hof

Eigener Sitzungstyp (Home-Karte ganz oben) mit eigener Engine (`whStart`,
`whTick`, ...), weil der Atem-Halt keine feste Dauer hat und deshalb nicht
in das Phasen-Schema von `TECHNIQUES` passt. Übernommen aus ice-breath v1.8:
einstellbare Atemzüge (10-60), Runden (1-6), Ein-/Ausatem-Tempo,
Erholungsatem-Halt; Pacer-Kreis mit Farbwechsel; früher Halt per Tippen ab
der Hälfte der Atemzüge; Hold-Chips der früheren Runden; Ausatmen-Übergang
zwischen den Runden; Bestenlisten (Ø-Hold pro Session und pro Monat,
längste Session, längster Einzel-Hold, Holds-Chart), eigener Wim-Hof-Streak,
sechs Abzeichen (jetzt auch die gesperrten als Liste), Kälte-Timer mit
Bestzeit, Sicherheitshinweise (vor der ersten Wim-Hof-Session zu bestätigen,
danach unter Wim Hof → Anpassen). Ton und Vibration kommen aus den
allgemeinen Einstellungen. Der Session-Screen behält die kühle
Ice-Breath-Farbwelt.

## Health-OS-Export

"Für Health-OS kopieren" (beide Summaries, Verlauf, Einstellungen) kopiert
immer den ganzen heutigen Tag, passend zum Abschnitt "Atmung:
Breathe-Well-App" im Skill `health-os-debrief` (Arbeitskopie in
`..\health-os-skills\`):

```
ATMUNG 2026-11-29 (So)
07:10 Wim Hof: 3 Runden × 30 Atemzüge, Ø Hold 1:52, längster 2:10 (Holds 1:40, 1:52, 2:04) | 12 min
21:30 4-7-8 Atmung: 4 Runden | 2 min
ATMUNG-JSON-START
{"datum":"2026-11-29","atmung_ok":true,"atmung":"Wim Hof 3 Runden, Ø Hold 1:52; 4-7-8 Atmung 2 min","atmung_min":14,"wimhof_hold_avg_s":112,"wimhof_hold_max_s":130}
ATMUNG-JSON-ENDE
```

`atmung_ok`/`atmung` sind bestehende Felder des Health OS, `atmung_min`
und `wimhof_hold_*_s` neu und optional. Exportfelder nur zusammen mit dem
Skill ändern. Kopiert wird per `execCommand('copy')` (braucht eine echte
Nutzergeste); klappt das nicht, bleibt der Text im Dialog markierbar.

## Import aus Ice Breath

Ice Breath ist ein anderes APK-Paket (`com.daniel.icebreath`) mit eigenem
localStorage. Ice Breath ab v1.9 hat unter Einstellungen "Daten für Breathe
Well kopieren": Text `ICEBREATH-EXPORT` + JSON
(`{app:'icebreath', version:1, settings, sessions, badgesSeen, coldBestMs,
onboardingAccepted}`). Breathe Well → Einstellungen → "Ice-Breath-Daten
übernehmen" fügt ihn ein: Sessions per `id` dedupliziert (Wiederholen ist
gefahrlos), Abzeichen vereinigt, Kälte-Bestzeit als Maximum, gültige
Atem-Einstellungen übernommen, Sicherheitshinweis gilt als bestätigt.

## Adaptive Rundenzahl / Sekunden (Stage 6)

Auf dem Summary-Screen fragt "Wie war die Session?" (zu leicht / passt genau
/ zu schwer) nach jeder abgeschlossenen Session. Was sich dadurch ändert,
hängt von der Technik ab:

- **Reine Verhältnis-Techniken** (`scaleSeconds: true` in `TECHNIQUES`: Box
  Breathing, Verlängertes Ausatmen) - hier steigert/senkt Feedback die
  Tiefe: alle aktiven Phasen gemeinsam um ±1s (geclampt 2-14s pro Phase,
  `settings.techniqueSeconds[id]`). Ausnahme mit `exhaleRatio` (Verlängertes
  Ausatmen, 2): nur der Einatmer ändert sich, der Ausatmer wird daraus
  abgeleitet, damit 1:2 erhalten bleibt (4-8 → 5-10, nicht 5-9). Box bleibt
  dabei immer gleichseitig
  (z.B. 5-5-5-5 statt 4-4-4-4) - die Zahl ist bei diesen Techniken nicht
  vorgeschrieben, nur das Verhältnis zählt (Idee von der App
  [State](https://www.shiftstate.io/), die Übungen über die Zeit vertieft
  statt nur die Wiederholungen zu erhöhen).
- **Alle anderen Techniken** (4-7-8, Coherent, Physiological Sigh,
  Wechselatmung, Bienenatmung, Bellows, Custom) - hier ändert Feedback
  stattdessen `techniqueRounds[id]` (bzw. `customPattern.rounds`) um ±1,
  geclampt an `ROUNDS_META`/`CUSTOM_STEPPER_META.rounds`. Deren Sekunden
  bleiben immer fest, weil sie das eigentliche, forschungsbasierte oder
  namensgebende Protokoll sind (4-7-8 ist per Definition 4-7-8, die
  Physiological-Sigh-Zeiten kommen aus der Stanford-Studie, Coherent
  Breathing ist auf die Resonanzfrequenz kalibriert) - eine willkürliche
  Sekundenänderung würde die Technik entweder falsch benennen oder ihre
  Evidenzbasis verlassen.

Kein eigenes Session-Datenmodell, keine Glättung über mehrere Sessions -
nur ein direkter Nudge fürs nächste Mal, über dieselben Werte, die auch die
Home-Karten-Stepper/der Custom-Editor schon bedienen.

**Stage 2c - Blind Spots** (gebaut, noch nicht geräte-getestet): Sitali
(Kühlatmung) und Löwenatem ergänzt (siehe "Technik-Engine" oben) - zwei
Kategorien geschlossen, die trotz Stage 2/2b noch fehlten (Kühlung,
stimmlicher Spannungslöser).

## Kurse/Programme

Seit v2.12 gebaut (`PROGRAMS`, siehe "Aktueller Stand"). Noch offene Idee:
kurze Ketten aus mehreren Techniken in einer Sitzung, zum Beispiel "5 Minuten
Reset" (Physiological Sigh → Verlängertes Ausatmen) oder "Einschlafroutine"
(Coherent → 4-7-8).

## Bewusst zurückgestellt

Gesprochene Sprachführung (Audio-Cues sind seit Stage 7 drin, echte
Stimmaufnahmen wären ein eigener, viel größerer Schritt), ein Technik-Builder
über die vier Zahlenfelder hinaus.
