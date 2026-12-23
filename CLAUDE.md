# Breathe Well

Offline Android-App mit zwoelf Atemtechniken (Box Breathing, 4-7-8, Coherent,
Physiological Sigh, Verlaengertes Ausatmen, Wechselatmung, Bienenatmung,
Bellows, Sitali, Loewenatem, Eigenes Muster, Mein Resonanz-Tempo) plus Wim Hof als eigener
Sitzungstyp (seit v2.0, aus ice-breath uebernommen), Vibration, Ton,
taeglicher Erinnerung, adaptiver Rundenzahl und Text-Export fuer den
Health-OS-Chat, reine Web-App in einer Datei, die per
[apk-builder](../apk-builder) zur APK wird. Details zu Technik-Engine,
Datenmodell und Streak-Logik stehen in [README.md](README.md) - dort
nachlesen statt hier duplizieren.

## Build & Test

Kein Bundler, kein Build-Step für die Web-App selbst. Testserver
`breathe-well` aus der Workspace-`.claude/launch.json` (Port 8270), dann
`http://localhost:8270/web/` - unter `file://` speichert localStorage
nicht zuverlässig. Dort primär zu testen (Technik wechseln, Session-Ablauf pro Technik, Custom-Editor,
Settings, Verlauf, Persistenz nach Reload). `?fast=1` an die URL anhängen,
um alle Zeit-Konstanten durch 10 zu teilen und schnell durchzuklicken.

APK bauen - **nicht** direkt `apk-builder\new-app.ps1`/`build-apk.ps1`
aufrufen, sondern immer über den eigenen Wrapper, der Portrait-Lock,
Keep-Screen-On, den Predictive-Back-Handler und die Erinnerungs-Brücke
nachpatcht (`apps\BreatheWell` wird bei jedem `-Force`-Lauf komplett neu
generiert). Seit 2026-09-24 kann apk-builder die ersten drei auch selbst
(`-Portrait -KeepScreenOn`, Back-Callback im Template); der Wrapper bleibt
trotzdem nötig, wegen der Erinnerungs-Brücke:

```powershell
cd "D:\claude code projects\breathe-well"
.\build.ps1                              # Debug-APK
.\build.ps1 -Release                     # signierte Release-APK
.\build.ps1 -Release -Install            # + adb install auf verbundenes Gerät
.\build.ps1 -VersionName "1.1" -VersionCode 2 -Release   # bei jedem Release hochzählen
```

Was sich nur auf dem echten Gerät (Pixel 11 Pro) verifizieren lässt, nicht
im Desktop-Browser: ob der Bildschirm während einer echten Session wach
bleibt, WebView-Force-Dark-Verhalten, Portrait-Lock, Zurück-Taste/-Wischgeste
während einer aktiven Session (muss den Abbrechen-Dialog öffnen statt die
App zu schließen), sowie die tägliche Erinnerung (Berechtigungsdialog beim
ersten Anschalten, Benachrichtigung erscheint zur eingestellten Zeit auch
bei geschlossener App, übersteht einen Geräte-Neustart).

### Gerätetest am Pixel (seit 2026-12-23)

Immer mit `..\apk-builder\tools\pixel.mjs`, keine eigenen adb- oder uiautomator-Skripte.

1. Logik am PC prüfen (Selbsttest, Browser).
2. Testversion bauen (`.\build.ps1` ohne `-Release`) und aus `..\apk-builder` testen:
   `node tools\pixel.mjs test out\BreatheWell-debug-<Stempel>.apk ..\breathe-well\tools\geraetetest.mjs --shots <Ordner>`.
   Nur prüfen, was der PC nicht kann. Sie liegt mit eigenen, leeren Daten neben der echten App und wird danach gelöscht.
3. Echte App: `node tools\pixel.mjs update <release.apk>` (Update, Start, Absturz-Log).

Auch Kurz- und Nachtests laufen so: neue Prüfpunkte als Schritte in `geraetetest.mjs`, nicht als einzelne
adb-Taps mit Screenshots. In der echten App nur prüfen, was deren Daten oder Signatur braucht. Wer einen
Test beauftragt (Koordinator), schreibt das in den Auftrag.

Fehlt `tools/geraetetest.mjs`, beim ersten Gerätetest anlegen (Muster: `..\zirkus\tools\geraetetest.mjs`)
und vorher mit `pixel.mjs pc` ohne Handy proben. Vor jedem Lauf Daniel fragen, App und Umfang nennen;
ein Ja gilt für genau diesen Lauf. Cloud-Sitzungen erreichen das Handy nicht: Ablauf schreiben, Lauf offen melden.
HealthLog-Übergabe, Sicherung und Datenumzug nur an der Release-App prüfen. Details: `..\apk-builder\CLAUDE.md`.

