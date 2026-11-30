# Gelernter Teacher (Phase D)

Frage: Lässt sich eine **lokale Lernregel** für die schnellen Gewichte im Inneren eines Netzes finden (per
Evolutionsstrategie, ES), die Backprop ersetzt?

## Befunde

- Eine per ES gefundene Regel für die inneren schnellen Gewichte von layer_s@25k lernt die ausgelassene Aufgabe
  `prev` (64 Beispiele) **ohne Backprop schneller als Backprop**: 0,85 nach 20 Updates (Gradient 0,79, DFA 0,16).
- Ein geteilter Teacher mit Schicht-Kennung kann Kopf- und Innen-Aufgaben zugleich (prev 0,66, xmFF 0,58 nach 20
  Updates); ohne Kennung scheitert er. Der Innen-Gewinn kommt aus einem **Hebb-Term mit globalem Modulator**, nicht
  aus dem rückprojizierten Fehler.
- **Übertragung:** unverändert auf ein viermal größeres Netz derselben Architektur (prev 0,81, Backprop 0,82); auf das
  Hierarchie-Gitter nur am Kopf. Auf eine fernere Aufgabe (`diff`) nicht.
- Auf dem Hierarchie-Gitter findet ES mit längerer Fitness einen Innen-Teil, der bis etwa 50 Updates schneller als
  DFA lernt, dann aber stehen bleibt (0,26–0,30; DFA 0,60 nach 200).

Details: [`PHASE_D.md`](https://github.com/schmiereck/net_research/blob/main/PHASE_D.md).
