# Schnelles Nachlernen (Phasen A–C)

Ziel: Ein trainiertes Netz lernt schnell Neues, ohne das Alte zu vergessen, möglichst ohne Backprop.

## Phase A und B: schnelle Gewichte und Bibliothek

- Normales Nachtrainieren (Adam) **vergisst** die alte Aufgabe zu 50–99 %.
- **Schnelle Gewichte** auf dem eingefrorenen Netz, die nur im passenden Kontext wirken, vergessen nichts. Der
  Kontext lässt sich aus dem **Fehlervergleich** bestimmen (mit und ohne schnelle Gewichte), ohne Orakel.
- **Bibliothek:** mehrere Sätze schneller Gewichte, Auswahl per Fehlervergleich, Verdrängung des am längsten
  unbenutzten Satzes, Schutz gegen schädliches Teilen, Abspalten bei schleichender Veränderung.
  6 Aufgaben 0,77 gegen Orakel 0,80; 12 Aufgaben 0,68 / 0,72; Drift 0,72 / 0,73.
- **Lernregel zweiter Ordnung am Kopf** (rekursive kleinste Quadrate, ohne Backprop; `rls_rf` mit nichtlinearer
  Erweiterung): Servo 0,63 → 0,91, sechs Zahlenfolgen 0,77 → 0,89, zwölf Aufgaben 0,68 → 0,85.
- Im **Populations-Code** sind Kalibrierungen Umordnungen der Ausgänge: `rls_rf` löst jedes Servo-Gerät mit einem
  Update (0,89–1,00); Bibliothek auf Roboter-Kalibrierungen 0,94 gegen Orakel 0,98.
- **Grenze:** Das *Verwalten* der Fähigkeiten ist fast gelöst, das *Lernen* nur am Kopf. Ein anderes Ziel (grün statt
  rot) bleibt mit Schreiben nur am Kopf unlernbar; neue Rechenregeln lernt in 200 Updates keine Methode.

## Phase C: Einfrieren und Andocken

- Ein eingefrorenes Netz mit einer Fähigkeit, seitlich gelesen von einem neuen Modul, macht eine schwere Aufgabe
  lernbar (0 von 9 → 0,32–0,97). Liest jede neue Zelle ihre eingefrorene Zelle (`freeze:pcell`), lösen die Gitter
  fast wie Feintuning, ohne das Alte zu verlieren.
- **Auswahl nach Aufgabe** (`freeze:sel`): Das eingefrorene Netz übernimmt, solange die Episode vertraut aussieht;
  die alte Aufgabe bleibt in allen 12 Läufen ganz. Vertrautheit trennt aber nur Aufgaben mit verschiedener
  Darstellung; gleiche Eingaben brauchen eine Auswahl nach Fehler.
- Sind die alten Daten da, ist **Mischen** am besten.

Details: [`PLAN_TRAINER.md`](https://github.com/schmiereck/net_research/blob/main/PLAN_TRAINER.md),
[`STAND.md`](https://github.com/schmiereck/net_research/blob/main/STAND.md) Abschnitt 3.
