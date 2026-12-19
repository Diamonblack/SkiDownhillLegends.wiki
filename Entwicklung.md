## Vom Quellcode zur messbaren Fahrt

Der C++-Fahrkern berechnet die Bewegung in festen Schritten von 0,01 Sekunden. Unreal stellt die Fahrt dar, nimmt Eingaben entgegen und spielt Geräusche ab. Für einen Fahrvergleich brauchst du dieselbe Geometrie, Physikversion, Skieinstellung und Wetterlage.

### Stelvio testen

Öffne PowerShell im Projektordner. Die Testskripte erwarten die Visual Studio 2022 Build Tools mit dem x64-C++-Werkzeugsatz. Für den ersten Befehl brauchst du den Unreal-Editor nicht.

```powershell
.\Tools\PhysicsTest.ps1
```

Das Skript liest [Rennfokus.json](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Config/Rennfokus.json). Es baut den Testfahrer und die Sprungauswertung. Bei Stelvio `geo1` findest du im lokalen Verzeichnis `Saved\Test` unter anderem folgende Ergebnisse.

| Datei | Inhalt |
| --- | --- |
| `Stelvio-geo1-technique-sc8.csv` | Zeit, Weg, Drift, Torreserve und Flugzeit pro Linie |
| `Stelvio-geo1-fps-sc8.csv` | Schrittzahl und Zeit für unterschiedliche Bildraten |
| `Stelvio-geo1-turns-sc8.csv` | Torvergleich mit Geschwindigkeit und Zeitverlust über die Folgetore |
| `Stelvio-geo1-cut-press-sc8.run` | Eingabefolge der direkten Fahrt mit abgestimmtem Drücken |

Beim Test vom 19. Dezember 2026 blieben für dieselben Eingabefolgen Schrittzahl, Aufzeichnung und Zielzeit bei **30, 60, 90, 120, 144 und 240 FPS** identisch, auch mit einer simulierten Unterbrechung von 370 ms. Das prüft die Verarbeitung vorgegebener Eingaben. Ein [zweiter Test](https://github.com/Diamonblack/SkiDownhillLegends/blob/9d435e7e705f9b98fb07114ce573e32fabddd9e9/Tools/InputChecks.h) verteilte **1.578 zeitgestempelte Eingabeereignisse** auf Bilder bei 60, 144 und 240 FPS. Auch mit der Unterbrechung erzeugten alle sechs Varianten dieselbe Aufzeichnung und Zielzeit. Die Verzögerung von Tastatur, Monitor und Darstellung muss im Spiel getrennt gemessen werden.

Für die Technikfahrt mit Unreal Engine 5.9 nach dem Physiktest den Installationspfad anpassen und ausführen.

```powershell
$engine = 'C:\Program Files\Epic Games\UE_5.9'
.\Build-Unreal.ps1 -EngineRoot $engine -RacingMode Modern -Piste Stelvio -Procedural -Technique -Demo
```

### Wo steckt was?

| Aufgabe | Einstieg im Repository |
| --- | --- |
| Gelände und Bewegung | [RaceSim.h](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Core/RaceSim.h) und [ModernSki.h](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Core/ModernSki.h) |
| Eingaben und Zeitraster | [RaceInput.h](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Core/RaceInput.h) |
| Streckenumgebung | [AlpineRegion.cpp](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/AlpineRegion.cpp) und [Mountain.cpp](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Mountain.cpp) |
| Zwischenzeiten und TV-Grafik | [RaceTV.h](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/Core/RaceTV.h) und [ModernBroadcast.cpp](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/ModernBroadcast.cpp) |
| Ski-, Start- und Zielgeräusche | [RaceAudio.cpp](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/RaceAudio.cpp) und [Quellen](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/NOTICE.md) |
| Cup im Spiel und Menü | [CupClient.cpp](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Source/AlpinRacing/CupClient.cpp) und [Cup.cs](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/Launcher/Cup.cs) |

### Einen Befund dokumentieren

Gib im [Fehlerbericht](https://github.com/Diamonblack/SkiDownhillLegends/issues/new/choose) Commit oder Release, Strecke, Modus, Wetter, Ski, Eingabegerät und die erste auffällige Stelle an. Trenne Erwartung und Beobachtung. Bei Vergleichen hilft eine Zeit vor und eine nach der Kurve. Prüfe Anhänge auf persönliche Daten.

[Mitmachen](https://github.com/Diamonblack/SkiDownhillLegends/blob/main/.github/CONTRIBUTING.md) · [Fahrtechnik](Fahrtechnik) · [Wiki-Start](Home)
