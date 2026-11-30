# Roboter-Brücke und Prognose

Das Partnerprojekt `rdf_thalamus_sml` simuliert einen Roboter-Arm mit Kamera in MuJoCo. Seine Fovea-Bilder
(16×16, Blick auf die Szene) sind als NetResearch-Aufgaben eingehängt; gespeicherte Netze steuern über einen
Policy-Server (`scripts/policy_server.py`) den Blick live im Simulator.

## Was gelöst ist

- **Blick zentrieren** (`robot_gaze`): 0,93–1,00.
- **Ziel per Kommando suchen** (`robot_findc`, Farbe als Vektor oder als Bild des Objekts): bis 0,77; verallgemeinert
  auf nie gesehene Farbtöne.
- **Form-Suche** unter drei gleichfarbigen Körpern: in einem Blick erst mit doppelter Fovea-Auflösung und
  Populations-Code 0,76–0,81; **Anschauen und vergleichen** (Kandidaten nacheinander) 82–93 %.
- **Blick-Regelkreis über mehrere Schritte** und mehrere Ziele nacheinander, mit Gedächtnis für die Vorlagen
  (siehe [Gedächtnis](Gedaechtnis)).
- **Live in MuJoCo:** Der Prüfstand auf gespeicherten Bildern ordnet die Netze live richtig (Spearman 0,95–0,97). Ein
  Arm im Bild stört um 23–30 %, und zwar durch **Ablenkung**, nicht durch Verdecken.

## Was offen ist

- **Hand zum Würfel** (`robot_reach`): mit mehr Bildern und Hilfsaufgabe bis 0,64; begrenzt durch das Lesen des
  Würfels, nicht durch das Verrechnen.
- Eine falsche Wahl im ersten Schritt korrigiert die Schleife nicht.

## Prognose: welche kleine Aufgabe sagt welche Roboter-Aufgabe vorher?

| kleine Aufgabe | Roboter-Aufgabe | Rangkorrelation | Befund |
|---|---|---|---|
| `match_shift` | `robot_lookmem` | +0,86 (10 Netze) | gleicher Engpass (Vergleichen); auch das Heilmittel (Vorstufe) überträgt sich |
| `push_easy` | `robot_findc` | +0,76 (17 Netze) | gilt für cnn und Gitter; vit ist die Ausnahme |
| `servo` | `robot_gaze` | +0,43 | Sieb in einer Richtung: wer `servo` nicht löst, löst `robot_gaze` nicht |
| Gedächtnis-Batterie | `robot_lookmem` | keine | prüft Wiedergeben, die Roboter-Aufgabe braucht Vergleichen |

Blinde Prognose für drei neue Netze vor den Roboter-Läufen: **8 von 9 getroffen**. Lehren: Eine kleine Aufgabe sagt nur
vorher, wenn sie **denselben Engpass** hat; das Trainingsprotokoll (Länge, Vorstufe) entscheidet mit. Im
Blick-Regelkreis sagt „ein Schritt verkleinert den Abstand“ das Ergebnis nach 3 Schritten besser vorher als die
exakte Einzelschritt-Wertung, und gespeicherte Bilder sagen das Live-Ergebnis bis auf 0,02 voraus.

Details: [`STAND.md`](https://github.com/schmiereck/net_research/blob/main/STAND.md) Abschnitt 5 und „Prognose“.
