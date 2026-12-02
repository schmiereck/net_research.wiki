# Kopplung mit ProveNet: bewiesene Programme am diskreten Port

ProveNet ist ein Partnerprojekt. Es synthetisiert kleine Programme und beweist ihre Eigenschaften formal über alle
Eingaben (CEGIS, SAT). Die Kopplung setzt solche Programme als eingefrorene Module an einen diskreten Port
(`uint16`) unseres Systems: Unsere Wahrnehmung liefert den Code, das bewiesene Programm rechnet darauf.

- **Getrennte Codebasen:** Ausgetauscht werden nur CSV-Dateien. Wir führen ihren Code nicht aus, ProveNet führt
  unseren nicht aus.
- **v0 legt die Codes von Hand fest:** die Hand-Zelle beim Arm, das Bitbrett bei Capture-Go.
- **Ziel ist ein gemeinsamer Code-Bus:** Unser Netz lernt, die Codes zu schreiben, die ein Programm braucht (K1,
  für Capture-Go erreicht), und am Ende finden beide Seiten die Codes gemeinsam (K2, am Arm erreicht).

Austauschformat: `results/provenet/SPEC.md`. Ablauf und Stufen: PLAN_TRAINER.md, Abschnitt 10.

| Versuch | Frage | Ergebnis |
|---|---|---|
| K-A v0 | Programm Code → Schritt, aus Expertenaktionen nur der geübten Seite | live 0,91 / 0,65 (geübt / nie geübt), mit von uns gelesener Hand-Zelle 0,90 / 0,59 |
| K-A v1 | dasselbe, aus unserer eigenen Erfahrung (R6-Tage), ohne Experte | live 0,97 / 0,96, mit gelesener Zelle 0,98 / 0,91; schon Tag 1 allein 0,94 / 0,91 |
| K-B v0 | Taktik-Orakel (legal, Fang, fangende Antworten) in der Capture-Go-Vorausschau | auf dem wahren Brett 0,88 (Regeln 0,89); auf dem aus dem Latent gelesenen Brett 0,77; Kernel bit-genau auf allen 4688 abgefragten Brettern |
| K-B v1 | Leser meldet unsichere Punkte, nur sichere Züge | abgelehnte Züge fallen auf ein Zehntel, der Ertrag steigt kaum: Engpass ist jetzt die Bewertung auf dem falsch gelesenen Brett |
| K-B v2 | Taktik pessimistisch über die unsicheren Punkte (jede Belegung) | schadet stark (Zufallsgegner 0,35 statt 0,79): die Hälfte der Züge gilt als Verlust; Unsicherheit braucht Wahrscheinlichkeiten |
| K-B v3 | Belegungen nach den Wahrscheinlichkeiten des Lesers gewichtet | Absturz von v2 weg, aber kaum Gewinn über v1 (0,80 gegen 0,79): der Leser irrt mit Zuversicht; Engpass ist die Wahrnehmung |
| K-B v4 | Leser lernt auf Stellungen gegen den Tiefe-1-Gegner nach | Brett-Lesung dort 0,93 statt 0,81; Orakel-Spieler gegen Tiefe-1 +0,03 bis +0,10, Lücke zum wahren Brett 0,07–0,11 |
| **K1** | unser Netz schreibt den Brett-Code selbst (Kopie mit Schreib-Kopf, Ende zu Ende) | jedes Brett richtig (1,000); die Vorausschau mit dem Orakel spielt exakt wie auf dem wahren Brett (0,88 / −0,36) |
| K1 am Arm | besser trainierter Schreiber für die Hand-Zelle | exakte Zelle 0,73 statt 0,66, live aber nicht besser (nie geübt 0,89 gegen 0,91; wahre Zellen 0,96): die Zelle steht nicht eindeutig im Bild |
| K-A v2 | Tabelle auf den Zellen synthetisiert, die unsere Netze schreiben | live weiter 0,98–0,99 / 0,91 (wahre Zellen 0,96): die Lücke liegt im groben Code selbst |
| K-A v3 | Code mit Zeitkontext (vorige geschriebene Zelle) | live 0,98 / 0,90: hilft nicht; alle Wege über den festen Zellcode landen bei 0,89–0,91 |
| K2.0 | freier 8- bzw. 16-Bit-Code, von unserem Netz auf den Planer D gelernt | trägt D zu 0,885 / 0,898 (145 / 1917 Codes) |
| **K2.1** | bewiesene Bit-Entscheidungsbäume (49–97 B) auf dem freien Code | live 0,97–0,98 / 0,96–0,98, Abstand 0,6 cm: besser als jeder feste Zellcode, selbst mit wahren Zellen |

