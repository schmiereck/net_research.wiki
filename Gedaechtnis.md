# Gedächtnis

## Notizblock je Modul

- Ein Notizblock je Modul (`_sp4`: 4 Werte, geschrieben mit `m ← mult·m + add`) löst lange Verzögerungen (`delay`
  1,00; ohne 0,00) und kostet auf Aufgaben ohne Gedächtnisbedarf fast nichts.
- Mit **Inhaltsadressierung** und 4 Köpfen (`layer_s_am4`) löst das Gitter die ganze Gedächtnis-Batterie (recall,
  delay, crossmem, cycle_mem je 1,00).
- `cycle_mem`: Gitter-Netze 1,00 ab 100k Parametern, vit / cnn 0,00 in jeder Größe, gru erst mit 400k.

## Wiedergeben ist nicht Vergleichen

- Gitter-Netze können Gespeichertes wiedergeben, aber zunächst nicht mit dem Gesehenen **vergleichen**, wenn das
  Muster wandert (`match_shift`: „immer nein“). Die Zerlegung zeigt: Lesen und Merken gelingen, das Zusammensetzen
  wird nur sehr spät gefunden.
- Ein **Lehrplan** öffnet das: erst „wanderndes Muster merken“ (3000 Updates), dann der Vergleich – Gitter-Netze
  0,00 → 0,97–1,00, bei gleicher Gesamtzahl an Updates. Dieselbe Vorstufe öffnet auch die Roboter-Aufgabe mit drei
  Kandidaten (Hierarchie-Gitter 86 %).
- Lesart: Lange Plateaus sind fehlende Zwischenziele. Das ist die Rolle, die ein Teacher übernehmen soll.

## Gedächtnis im Blick-Regelkreis

- Mehrere Ziele nacheinander, Vorlagen nur vor dem Lauf: zwei Ziele trennen die Bauarten (layer_s 0,72, vitmem 0,23);
  bei drei Zielen hilft der Notizblock beim Lernen (sp4 löst 6 von 6 Seeds, layer_s 3 von 6), kaum beim Ergebnis.
- Gemerkt wird die **Form**, nicht die Lage; die Netze bauen zusätzlich eine Karte der besuchten Körper. Bei sp4
  teilt sich die Arbeit von selbst: Gitter = Karte, Notizblock = Formen.

Details: [`STAND.md`](https://github.com/schmiereck/net_research/blob/main/STAND.md) Abschnitte 2 und 5.
