Einführung:
http://buchen.github.com/portfolio/

## Frequently (and Infrequently) Asked Questions

### Kann man die Daten (Umsätze, Kurse) als CSV exportieren?

Im GUI "Datei" -> "Exportieren..." wählen.

Von der Kommandozeile aus:
```
PortfolioPerformance -consoleLog -application name.abuchen.portfolio.ui.commandline export -output <Verzeichnis> -file <Pfad/zur/XMLDatei>
```

Der Aufruf unterscheidet sich nach Betriebssystem. Unter Mac OS X muss man das eigentlich Executable aufrufen:
```
./PortfolioPerformance.app/Contents/MacOS/PortfolioPerformance -application ....
```
