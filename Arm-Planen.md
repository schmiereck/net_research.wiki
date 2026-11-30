# Arm: Planen im Latent (Phase F am Arm)

Die Lehren aus [Capture-Go](Capture-Go) an der offenen Roboter-Aufgabe „Hand zum Würfel“: Weltmodell und Bewertung
im Latent eines eingefrorenen Netzes, gelernt nur aus eigener Erfahrung, geprüft live im MuJoCo-Simulator des
Partnerprojekts `rdf_thalamus_sml`.

## Aufbau

- **Daten** (Export `reachseq` im Roboter-Projekt): Der Blick ruht auf dem roten Würfel; der Greifpunkt startet
  4–10 cm daneben in 5 cm Höhe und macht 8 Schritte in der Tischebene. Aktion 0 = bleiben, 1–8 = 1,5 cm in eine von
  8 Richtungen, ausgeführt mit der kinematischen Führung des Roboters. Die Politik der Daten ist halb zufällig, halb
  Richtung Würfel.
- **Waches Netz** (layer_s): lernt aus jedem Bild die Richtung des nächsten Schritts, dann eingefroren.

| Baustein | Frage | Ergebnis |
|---|---|---|
| R0 | Liegt die Hand im Latent? | ja: Zelle der Hand auf eine Zelle genau linear lesbar (0,84; Pixel 0,55) |
| R1 | Weltmodell P(h, a) → h' | trägt die Hand 4 Schritte weit (0,79 mit Abrollen; echtes Latent 0,88; ohne Modell 0,22) |
| R2 | Vorausschau im Latent, live | erreicht den Würfel in 97,5 % der Szenen; mehr Vorausschau hilft |
| R3 | Erfahrung nur von einer Seite des Würfels | auf der nie erlebten Seite live etwa die Hälfte (wach 0,43, Vorausschau 0,50–0,52); auch die Wahrnehmung leidet |

## R2: live in MuJoCo

Die Vorausschau durchsucht alle Aktionsfolgen der Länge d im Latent. Sie nutzt das Weltmodell P, einen Erfolgs-Kopf
S (Hand über dem Würfel) und einen Wert-Kopf V (Erfolg im Rest der Folge). Alle drei sind aus eigener Erfahrung
gelernt, ohne Beschriftung der Richtung. Ausgeführt wird die erste Aktion der besten Folge.

![Hand am Ende über dem Würfel, live in 200 frischen Szenen](images/arm_live.png)

- Die Prüfung auf gespeicherten Folgen sagt die Reihenfolge der Spieler live vorher.
- Die Vorausschau wählt andere Wege als der Experte (Übereinstimmung 0,63), kommt aber fast gleich schnell an
  (5,0 gegen 4,7 Schritte).
- Für das wache Netz ist die Aufgabe zu leicht (0,995). Ob sich Planen lohnt, zeigt erst R3: Dort fehlt dem wachen
  Netz die Erfahrung.

## R3: Erfahrung nur von einer Seite

Gelernt nur mit der Hand rechts vom Würfel, getestet live mit Start links: Alle gelernten Spieler kommen nur in etwa
der Hälfte der Szenen an (wach 0,43, Vorausschau 0,50–0,52, gesehene Seite 0,87–0,99). Das einseitig trainierte Netz
trägt die Hand links vom Würfel schon im Latent schlechter (Zelle ±1 0,60 gegen 0,78 beim voll trainierten). Als
Nächstes wird das getrennt: breite Wahrnehmung, einseitige Handlungs-Erfahrung (R3b) – das Gegenstück zur
Blick-Studie, in der Träume die nie gesehene Hälfte erreichten.

Details: [Logbuch ab 2026-11-30](https://github.com/schmiereck/net_research/blob/main/LOGBUCH.md),
[`PLAN_TRAINER.md`](https://github.com/schmiereck/net_research/blob/main/PLAN_TRAINER.md).
