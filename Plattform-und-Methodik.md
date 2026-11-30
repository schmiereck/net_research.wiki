# Plattform und Methodik

## Eine Schnittstelle für alle Aufgaben

Jede Aufgabe, ob Bitmuster, Bild, Text, Spiel oder Roboter-Kamera, wird auf dieselbe Schnittstelle abgebildet:

- **Input:** ein RGB-Bild mit 3×16×16 Pixeln pro Zeitschritt.
- **Output:** 64 Logits in festen Bereichen. Ein Ausgabe-Neuron bedeutet in jeder Aufgabe dasselbe.

| Bereich | Slots | Verwendung |
|---|---|---|
| Motorik | 0–7 | Aktionen in Spielen (links, rechts, hoch, runter, Feuer, …) |
| Klassifikation | 8–17 | Klasse des Bildes |
| Bit-Vorhersage | 18–25 | nächstes Bit / nächste Bitzeile |
| Symbol-Vorhersage | 26–63 | nächstes Zeichen; auch die 25 Brettstellen von Capture-Go |

Jedes Netz hat die API `forward(x, state) -> (logits, state)` und etwa 100k Parameter (automatisches
Parameter-Matching über die Breite). Netze mit Zustand laufen überall mit. Spiele werden per DAgger von einem
Skript-Experten gelernt; ihr Score ist zwischen Zufall (0) und Experte (1) normiert. Schritt-Aufgaben (Blick, Servo)
geben seit 2026-11-14 einen Populations-Code aus (Glocke über 16 Ausgänge je Achse) statt Bits.

## Aufgaben als Leiter

Aufgaben bilden eine **gestufte Leiter von leicht bis unlösbar**, damit sie Architekturen trennen. Ein Netz muss eine
Stufe bestehen (jede Aufgabe ≥ 0,75), um zur nächsten zugelassen zu werden. Pfad A prüft Steuern und Planen, Pfad M
Gedächtnis:

![Benchmark-Sieb: 50 Architekturen durch die Stufen A1–A4 und M1–M4](images/sieve.png)

Aufgaben werden nicht nachträglich für ein Netz zurechtgebogen; schwerere Varianten kommen als neue Sprossen dazu.

## Methodik einer Studie

Jede Studie steht als eigener Eintrag im [Logbuch](https://github.com/schmiereck/net_research/blob/main/LOGBUCH.md):

1. **Frage** und Aufbau.
2. **Vorhersage vor dem Lauf**, mit Zahlen, im Abschnitt „Laufend / offen“. Was vorher schon zu sehen war
   (Rauchtests), wird offengelegt.
3. **Ergebnis**, dann **Vergleich mit der Vorhersage** mit ehrlicher Bilanz („2 von 4 getroffen“).
4. **Schluss** und **Belege** (Ergebnisdateien, Commit).

Alte Einträge werden nie umgeschrieben; Korrekturen kommen als neuer Eintrag. Die Trefferquote der Vorhersagen
steht auch in den Commit-Nachrichten.

## Rechnen

Lokal laufen kurze Studien; lange Läufe gehen an einen Worker-PC (bis 14 Prozesse) über eine gemeinsame Freigabe
(`netresearch/jobs.py`, siehe [`WORKER.md`](https://github.com/schmiereck/net_research/blob/main/WORKER.md)).
