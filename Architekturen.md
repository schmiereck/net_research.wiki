# Architekturen

## Bauarten

- **Klassische Netze:** MLP, CNN, komplexwertiges MLP (CVNN), Vision Transformer (ViT), GRU, LSTM, Attention-Speicher.
- **Bus-Netze:** Module lesen einen gemeinsamen Signal-Bus und schreiben zurück (add, mul, gate, film).
- **Layer-Gitter** (`layer_*`): Module in Reihen und Spalten; jedes liest die drei Nachbarn darüber und seine
  seitlichen Nachbarn aus dem vorherigen Zeitschritt, hat also eingebautes Gedächtnis.
- **Hierarchie-Gitter** (`hier_*`): Schachbrett-Anordnung mit Verbindungen nach oben über den vorherigen Zeitschritt.
- Varianten: `_s` ein **geteiltes** Modul an allen Positionen, `_i` individuelle Module bei gleicher Parameterzahl,
  `_iw` individuelle Module mit gleicher Breite (2,5- bis 19-mal mehr Parameter).

## Benchmark (15 Aufgaben, 3 Seeds, 1500 Updates)

![Score je Modell und Aufgabe](images/heatmap.png)

| Modell | Gesamt | Parameter |
|---|---|---|
| layer_s | **0,80 ± 0,01** | 101k |
| layer_iw | 0,80 | 1879k |
| layer_i | 0,71 | 97k |
| hier_s | 0,70 | 100k |
| cnn | 0,69 | 103k |
| attnmem / gru / mlp | 0,57 / 0,56 / 0,49 | ~100k |

## Befunde

- **Geteilte Gewichte im Gitter:** gleiche Leistung wie gleich breite individuelle Module mit einem Bruchteil der
  Parameter. Der Vorteil kommt aus der **Modulbreite**, die das Teilen bei festem Budget erlaubt, nicht daraus, dass
  geteilte Gewichte besser lernen. Die Positionen verlangen fast senkrechte Änderungen (Cosinus ≈ 0); das geteilte
  Modul bringt die Rollen in getrennten Unterräumen unter.
- **Multi-Task** (ein Netz für alle 15 Aufgaben, ohne Aufgaben-Kennung): kostet 15–35 %; layer_s bleibt vorn (0,60).
  Am meisten leiden Aufgaben mit gleichem Ausgabebereich und ähnlichem Bild.
- **Größe:** 25k → 100k Parameter bringt fast überall viel, 100k → 400k wenig. Die **Spaltenzahl** des Gitters wirkt
  stärker als die Größe und ändert vor allem das Lerntempo, je Aufgabe verschieden.
- **Bezugsrahmen:** Grid-Welten scheitern nicht an der Größe, sondern am Bezugsrahmen – auf den Spieler zentriert
  98 %, im festen Bild fast nie.
- **CNN** bleibt bei räumlichen Spielen (`crossing`, `maze`) ungeschlagen; **vit** löst Servo schon mit 25k, scheitert
  aber in jeder Größe an Zahlenfolgen und Gedächtnis.

Details: [`README.md`](https://github.com/schmiereck/net_research/blob/main/README.md),
[`results/report.md`](https://github.com/schmiereck/net_research/blob/main/results/report.md).
