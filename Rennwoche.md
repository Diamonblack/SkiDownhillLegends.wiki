## Bormio · Stelvio

**Stand der Streckendaten vom 19. Dezember 2026.** Der [Rennfokus](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Config/Rennfokus.json) enthält den geplanten Termin, die Disziplin und das Datum der verwendeten Rennreferenz. Bei Verschiebungen gilt der [offizielle FIS-Renneintrag](https://www.fis-ski.com/DB/general/event-details.html?eventid=62997&racecodex=0024&seasoncode=2027&sectorcode=AL).

| Merkmal | Im Projekt hinterlegt |
| --- | --- |
| Modus und Disziplin | Modern · Abfahrt (DH) |
| Training | 26. und 27. Dezember 2026 |
| Geplanter Start | 28. Dezember 2026, 11:30 Uhr Ortszeit |
| Referenz | 7. Februar 2026 |
| Spielkurs | Stelvio, Geometrie `geo1`, 40 Tore |

**Die Torsetzung für das Dezemberrennen ist unbestätigt.** Die 40 Tore gehören zum Spielkurs. Die Vergleichszeiten aus der [Fahrtechnik](Fahrtechnik) stammen aus der Simulation.

### Wie eine Rennwoche entsteht

1. **Termin und Referenz festhalten.** Im [Kalender](https://www.fis-ski.com/DB/alpine-skiing/calendar-results.html?sectorcode=AL&categorycode=WC&disciplinecode=DH) die nächste Abfahrt prüfen und ältere Daten mit ihrem tatsächlichen Datum kennzeichnen.
2. **Strecke aufbauen.** Die [Stelvio-Geometrie](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Core/StelvioGeometry.h) beschreibt die seitliche Lage, Höhe, Breite und Querneigung entlang der Piste. Die [Streckendaten](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Core/PisteData.h) liefern die Grundlage für die Tore.
3. **Mit TV-Bildern vergleichen.** An denselben Kuppen und Kurven prüfen, wann die nächste Flagge auftaucht, wie die Piste abfällt und wo Fangnetze, Wald und Zielarena das Blickfeld bestimmen.
4. **Abschnitte fahren.** Einlenkpunkt, Tempo am Kurvenausgang, Flugzeit und Landepunkt vergleichen. Zwei fast gleiche Zielzeiten können sehr unterschiedliche Fahrten verdecken.
5. **Vergleichbarkeit prüfen.** Änderungen an Geometrie, Physik und Wetter dokumentieren. Referenzfahrten für die jeweilige Version neu erzeugen.

### Bormio im TV wiederfinden

Für den Bildvergleich verwenden wir den geschnittenen FIS-Clip von Dominik Paris in Bormio. Die Links springen zur **Videozeit**. Die eingeblendete Rennuhr läuft wegen der Schnitte anders. Der historische Lauf dient als Anschauungsmaterial für die Strecke. Seine Tore und seine Zielzeit lassen sich nicht auf die geplante Rennwoche übertragen.

| Videozeit | Worauf du beim Vergleich achten kannst |
| --- | --- |
| [00:02–00:09](https://www.youtube.com/watch?v=RyJstUPOToY&t=2s) | Welche Teile des Tals siehst du am Start zwischen den dunklen Waldkanten? |
| [00:16–00:32](https://www.youtube.com/watch?v=RyJstUPOToY&t=16s) | Wie verändert sich der Glanz des Eises mit der Kurvenlage? |
| [00:49–00:58](https://www.youtube.com/watch?v=RyJstUPOToY&t=49s) | Wann wechselt Paris die Kante, wann entsteht die Schneefahne und wo beginnt die Kuppe? |
| [01:02–01:10](https://www.youtube.com/watch?v=RyJstUPOToY&t=62s) | Wie zeigen blaue Linien und Fangnetze das Gefälle? |
| [01:12–01:24](https://www.youtube.com/watch?v=RyJstUPOToY&t=72s) | Wann wechselt die Kamera am Zielbogen, wie viel Auslauf bleibt sichtbar? |

### Beobachtung melden

Hilfreich sind Streckenname, Spielversion, Tor oder Zwischenzeit, Ski, Wetter und die Stelle im Video. Beschreibe, was du siehst und wie sich die Fahrt dort anfühlt. [Beobachtung einreichen](https://github.com/Diamonblack/SkiDownhillLegends/issues/new/choose).
