## Wo auf der Stelvio zwei Sekunden stecken

Auf dem 40-Tore-Kurs kannst du eine schnelle Linie mit einer später eingeleiteten Fahrt vergleichen. Der wichtigste Unterschied zeigt sich oft erst hinter dem Tor. Wer früher einlenkt, kann früher wieder geradeaus gleiten. Wer zu eng fährt, riskiert einen Torfehler.

### Ein Versuch für drei Fahrten

1. **Referenz setzen.** Fahre mit der Standardabstimmung bei Sonne. Bleib in der Hocke und merke dir an einer Kuppe den Punkt, an dem du abhebst.
2. **Linie verändern.** Lenke vor der Kurve etwas früher ein. Beobachte mit **B** die Drift und vergleiche mit **G** deine Position zum Geist erst zwei Tore später.
3. **Kuppe drücken.** Beginne ungefähr 0,8 Sekunden vor dem gemerkten Punkt mit der Leertaste. Halte sie über die Kuppe und löse danach. Vergleiche mit **J** und **Y** im Replay die Flugphase und das Tempo nach der Landung.

Im [Fahrmodell](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Core/ModernSki.h) wirkt das Drücken beim Abheben zwischen dem 70. und 99. gehaltenen Simulationsschritt. Bei 100 Hz sind das 0,70 bis 0,99 Sekunden. Der Zeitpunkt hängt von deiner Linie und Geschwindigkeit ab. Dauerhaftes Halten brachte im folgenden Versuch keinen Zeitgewinn.

### Messfahrt vom 19. Dezember 2026

[Getesteter Quellstand 9d435e7](https://github.com/Diamonblack/SkiDownhillLegends/tree/9d435e7e705f9b98fb07114ce573e32fabddd9e9) · Stelvio `geo1`, Replayformat `SC8`, Standardsetup, Sonne. Der [Testfahrer](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Tools/LineChecks.h) trifft alle 100 Millisekunden eine Lenkentscheidung. Jede gezeigte Variante passierte alle 40 Tore ohne Torfehler oder Sturz.

| Variante | Zielzeit | Zeit in der Luft | Kleinster Abstand zum Torrand |
| --- | ---: | ---: | ---: |
| Spätes Einlenken | 1:48,485 | 2,84 s | 5,22 m |
| Früher zur Tormitte | 1:47,786 | 2,91 s | 4,19 m |
| Direkte Linie | 1:46,932 | 3,03 s | 2,83 m |
| Direkte Linie, Taste durchgehend gehalten | 1:46,932 | 3,03 s | 2,83 m |
| Direkte Linie, gezielt gedrückt | **1:46,308** | **2,15 s** | 2,92 m |

Die direktere Linie spart gegenüber der späten Fahrt **1,553 s**. Das gezielte Drücken bringt weitere **0,624 s**. Dafür sinkt die Reserve am engsten Tor um rund 2,30 m. Ein früher Fehler kann den ganzen Vorteil aufzehren.

Das sind reproduzierbare Testfahrten im Spiel. Sie belegen weder ein realistisches Tempo an jeder Kuppe noch eine optimale Linie für menschliche Spieler. Die älteren [SC7-Versuche](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Docs/Modern-Fahrphysik.md) verwenden eine frühere Physikversion.

[Messfahrten selbst erzeugen](Entwicklung) · [Renn-TV und Wiederholung](Renn-TV)