## Konventionen

- Alles in `web/index.html` (HTML+CSS+JS inline), kein Framework, keine
  externen Abhängigkeiten - muss offline funktionieren.
- `icon.xml` liegt bewusst **neben** `web/`, nicht darin.
- localStorage-Keys sind versioniert und namespaced (`breathewell.settings.v1`,
  `breathewell.sessions.v1`, ...) - bei einer Schemaänderung neue
  Versionsnummer statt stillschweigender Migration.
- Nur `finishSession()` schreibt einen Session-Record - `cancelSession()`
  nie. Die Streak-Logik baut genau darauf auf (siehe README).
- Neue Atemtechnik hinzufügen: ein Eintrag in `TECHNIQUES` (Sekunden je
  Phase), die Default-Rundenzahl in `settings.techniqueRounds`, die Grenzen in
  `ROUNDS_META`, Nase/Mund in `BREATH_METHOD` plus die zugehörige
  Home-Karte/Strings im Markup - die Session-Engine selbst braucht keine
  technik-spezifische Verzweigung.
- Wim Hof ist bewusst KEIN Eintrag in `TECHNIQUES`: offener Atem-Halt bis
  zum Antippen passt nicht ins feste Phasen-Schema. Eigene Engine
  (`whStart`/`whTick`/`whFinish`), eigene Keys `breathewell.wimhof.*.v1`
  mit demselben Record-Format wie ice-breath (Import ohne Umrechnung). Auch
  hier schreibt nur `whFinish()` einen Record. Im versteckten Browser-Pane
  laeuft `requestAnimationFrame` stark gedrosselt - Tests dort per
  setInterval-Treiber, der auf Phasenwechsel reagiert, nicht per fester
  Wartezeit.
