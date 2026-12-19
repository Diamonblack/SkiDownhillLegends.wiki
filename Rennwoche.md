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

### Beobachtung melden

Hilfreich sind Streckenname, Spielversion, Tor oder Zwischenzeit, Ski, Wetter und die Stelle im Video. Beschreibe, was du siehst und wie sich die Fahrt dort anfühlt. [Beobachtung einreichen](https://github.com/Diamonblack/SkiDownhillLegends/issues/new/choose).