## K-A: Arm, Hand zum Würfel

Der Code besteht aus der Zelle der Hand und der Zelle des Würfels in der 16×16-Fovea (Blick auf dem Würfel), dazu
ein Sondercode für „Hand außer Sicht“. Das Programm wählt einen von 9 Schritten wie in [Arm-Planen](Arm-Planen).
Es ist jedes Mal ein 12-Bit-Programm von 544 Byte, dessen Eigenschaften über alle 65 536 Codes bewiesen sind.

Wir messen live in MuJoCo, je 100 Szenen pro Startseite, immer dieselben Szenen:
- **`table`:** Das Programm bekommt die wahren Zellen aus dem Simulator.
- **`tablenet`:** Die Hand-Zelle liest unser eingefrorenes Netz aus dem Kamerabild.

| Programm | gelernt aus | `table` | `tablenet` |
|---|---|---|---|
| v0 | Expertenaktionen, nur geübte Seite | 0,91 / 0,65 | 0,90 / 0,59 |
| v1a | eigene Erfahrung, Tag 1 von R6 (links 0,16 Erfolg) | 0,94 / 0,91 | 0,89 / 0,89 |
| v1b | eigene Erfahrung, Tage 1–4 von R6 | 0,97 / 0,96 | 0,98 / 0,91 |
| zum Vergleich | waches Netz einseitig 0,98 / 0,27–0,32; D nach R6 0,99 / 0,99; Experte 0,99 / 1,00 | | |

- **Die Wahrnehmung kostet wenig:** Mit gelesener Zelle verliert das Programm höchstens 0,06, obwohl unser Netz
  die Hand nur zu 0,79–0,81 auf eine Zelle genau liest.
- **Eigene Erfahrung ist besser als der Experte.** Bei v1 sieht ProveNet nur, was unser System selbst erlebt hat:
  Zelle vorher und nachher, eigene Aktion (auch die zufälligen) und das Erfolgsbit. Daraus baut es ein
  Übergangsmodell und optimiert darin das Programm auf Erfolg. Auf der nie geübten Seite liegt es damit 0,26–0,32
  über v0. v0 hatte die linke Seite nie gesehen und hielt dort zu früh an.
- **Unser Planer bleibt knapp vorn.** D nach vier Nächten erreicht 0,99 / 0,99, das Programm aus denselben Daten
  0,97 / 0,96.
- **K1 am Arm:** Länger und mit eigener Erfahrung trainierte Schreiber treffen die Hand-Zelle öfter exakt (0,73 statt
  0,66). Live mit v1b ändert sich aber nichts: 0,96–0,98 / 0,89 gegen 0,98 / 0,91 mit dem alten Encoder.
  - Anders als das Brett steht die Zelle nicht eindeutig im Bild. Liegt die Hand nahe einer Zellgrenze, ist die Seite
    nicht zu erkennen (Vermutung).
  - Folgerung: Das Programm sollte auf den Codes synthetisiert werden, die unser Netz tatsächlich schreibt.
    Das ist der Übergang zu K2.
- **K-A v2:** ProveNet synthetisiert die Tabelle auf genau den Zellen, die unsere Netze schreiben.
  - Live bleibt die nie geübte Seite trotzdem bei 0,91, mit wahren Zellen 0,96.
  - Mit vier Tabellen und drei Schreibern landet es immer bei 0,89–0,91. Eine Funktion Code → Schritt kann nicht
    unterscheiden, was der Code nicht unterscheidet.
  - Abhilfe wäre ein Code mit Zeitkontext (vorige Zelle, letzter Schritt) oder ein gemeinsam gefundener Code (K2).
  - Unser Planer im Latent erreicht 0,99 / 0,99.