- Exportfelder (ATMUNG-Text, siehe README "Health-OS-Export") nur zusammen
  mit dem Skill `health-os-debrief` aendern (Arbeitskopie in
  `..\health-os-skills\`).
- Harter Anspruch: kein Netzwerkzugriff, keine Gerätedaten außer dem, was
  die App selbst braucht. `new-app.ps1` wird ohne `-Online` aufgerufen.
- Audio nur als zur Laufzeit synthetisierte Töne (Web Audio API, seit
  Stage 7), keine Audiodateien; `audioInit()` muss aus einer echten
  Nutzergeste laufen ("Starten"). Gesprochene Sprachführung ist bewusst
  zurückgestellt (siehe README). Kein WebGL für den Pacer (siehe
  [hopper](../hopper): auf echtem Gerät stark geruckelt trotz sauberem
  Desktop-Test).
- Die Erinnerungs-Java-Klassen liegen als echte Quelldateien unter
  `android-src/*.java` (nicht als PowerShell-String-Patch) und werden von
  `build.ps1` unverändert ins generierte Projekt kopiert - bei Änderungen
  dort direkt editieren, nicht in `build.ps1`.

## Aktueller Stand

Siehe "Aktueller Stand" in [README.md](README.md).


v2.0 (code 13, 2026-11-29): Wim Hof aus ice-breath eingebaut, Health-OS-
Export (ATMUNG-Text), Import der Ice-Breath-Daten. Im Browser-Pane alle
Techniken und Wim Hof durchgespielt, Konsole ohne JS-Fehler. Release-APK in
`apk-builder\out\BreatheWell-release-20261129-2158.apk`. **Am Geraet noch
nicht getestet**; dort zu pruefen: Wim-Hof-Ablauf und Tippen, Kopieren in die
Zwischenablage, Einfuegen beim Import (lange druecken), Zurueck-Geste in der
Wim-Hof-Session. Ice Breath erst nach diesem Geraetetest stilllegen.

v1.11 (code 12, 2026-11-10), Ergebnis der Code-Durchsicht: AudioContext wird beim Zurueckkehren geweckt; `applyReminderSchedule()` laeuft bei jedem App-Start (Android verwirft Alarme beim App-Update). Release-APK liegt in `apk-builder\out`. Neu gebaut mit dem
apk-builder-Template vom selben Tag (Renderer-Absturz beendet die App nicht mehr).
Am Geraet noch nicht getestet.

Health-OS-Tagesbericht (2026-12-02): `android-src/HealthOsBridge.java` (Kopie aus
`../health-logger`, dort das Original) liefert den heutigen Export beim
Speichern still an HealthLog (`healthOsToday()` am Ende der Web-App). Format
des Exports nicht aendern, ohne den Debrief-Skill mitzuziehen. Am Geraet
ungetestet.

v2.2 (code 15, 2026-12-03): Neu gebaut mit dem apk-builder-Template vom 2026-12-03: gemeinsame Sicherung über HealthLog (ab HealthLog 1.5). Die App schickt einmal am Tag beim Öffnen still ihren Datenstand an HealthLog und kann von dort wiederhergestellt werden (`AppBackup.java`). Am App-Code nichts geändert.

v2.3 (code 16, 2026-12-04): **Resonanz** (Roadmap-Punkt 2). Kamera-Puls (Verfahren aus `../koerper-labor`: `analyzePPG`, `rsaSwing`; neu `coherence`, `pulseStats`, `resonanceBest`) plus
- Resonanz-Finder (`startFinder`, Screen `res-intro`): 5 Stufen 6,5→4,5/min je `RES_STAGE_SEC` (120 s, im Browser `?resSec=36`), Auswertung ab `RES_SKIP` nach dem Tempowechsel, Wahl 60 % Schwankung + 40 % Kohärenz, nur Stufen mit Signal ≥ 60 %. Ergebnis in `settings.resonance`, Record `techniqueId: 'resonanceFinder'` mit `finder`.
- Technik „Mein Resonanz-Tempo“ (`TECHNIQUES.resonance`, Sekunden aus `resonanceSeconds(rate)`, 40:60; Runden = Atemzüge) mit optionalem Puls-Biofeedback (Live-Kurve über den Einatem-Phasen, `record.pulse`).
- Engine: `startSession(tech, {pulse, stages})`, Stufenwechsel in `advancePhase`, `session.marks` = Zeitfenster je Stufe (performance.now-Sekunden, Kamera-Zeit ebenso).
- Export: Zeilen für Finder und Puls, JSON `resonanz_bpm`, `atem_kohaerenz` (Debrief-Skill angepasst).
- Wrapper: CAMERA-Berechtigung + `CamChromeClient` (Patch 8). Damit ist der Anspruch „keine Gerätedaten“ bewusst um die Kamera erweitert (nur lokal, nur Helligkeitswerte, kein Bild wird gespeichert).
Test: `bwResTests()` (9/9) mit synthetischem Kamera-Signal; Finder und Puls-Session im Browser mit `window.BW_FAKE_CAM = true` durchgespielt. Gefundener Fehler, auch in koerper-labor: `rsaSwing` verwarf knappe Fenster bei krummer Atemperiode (Prüfung auf ganze Atemzüge korrigiert). **Am Gerät offen:** Kamera/Blitz in Breathe Well, Wärme bei 11 min Blitz, Signal bei echtem Finger, ob das Ergebnis über Tage stabil ist.

Gerätetest 2.3 (Pixel, 2026-12-04): Finder läuft komplett durch, Kamera-Erlaubnis und Blitz gehen, Signal in allen Stufen grün. Erstes Ergebnis lag am Rand der Skala (4,5/min) – Erweiterung nach unten / Reihenfolge-Effekt prüfen.

v2.4 (code 17, 2026-12-04): Nachmessung bei Randtreffer (`RES_FOLLOW` low 3,5→5 / high 7,5→6, umgekehrte Richtung gegen den Reihenfolge-Effekt; `openFinderIntro(edge)`, `settings.resonance.edge`, Knopf in der Finder-Auswertung und im Intro). Nach einer Nachmessung keine weitere. Ergebnisse aus 2.3 bekommen `edge` beim Laden abgeleitet. Selbsttest 11/11, Nachmessung im Browser mit Attrappe durchgespielt; am Gerät offen.

v2.5 (code 18, 2026-12-06): **Tempo folgt dem Herzen** (Schalter `toggle-res-heart`, `settings.resonanceHeart`, schaltet Puls mit ein). Nach jedem Atemzug misst `heartFollow` per Lock-in auf der Atemfrequenz, wie weit der Puls dem Takt nachläuft (`heartLag`, Takt-Volumen aus `breathVol` über `breathLog` mit `dur`, Finger-Laufzeit `HG_PTT` 0,25 s), und `adaptStep` rückt das Tempo nach (hinkt → langsamer, eilt voraus → schneller; Totzone 0,35 s, Schritt ≤ 0,25/min, 3,5–7,5). Grundlage: bei der Resonanzfrequenz schwingen Puls und Atem in Phase (Lehrer & Vaschillo). Messfenster nur seit dem letzten Tempowechsel (≥ 40 s), Start nach 45 s. Record `heart: {start, end, settled, n, log}`; Zusammenfassung mit Knopf „…/min als mein Resonanz-Tempo“ (`settings.resonance.by = 'herz'`). Export unverändert (nur `rate` = Endtempo). Attrappe `fakeCam` folgt jetzt dem Takt-Volumen und hinkt bei schnellem Tempo nach (Resonanz 5,5). Selbsttest `bwResTests()` 16/16; im Browser mit Attrappe: 25 Atemzüge, Tempo 6 → 5,7 mit Hinweisen „Puls hinkt nach“. **Am Gerät offen:** ob das echte Fingersignal stabil genug für die Phase ist, wie schnell es sich einpendelt, ob die Richtung beim echten Herzen stimmt.

v2.6 (code 19, 2026-12-06): **BOLT-Test** (Home-Karte nach Resonanz, Screen `bolt`): 1 min ruhig atmen (`BOLT_CALM`, überspringbar) → normal ausatmen, Nase zu, Start → Stopp beim ersten Atemdrang. Daten `breathewell.bolt.v1` = `[{at, s}]` (unter 3 s verworfen, „Verwerfen“ nimmt die letzte zurück). `boltDaily` (Tageswert = erste Messung), `boltBand` (Richtwerte McKeown, ausdrücklich grob), `boltTrend` (7 gegen 7 Tage), `boltChart` (30 Tage). Export: Zeile „BOLT-Test“ und JSON `bolt_s`; ein Tag nur mit BOLT liefert ATMUNG ohne `atmung_ok`/`atmung`/`atmung_min` (Debrief-Skill angepasst, `..\health-os-skills\health-os-debrief.skill` neu gepackt – Daniel muss ihn hochladen). Selbsttest 20/20, Ablauf und Verlauf im Browser angesehen; am Gerät offen.

v2.7 (code 20, 2026-12-06): **Abend-Studie mit HealthLog** (ab HealthLog 2.2). HealthLog legt die laufende Studie in den Verlauf (`study` am Veröffentlichungstag); `studyRefresh` liest sie über `HealthOS.history()` beim Start und bei Rückkehr in die App, `studyFromHistory` (nur `auto: 'bw_res_abend'`) ergibt Tag und Ja/Nein, `studyBanner` zeigt es oben auf der Startseite. Abgehakt wird in HealthLog aus dem ATMUNG-Export (Resonanz/Coherent ab 17 Uhr, ≥ 5 min; `studyEveningDone` spiegelt die Regel nur für die Anzeige). Export unverändert. Selbsttest 22/22, Banner im Browser mit nachgebautem `window.HealthOS`; am Gerät offen.

v2.8 (code 21, 2026-12-06): **Atem-Sensor** (Einstellung „Atem-Sensor“, `settings.breathSensor`). Handy liegt im Liegen auf dem Bauch; `motionStart` sammelt `devicemotion` (accelerationIncludingGravity, ≤ 25 Hz, keine Berechtigung), `breathFit` filtert (Hochpass 20 s, Tiefpass 0,7 s), nimmt die Hauptrichtung (PCA) und korreliert sie mit `breathVol` des Takts bei Verzögerung −1…3 s; dazu das geatmete Tempo (DFT 2–20/min). Live-Zeile `#motion-info` ab 20 s, Ergebnis `record.atem` {takt, lag, rate, soll, sicher, n} aus 30-s-Fenstern (Median), Karte in der Zusammenfassung, Export ", Atem-Sensor: Takt X %, geatmet Y/min" plus JSON `atem_takt` (Debrief-Skill ergänzt). Nicht bei Puls mitmessen, Finder, Wim Hof und Zyklen unter 4 s (Bellows). Browser-Attrappe `window.BW_FAKE_MOTION = true | 'off'`. Schwellen (MOT_MIN_AMP 0,015, MOT_MAX_AMP 2,5 m/s²) nur geschätzt; Gerätetest offen. Selbsttest 27/27.

v2.9 (code 22, 2026-12-07): **Design-Pilot** (Vorlage fuer ein gemeinsames Design aller Apps). CSS-Block „Design 2026“ am Ende von <style>: neue Tokens (Nacht/Petrol dunkel, Papierweiss hell, `--on-accent`, `--shadow`, `--glow`, `--r-lg`), Karten ohne Rahmen mit weichem Schatten, Pillen-Knoepfe, Session mit Verlaeufen und Lichthof um den Kreis (ein = Petrol, aus = Blau). Startseite: Datum, Heute-Karte `renderHero` (Serie, Minuten heute, letzter BOLT, Schnellstart der zuletzt geuebten Technik, sonst Resonanz; klickt den Start-Knopf der Karte), Uebungskarten zugeklappt (Klick auf die Karte, Akkordeon), untere Leiste sticky. Alte CSS-Regeln bleiben als Basis. Selbsttest 28/28; Browser hell/dunkel/Session geprueft.

v2.10 (code 23, 2026-12-11): **Apnoe-Training** (Home-Karte nach BOLT, Screen `apn`). Sicherheitshinweis beim ersten Öffnen (`apn.ok`), Bestwert-Messung (2 min ruhig atmen, dann Halt mit Stoppuhr, unter 20 s verworfen; `apnBest` = Maximum der letzten 30 Tage), CO₂-Tabelle (Halt 50 % des Bestwerts, Pausen 2:00 → 0:15) und O₂-Tabelle (Pause 2:00, Halt 40 → 80 %), je 8 Runden (`apnTable`). Ton und Vibration bei Phasenwechsel und den letzten 3 s, „Muss atmen“ = Runde nicht gehalten, „Beenden“ speichert die gelaufenen Runden. Daten `breathewell.apnea.v1` = {max:[{at,s}], runs:[{at,end,kind,tab,rounds}], ok}. Export: Zeilen „Apnoe-Bestwert“ und „Apnoe CO₂-Tabelle: x/8 Runden gehalten“, zählt in `atmung`/`atmung_min`, JSON `apnoe_max_s` (Debrief-Skill kennt das Feld noch nicht, schadet nicht). Selbsttest 32/32; Ablauf im Browser mit `?fast=1` durchgespielt; am Gerät offen.

v2.11 (code 24, 2026-12-13): **Studienlage und Fixes** (Details in README "Aktueller Stand"). Beruhigende Techniken standardmaessig ~5 min (alte Voreinstellungen einmalig angehoben, `settings.rounds511`; Stepper-Schritt `ROUNDS_META[id].step`), Pause-Knopf plus Auto-Pause beim Verlassen und im Abbrechen-Dialog (`record.pausedMs`, Dauer immer ueber `sessionDurMs()`), Serie und Tagesminuten zaehlen Apnoe mit, Sicherheitshinweise (allgemein, Bellows, Wim Hof, Apnoe nach Wim Hof), Texte ohne unbelegte Versprechen (Sitali nicht mehr „Kuehlatmung“). Export-Format unveraendert. Selbsttest 37/37; am Geraet offen.

v2.12 (code 25, 2026-12-13): **Ruhemodus, Programme, Check-in, Kohaerenz-Trend** (Details README). Ruhemodus = schwarzer Schleier, Bildschirm bleibt an (gesperrt pausiert die Session bewusst weiter), Sekunden-Ticks optional. Programme ohne eigenes Datenmodell (`settings.program`, Fortschritt aus dem Verlauf). Check-in `record.checkin`, Export nur Textzeile. Selbsttest 42/42; am Geraet offen.

v2.13 (code 26, 2026-12-15): Fixes aus dem Geraetetest 2.12: Wim-Hof-Pause (Knopf, Verlassen, Abbrechen-Dialog; nicht im Halt), BOLT-Hinweis "fuer heute zaehlt die erste Messung" plus spaetere Werte auf der Startkarte, Streifen unter der Statusleiste. Selbsttest 43/43; am Geraet offen.

v2.14 (code 27, 2026-12-15): Startseite (Heute-Karte, BOLT-Karte) zeigt die letzte BOLT-Messung (`boltLast`) und alle des Tages; Tageswert fuer Trend/Export bleibt die erste. Geraetetest 2.13: Wim-Hof-Pause und Statusleiste ok.

v2.15 (code 28, 2026-12-15): Puls vor und nach der Uebung statt Morgen-Check (Daniels Entscheidung, Morgen-Puls/HRV macht das Koerper-Labor). `settings.pulseCheck`, Stage `pulsecheck`, `record.puls = {pre, post}`, Export nur Textzeile. Selbsttest 44/44; am Geraet offen.

v2.16 (code 29, 2026-12-16): Pulsmessung: Pause/Abbrechen-Dialog stoppt die Vorher-Messung (Weiter misst neu), 30 s zaehlen erst ab erkanntem Puls (`PC_WAIT` 45 s). Geraetetest 2.15 mit Finger ok (69 → 69).

v2.17 (code 30, 2026-12-22): Code-Durchsicht, Details README. Session-Uhr `sessS()` (ohne Pausen) statt `nowS()` fuer Takt, Puls und Atem-Sensor; Pause schaltet die Kamera aus; Finder nach App-Wechsel fortsetzbar; Apnoe mit Ton und Stillstand im Hintergrund; Zurueck schliesst zuerst Dialoge; `loop()` laeuft nur in Sessions (`startLoop` aus `showScreen`). Selbsttest 46/46; am Geraet offen.
