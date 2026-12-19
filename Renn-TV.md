## Wo ist die Zeit verloren gegangen?

Im Renn-TV siehst du laufende Zeit und Zwischenzeiten. Mit einem Vergleichslauf bedeutet **Grün** einen Vorsprung und **Rot** einen Rückstand. Die Abschnittszeit zeigt, wo sich der Abstand verändert hat.

Angenommen, du liegst an der ersten Zwischenzeit 0,30 s zurück, an der zweiten nur noch 0,10 s. In diesem Abschnitt hast du 0,20 s aufgeholt. Untersuche zuerst den Abschnitt davor.

### Einen Lauf auswerten

1. Fahre ins Ziel und starte mit **V** die Wiederholung. Nutze bei vorhandenem Vergleich **F** für die Verlustanalyse.
2. Wechsle im Modern-Replay mit **Bild auf** und **Bild ab** zwischen Abschnitten. Achte auf den Beginn der Lenkbewegung und auf die Geschwindigkeit hinter dem Tor.
3. Springe mit **J** zum nächsten Absprung. Schalte mit **Y** die Zeitlupe ein und beobachte den Landepunkt.
4. Drücke **Enter**, um die Abfahrt selbst neu zu starten. Ändere einen einzigen Punkt und prüfe den Abstand erst hinter der folgenden Kurve.

| Taste | Anzeige |
| --- | --- |
| H | Renn-TV ein- oder ausblenden |
| F8 | Zwischen TV-Grafik und Analyse wechseln |
| C | Kameraperspektive wechseln |
| I | Fahrlinien umschalten |
| G | Geist umschalten |
| B | Fahrdaten und Bodeninformationen anzeigen |
| M | Teamfunk umschalten |
| P | Anhalten oder fortsetzen |

Die [Zeitmessung im Renn-TV](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Core/RaceTV.h) liest die gespeicherten Simulationsschritte aus. Für eine Zwischenzeit zwischen zwei Schritten interpoliert sie die erste Überquerung. Das macht dieselbe Stelle auch nach einem Sprung im Replay vergleichbar.

[Zur Fahrtechnik](Fahrtechnik) · [Geist aus dem Online-Cup laden](Online-Cup)