- **K-A v3:** Die freien 8 Bit der konstanten Würfel-Zelle tragen die vorige geschriebene Hand-Zelle. Live kommt
  0,98 / 0,90 heraus, also keine Hilfe: Die vorige Zelle ist so grob und so unsicher wie die aktuelle.
  - Alle billigen Wege über den festen Code sind damit ausgeschöpft.
  - Der nächste Schritt ist K2: Der Code wird gemeinsam gefunden statt vorgegeben.

### K2: gemeinsam gefundene Codes

- **K2.0:** Der Code hat keine vorgegebene Bedeutung mehr.
  - Unser Encoder schreibt 8 oder 16 Bit. Er lernt sie gemeinsam mit einem kleinen Decoder darauf, die Aktion
    unseres Planers D zu treffen; D stammt aus eigener Erfahrung (R6).
  - Der freie Code trägt D zu 0,885 (8 Bit, nur 145 Codes) bzw. 0,898 (16 Bit). Mehr holt auch eine volle Tabelle
    nicht heraus.
- **K2.1:** ProveNet synthetisiert darauf kleine Bit-Entscheidungsbäume, 16 oder 32 Knoten (49 oder 97 Byte), bewiesen
  über alle Codes.

| Programm | geübt | nie geübt | Abstand am Ende |
|---|---|---|---|
| Baum 49 B auf 8-Bit-Code | 0,97 | 0,98 | 0,59 cm |
| Baum 97 B auf 8-Bit-Code | 0,98 | 0,98 | 0,56 cm |
| Baum 49 B auf 16-Bit-Code | 0,98 | 0,96 | 0,64 cm |
| Baum 97 B auf 16-Bit-Code | 0,98 | 0,97 | 0,60 cm |
| fester Zellcode, wahre Zellen | 0,97 | 0,96 | 0,96 cm |
| fester Zellcode, von uns geschrieben | 0,96–0,99 | 0,89–0,91 | 1,4–1,7 cm |
| Planer D | 0,99 | 0,99 | |

- **Der frei gelernte Code schlägt jeden festen Code**, selbst den mit wahren Zellen aus dem Simulator.
- **8 Bit und 49 Byte reichen.** Das bewiesene Programm ist ein winziger Regler auf einem gelernten Merkmal, kein
  Nachschlagewerk.
- **Rollen:** Unser Netz übernimmt Wahrnehmung und Bedeutung des Codes, ProveNet die bewiesene Entscheidung.

## K-B: Capture-Go

Das Orakel bekommt zwei 25-Bit-Masken (`me`, `op`) und liefert die legalen Züge, die sofort fangenden Züge und je Zug
die fangenden Antworten des Gegners. Damit ersetzt es in der Vorausschau aus [Capture-Go](Capture-Go) die gelernten
Taktik-Modelle C und E, die dort der Engpass waren (0,24–0,37).

| Spieler (Ertrag je 300 Partien gegen den Zufallsgegner) | Seed 0 | Seed 1 |
|---|---|---|
| wach | 0,92 | 0,88 |
| Vorausschau mit den Regeln | 0,93 | 0,85 |
| Vorausschau mit dem Orakel, wahres Brett | 0,91 | 0,85 |
| Vorausschau mit dem Orakel, Brett aus dem Latent gelesen | 0,79 | 0,74 |

- **Auf dem wahren Brett ersetzt das Orakel die Regeln vollständig.**
- **Auf dem gelesenen Brett schadet schon ein falsch gelesener Punkt:** Das Orakel hält dann einen besetzten Punkt
  für legal. 6 % der Partien endeten mit einem abgelehnten Zug, obwohl der Leser jeden Punkt zu 0,997 trifft.
- **K-B v1: Leser mit Unsicherheit.**
  - Der Leser meldet eine Maske `uncertain`. Ihre Schwelle ist so gewählt, dass 99 % der falsch gelesenen
    Punkte markiert sind.
  - Erlaubt sind nur Züge in `legal & ~uncertain`, die auch legal bleiben, wenn man die unsicheren Punkte als
    Gegner und als leer liest. Das ist ProveNets Vorschlag. `legal & ~uncertain` allein lässt Selbstmordzüge durch,
    wenn nur ein Nachbar falsch gelesen ist.
  - Die abgelehnten Züge fallen damit auf ein Zehntel: gegen den Tiefe-1-Gegner 101 / 168 → 12 / 16 je 300
    Partien.
  - Der Ertrag steigt aber kaum (Zufallsgegner 0,84 / 0,75 statt 0,79 / 0,74; Tiefe-1 unverändert). Ein falsch
    gelesener Punkt verfälscht auch die Bewertung, etwa ein übersehenes Atari.
