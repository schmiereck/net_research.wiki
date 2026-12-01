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
| R3–R3d | Fertigkeit nur auf einer Seite geübt | ist nur die Fertigkeit einseitig (Bewegung und Erfolg überall erlebt, Wert aus Träumen), erreicht die Vorausschau die nie geübte Seite live zu 0,98 (wach 0,27) |
| R4 | nur Zufalls-Bewegen (2,7 % Erfolge) | Vorausschau mit Wert aus Träumen 0,93–0,97; Monte-Carlo-Wert 0,36–0,81 |
| R5 | Planer im Schlaf in einen schnellen Kopf übertragen | ohne Suche auf der nie geübten Seite 0,84 / 0,95 (Lehrer 0,93 / 0,97); aus nur geträumten Zuständen gleich gut |
| R6 | Tag und Nacht im Wechsel, mit eigener Erfahrung | nie geübte Seite 0,20–0,27 → nach einer Nacht 0,91–0,92 → nach zwei 0,99; geübte Seite bleibt 0,96–1,00 |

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

## R3–R5: die nie geübte Seite

Das wache Netz übt nur mit der Hand rechts vom Würfel; getestet wird live mit Start links (je 100 Szenen). Schritt
für Schritt wurde breiter, was das System außer der eingeübten Fertigkeit erlebt hat:

![Nie geübte Seite: waches Netz gegen Vorausschau, R3 bis R4](images/arm_heldout.png)

- **R3:** Alles einseitig gelernt (Wahrnehmung, Weltmodell, Erfolg, Wert). Etwa die Hälfte kommt an.
- **R3b:** Die Wahrnehmung (wo ist die Hand) ist auf beiden Seiten gelernt, alles andere einseitig. Das reicht nicht.
- **R3c:** Dazu kommt das Weltmodell aus Bewegungen beider Seiten, ohne Aufgaben-Signal; der Wert wird im Schlaf durch
  Wert-Iteration auf Träumen gelernt. Der Weg stimmt jetzt (Abstand am Ende 3,3 statt 6,3 cm), aber der nur rechts
  gelernte Erfolgs-Kopf erkennt das Ziel von links nicht.
- **R3d:** Auch der Erfolg („Hand über dem Würfel“) ist auf beiden Seiten erlebt. Die Vorausschau kommt auf der nie
  geübten Seite so gut an wie der Experte (0,98–1,00 in 4,8 Schritten), das eingeübte Netz nicht (0,27).

- **R3e (Kontrollen):** Ein zweiter Seed bestätigt R3d (0,99). Ein Wert aus echten Folgen beider Seiten statt aus
  Träumen trägt mit drei Schritten Vorausschau genauso (0,99), mit einem Schritt aber schlechter (0,83 gegen 1,00):
  Die Wert-Iteration in Träumen liefert den Wert guten Handelns, der Monte-Carlo-Wert den der halb zufälligen
  Daten-Politik. Ein guter Wert spart Vorausschau.

- **R4 (reines Zufalls-Bewegen):** Weltmodell, Erfolg und Wert lernen nur aus zufälligen Bewegungen; nur 2,7 % der
  Folgen treffen den Würfel (vorher 48 %). Mit dem Wert aus Träumen kommt die Vorausschau auf der nie geübten Seite
  trotzdem zu 0,93–0,97 an. Der Monte-Carlo-Wert der Zufalls-Politik zeigt kaum eine Richtung (ein Schritt
  Vorausschau 0,36, drei Schritte 0,81). Hier ist der Schlaf also nötig.
- **R5 (Planer im Schlaf in den Kopf):** Der Planer beschriftet im Schlaf 30 000 Zustände mit seinem ersten Schritt;
  ein neuer wacher Kopf lernt sie und ersetzt den einseitig geübten. Zur Laufzeit rechnet er einen Schritt statt 729
  Folgen und kommt auf der nie geübten Seite zu 0,84 / 0,95 an (Lehrer 0,93 / 0,97). Die Zustände dürfen auch nur
  geträumt sein (Start auf der geübten Seite, dann zufällige Schritte durch das Weltmodell): 0,84 / 0,94.

Lesart: Aufgabenfreies Bewegen mit seltenen Erfolgs-Ereignissen plus ein im Schlaf aus Träumen gelernter Wert und
Planen im Latent decken Lagen ab, in denen die eingeübte Fertigkeit fehlt – das Gegenstück zur Blick-Studie. Im
Schlaf wird daraus eine schnelle wache Fertigkeit (R5): der Kreislauf aus [Wach und Schlaf](Wach-und-Schlaf), hier
für eine nie geübte Lage geschlossen. R6 zeigt, dass das System sich die nötige Erfahrung selbst holen kann.

## R6: Tag und Nacht im Wechsel

Start wie R3b: Die Wahrnehmung kennt beide Seiten, Bewegung, Erfolg und Fertigkeit sind nur rechts erlebt.

- **Tag:** Das System handelt selbst mit seinem schnellen Kopf D und 30 % zufälligen Aktionen in 2000 frischen
  Szenen beider Seiten. Aufgezeichnet werden Bilder, eigene Aktionen und das Erfolgs-Ereignis.
- **Nacht:** Weltmodell, Erfolg und Wert lernen neu aus der geübten Seite plus aller eigenen Erfahrung; der Wert
  im Schlaf aus Träumen. Dann wird der Planer auf wiederabgespielten Bildern in D übertragen (wie R5).

![R6: Erfolg nach jeder Nacht und am Tag](images/arm_nights.png)

- Am ersten Tag gelingt links nur jede sechste Szene. Das reicht: Nach der ersten Nacht kommt D links zu 0,91–0,92
  an, nach der zweiten zu 0,99, ohne Suche zur Laufzeit.
- Die geübte Seite leidet nicht (0,96–1,00 nach jeder Nacht).
- Am Tag steigt der Erfolg links von 0,14–0,19 auf 0,63–0,65; mehr lässt der Zufallsanteil nicht zu.
- Das einzige Signal aus der Welt ist das Erfolgs-Ereignis. Die Richtung lernt der Kopf vom eigenen Planer.

Offen: ein Erfolgs-Signal ohne Simulator, mehrere Aufgaben, Vergessen bei wechselnder Welt.

Details: [Logbuch ab 2026-11-30](https://github.com/schmiereck/net_research/blob/main/LOGBUCH.md),
[`PLAN_TRAINER.md`](https://github.com/schmiereck/net_research/blob/main/PLAN_TRAINER.md).
