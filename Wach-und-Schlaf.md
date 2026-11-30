# Wach- und Schlafphase (Phase F)

Idee: Tagsüber lernt ein Netz schnell mit einer Wach-Regel aus wenigen echten Beispielen; nachts überträgt es das
Gelernte über **Träume** in ein zweites Modul. Vorgabe: **Vorhersage und Träumen im Latent-Space**, keine Bilder
vorhersagen.

## Kreislauf aus Wachen und Schlafen

- Eine innen gelernte Fähigkeit wandert allein über Träume, beschriftet vom wachen Netz, in ein zweites Modul und wird
  dabei besser (0,77–0,83 gegen 0,68). Mit `rls_rf` als Schlaf-Lerner wandern auch Kopf-Fähigkeiten, ohne Backprop.
- Mit einem **Überraschungs-Schalter** (die Wach-Regel lernt nur, solange genug Beispiele falsch sind) wird der
  Kreislauf von Tag zu Tag besser; nach 8 Tagen gleichauf mit direktem Training auf allen echten Beispielen.
- Eine per ES im Kreislauf geformte Wach-Regel zerfällt nicht mehr; auf einer neuen Kopf-Aufgabe trägt der Schlaf
  +0,20.

## Träume im Latent auf Roboter-Bildern

Ein eingefrorenes Blick-Netz liefert das Latent; ein **Latent-Prädiktor**, gelernt aus den eigenen Augenbewegungen,
sagt das nächste Latent nach einem Blick-Schritt vorher. Die Folge eines Blick-Schritts lässt sich ebenfalls aus
eigener Erfahrung lernen (so gut wie die Geometrie). Prüffall: eine neue Blick-Kalibrierung, deren Beispiele nur aus
einer Hälfte des Blickfelds kommen.

![Blick am Würfel nach 3 Schritten in der nie gesehenen Hälfte: gespeicherte Bilder und live in MuJoCo](images/latent_loop.png)

- Im **geschlossenen Regelkreis** bringen die im Schlaf aus Träumen gelernten Kalibrierungen den Blick in der nie
  gesehenen Hälfte nach 3 Schritten zu 0,96 an den Würfel (direktes Training 0,60), auch mit einer über viele Geräte
  gelernten Abbildung ohne Wissen über die Test-Geräte (0,95).
- **Live in MuJoCo**, in frischen Szenen: 0,93 / 0,92 gegen 0,57; die gespeicherten Bilder sagen das Live-Ergebnis bis
  auf 0,02 voraus. Eine Hand nahe am Ziel kostet 0,08–0,12.
- Der Regelkreis verzeiht Fehler in der Größe des Schritts, nicht in der Richtung.

Weiter mit [Capture-Go](Capture-Go): Träume nicht nur beschriften, sondern **bewerten**.

Details: [Logbuch ab 2026-11-27](https://github.com/schmiereck/net_research/blob/main/LOGBUCH.md).