- **K-B v2: vorsichtige Taktik.**
  - Ein Fang zählt nur, wenn er bei jeder Belegung der 6 unsichersten Punkte gelingt. Eine Gefahr zählt, wenn
    der Gegner bei irgendeiner Belegung fangen kann.
  - Die Rechnung ist exakt und stimmt bit-genau mit ProveNets Kernel überein.
  - Das schadet stark: gegen den Zufallsgegner 0,35 statt 0,79, gegen den Tiefe-1-Gegner −0,74 statt −0,53.
  - Pessimistisch gilt im Mittel die Hälfte der Züge als Verlust, in 36 % der Stellungen sogar alle. Meist liegt
    das an Belegungen, die der Leser für sehr unwahrscheinlich hält.
- **K-B v3: gewichtete Belegungen.**
  - Jede Belegung zählt mit der Wahrscheinlichkeit, die der kalibrierte Leser ihr gibt.
  - Der Absturz von v2 ist damit weg, gegenüber v1 bleibt aber kaum Gewinn: gegen den Zufallsgegner 0,80 statt
    0,79, gegen den Tiefe-1-Gegner −0,50 statt −0,53.
  - Grund: Der Leser legt auf seine unsicheren Punkte im Median nur 1,3 % Gegenmasse. Seine Fehler macht er mit
    Zuversicht.
  - Ein bewiesenes Orakel kann ein falsch gelesenes Brett nicht retten. Der Engpass ist die Wahrnehmung.
- **K-B v4: Der Leser lernt nach.**
  - Der Leser lernt zusätzlich auf Stellungen gegen den Tiefe-1-Gegner. Dort liest er 0,93 statt 0,81 der
    Bretter richtig, auf der alten Verteilung unverändert.
  - Alle Orakel-Spieler legen gegen den Tiefe-1-Gegner zu (+0,03 bis +0,10). Die Lücke zum wahren Brett beträgt nur
    noch 0,07–0,11.
  - Mit dem besseren Leser bringen die Absicherungen (Maske, Gewichte) kaum noch etwas.
- **K1: Unser Netz schreibt den Code.**
  - Statt den Code aus dem eingefrorenen Latent abzulesen, wird eine Kopie unseres Netzes mit Schreib-Kopf Ende zu
    Ende auf den Brett-Code trainiert.
  - Sie schreibt ab der ersten Epoche jedes Brett richtig, auch gegen den Tiefe-1-Gegner.
  - Die Vorausschau mit dem bewiesenen Orakel spielt damit exakt wie auf dem wahren Brett: 0,91 / 0,85 gegen den
    Zufallsgegner, −0,26 / −0,46 gegen den Tiefe-1-Gegner, ohne einen einzigen abgelehnten Zug.
  - Der Engpass von v0–v4 war also das lineare Ablesen, nicht die Wahrnehmung. Das Bild zeigt das Brett ganz; das
    auf Züge trainierte Netz hält es nur nicht in jedem Punkt linear lesbar fest.
  - Nächste Stufe ist K2: Die Codes werden nicht mehr von uns festgelegt, sondern von beiden Seiten gemeinsam
    gefunden.
- **Prüfung:** Im Spiel rechnete das Orakel mit unseren Regeln. ProveNet hat alle 4688 dabei abgefragten Bretter
  durch seinen Kernel gerechnet, die Ausgaben stimmen bit-genau. Die Partien wären mit dem bewiesenen Kernel also
  identisch verlaufen.

Einträge im [Logbuch](https://github.com/schmiereck/net_research/blob/main/LOGBUCH.md): K-A (2026-12-01),
K-B (2026-12-01), K-B Nachprüfung (2026-12-02), K-A v1 (2026-12-02), K-B v1 (2026-12-02), K-B v2 (2026-12-02), K-B v3 (2026-12-02), K-B v4 (2026-12-02), K1 (2026-12-02), K1 am Arm (2026-12-02), K-A v2 (2026-12-02), K-A v3 (2026-12-02), K2.0 und K2.1 (2026-12-02).
