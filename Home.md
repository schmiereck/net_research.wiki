# NetResearch – Wiki

NetResearch vergleicht Architekturen neuronaler Netze unter **einheitlichem Input und Output** (Bild 3×16×16 rein,
64 Ausgaben raus, etwa 100k Parameter je Netz) und sucht Wege, wie ein trainiertes Netz **schnell Neues lernt,
ohne Altes zu vergessen und möglichst ohne Backprop**. Fernziel ist die Steuerung eines Roboter-Arms (Partnerprojekt
`rdf_thalamus_sml`, MuJoCo).

Übergeordnetes Ziel (seit 2026-11-12): eine **Benchmark-Pipeline, die früh sagt, ob sich eine Architektur lohnt**.
Kleine, billige Aufgaben sollen vorhersagen, wie ein Netz auf den teuren Roboter-Aufgaben abschneidet.

## Forschungsrichtungen

| Seite | Frage | Stand in einem Satz |
|---|---|---|
| [Plattform und Methodik](Plattform-und-Methodik) | Wie werden Netze fair verglichen? | Eine Schnittstelle für alle Aufgaben, Aufgaben als gestufte Leiter, jede Studie mit Vorhersage vor dem Lauf |
| [Architekturen](Architekturen) | Welche Bauart lernt am besten? | Das Gitter mit geteilten Modulen (`layer_s`) ist insgesamt vorn; der Vorteil kommt aus der Modulbreite |
| [Gedächtnis](Gedaechtnis) | Welche Netze behalten und vergleichen? | Notizblock mit Inhaltsadressierung löst die Gedächtnis-Batterie; Vergleichen wandernder Muster braucht eine Vorstufe |
| [Schnelles Nachlernen](Schnelles-Nachlernen) | Neues lernen, ohne Altes zu vergessen (Phasen A–C) | Bibliothek schneller Gewichte mit Auswahl per Fehlervergleich fast auf Orakel-Niveau; Lernen ohne Backprop nur am Kopf |
| [Roboter-Brücke und Prognose](Roboter-Bruecke) | Was sagen kleine Aufgaben über den Roboter? | Blick- und Suchaufgaben auf Fovea-Bildern gelöst, live in MuJoCo geprüft; einzelne Paare sagen gut vorher |
| [Gelernter Teacher](Gelernter-Teacher) | Kann eine gelernte Regel Backprop ersetzen? (Phase D) | Eine per ES gefundene lokale Regel lernt eine Innen-Aufgabe schneller als Backprop, überträgt sich aber nur begrenzt |
| [Wach- und Schlafphase](Wach-und-Schlaf) | Lernen aus Träumen im Latent-Space (Phase F) | Träume tragen eine Blick-Kalibrierung in eine nie gesehene Hälfte des Blickfelds: 0,96 statt 0,60, live 0,93 |
| [Capture-Go](Capture-Go) | Handlungen im Traum bewerten | Weltmodell im Latent trägt das Brett 4 Runden; Bewertung aus Ergebnissen trägt bis zur Grenze der Ziele, Taktik-Modelle sind der Engpass |
| [Arm: Planen im Latent](Arm-Planen) | Weltmodell und Bewertung im Latent für „Hand zum Würfel“ | Vorausschau im Latent erreicht den Würfel live in MuJoCo zu 97,5 %; auf einer nie geübten Seite 0,98 (eingeübtes Netz 0,27), wenn Bewegung und Erfolg dort erlebt wurden |
| [Kopplung mit ProveNet](ProveNet-Kopplung) | Bewiesene Programme als eingefrorene Module am diskreten Port | Ein 544-Byte-Programm, aus unserer eigenen Erfahrung synthetisiert, steuert den Arm live auch auf der nie geübten Seite (0,96); ein bewiesenes Taktik-Orakel ersetzt in der Capture-Go-Vorausschau die Regeln; schreibt unser Netz den Brett-Code selbst, spielt sie exakt wie auf dem wahren Brett; am Arm steuert auf einem frei gelernten 8-Bit-Code ein bewiesener Baum von 49 Byte die Hand zu 0,97 / 0,98 |

## Quellen im Repository

- [`STAND.md`](https://github.com/schmiereck/net_research/blob/main/STAND.md): Kurzfassung des Forschungsstands
- [`LOGBUCH.md`](https://github.com/schmiereck/net_research/blob/main/LOGBUCH.md): jede Studie mit Frage, Vorhersage, Ergebnis und Schluss, chronologisch
- [`AGENDA.md`](https://github.com/schmiereck/net_research/blob/main/AGENDA.md): alle Themen mit Status
- [`PLAN_TRAINER.md`](https://github.com/schmiereck/net_research/blob/main/PLAN_TRAINER.md): Plan und Messungen der Phasen A–F
- [`PHASE_D.md`](https://github.com/schmiereck/net_research/blob/main/PHASE_D.md): gelernter Teacher im Detail
