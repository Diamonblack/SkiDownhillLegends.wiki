## Die erste Fahrt

### Windows-Vorschau

Lade unter [Releases](https://github.com/Diamonblack/SkiDownhillLegends/releases) die Windows-x64-ZIP der gewünschten Version herunter. Entpacke den gesamten Ordner und öffne `Ski Downhill Legends.exe`. Die erste Vorschau enthält einen vereinfachten Fahrer. Streckenauswahl, Bedienung und Online-Funktionen können vom Entwicklungsstand abweichen.

Wähle im Menü **Abfahrt starten** und drücke am Starthaus **Enter**. Fahre für den ersten Versuch mit der voreingestellten Skikombination. Schau am Tor schon auf den Ausgang der nächsten Kurve.

### Stelvio aus dem Quellcode starten

Für den aktuellen Stand brauchst du Windows, Unreal Engine 5.9 und Visual Studio mit dem Workload *Spieleentwicklung mit C++*. Entpacke den [Quellcode von main](https://github.com/Diamonblack/SkiDownhillLegends/archive/refs/heads/main.zip) und öffne PowerShell im Ordner mit `AlpinRacing.uproject`. Passe den Engine-Pfad an deine Installation an.

```powershell
$engine = 'C:\Program Files\Epic Games\UE_5.9'
.\Build-Unreal.ps1 -EngineRoot $engine -RacingMode Modern -Piste Stelvio -Procedural -Run
```

Der erste Build kann länger dauern. Für die grafische Streckenauswahl baust du das Menü mit `.\Launcher\Build.ps1`. Bei einem abweichenden Installationsort kannst du vor dem Start des Menüs `$env:UE_5_9_ROOT = $engine` setzen.

### Tasten für die Abfahrt

| Taste | Wirkung |
| --- | --- |
| Enter | Countdown starten oder aus dem Replay selbst fahren |
| A / D oder ← / → | Links oder rechts lenken |
| W oder ↑ | In die Hocke gehen |
| S oder ↓ | Bremsen |
| Leertaste | Vor der Kuppe drücken und über den Übergang halten |
| R / P | Neu starten oder pausieren |
| K / N | Vor dem Start Ski oder Wetter wechseln, soweit die Wertung es erlaubt |
| B | Fahrdaten ein- oder ausblenden |
| G | Vergleichsgeist ein- oder ausblenden |

Nach dem Ziel öffnet **V** die Wiederholung. [So liest du den Vergleich im Renn-TV](Renn-TV).
