# Capture-Go: Handlungen im Traum bewerten

5×5 Capture-Go (Atari-Go): Wer zuerst einen Stein fängt, gewinnt. Das Ergebnis kommt erst nach mehreren Zügen,
also ein natürliches Signal für ein **gelerntes Bewertungs-Netz** auf Traum-Folgen im Latent (eher MuZero als
AlphaZero). Eigene Umgebung über die gemeinsame Schnittstelle, Experte per Alpha-Beta-Suche (Tiefe 3).

## Die Leiter

Drei Gegner: zufällig (nimmt aber jeden Fang), Suche Tiefe 1, Suche Tiefe 2. Zwei Zug-Formen: ein **Cursor** über die
Motorik-Slots (Verbindung zur Hand-Auge-Führung des Roboters) oder die **Stelle direkt** als eine von 25 Aktionen.

![Score mit Cursor gegen nummerierte Stellen](images/capturego_ladder.png)

Mit Cursor verlieren die Netze selten, bleiben aber hängen (bis 81 % Zeitüberschreitungen). Mit nummerierten Stellen
spielen alle sechs Netze fast wie der Experte. Gegen die Suchgegner sind die Partien kurz und gleichförmig; Vielfalt
gibt es nur gegen den Zufallsgegner.

## Plan G0–G4

Alles im Latent eines eingefrorenen Netzes (layer_s), keine Bilder vorhersagen.

| Baustein | Frage | Ergebnis |
|---|---|---|
| G0 | Ist das Brett aus dem Latent linear lesbar? | ja: layer_s / hier_s 0,99–1,00, auch gegen einen anderen Gegner; Taktik (Fang, Freiheiten) nur teilweise |
| G1 | Weltmodell P(h, eigener Zug, Gegnerzug) → h' | trägt das Brett 4 Runden (0,98, ohne Modell 0,68) |
| G2 | Bewertung V(h) nur aus Partie-Ergebnissen | erreicht die Grenze der verrauschten Ziele; Engpass sind die Taktik-Modelle |
| G3 | Schlaf: V und Zugwahl aus Traum-Folgen lernen | offen |
| G4 | Leitfrage: wenige echte Partien + Träume gegen nur echte Partien | offen |

![G1: Brett aus dem vorhergesagten Latent gelesen, nach 1–4 Runden](images/capturego_world.png)

Abrollen im Training hilft umso mehr, je weiter vorausgesagt wird. Das Latent selbst wird nur etwa zur Hälfte
vorhergesagt, das Brett fast ganz.

![G2: mittlere Rendite der Spieler gegen den Zufallsgegner](images/capturego_players.png)

- Ohne Regularisierung lernt V die Trainingspartien auswendig (AUC Sieg 0,96 im Training, 0,56 im Test).
- Mit Validierungs-Abbruch erreicht V, was die Ziele hergeben (AUC 0,59; der Suchwert selbst 0,61), und liest
  vorhergesagte Latents fast wie echte (Pearson 0,79).
- Eine Runde Vorausschau im Latent mit **regelgenauer Taktik** spielt so gut wie das wache Netz; mit gelernten
  Taktik-Modellen nur 0,24–0,37. Ein **Karten-Kopf** (eine Ausgabe je Stelle) lernt den Fang viel besser (0,92 statt
  0,76), hebt den Spieler aber nicht. Gewichtung seltener Klassen verzerrt die Wahrscheinlichkeiten und schadet.

## Was für den Roboter übertragbar ist

Geprüft am Arm: [Arm: Planen im Latent](Arm-Planen).

- Ein Weltmodell im Latent, gelernt nur aus eigener Erfahrung, trägt über mehrere Schritte – mit Abrollen im Training.
- Bewertung nur aus späten Ergebnissen ist durch das Rauschen der eigenen Politik begrenzt.
- Modelle über Handlungen brauchen eine Ausgabe je Handlung (Karten-Kopf) und echte, nicht gewichtete
  Wahrscheinlichkeiten, wenn eine Vorausschau damit rechnet.

Details: [Logbuch ab 2026-11-29](https://github.com/schmiereck/net_research/blob/main/LOGBUCH.md),
[`PLAN_TRAINER.md`](https://github.com/schmiereck/net_research/blob/main/PLAN_TRAINER.md).
