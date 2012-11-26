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

### Wie kann ich einen Proxy konfigurieren?

Falls jemand das Programm hinter einer Firewall verwenden will, kann man die notwendige Proxy-Konfiguration in der `PortfolioPerformance.ini` ergänzen, indem man unterhalb des Eintrags `-vmargs` folgende Zeilen ergänzen:
```
-Dhttp.proxyHost=<URL> 
-Dhttp.proxyPort=<Port>
-Dhttps.proxyHost=<URL> 
-Dhttps.proxyPort=<Port>
```

und falls nötig
```
-Dhttp.proxyUser=<Username> 
-Dhttp.proxyPassword=<Passwort>
-Dhttps.proxyUser=<Username> 
-Dhttps.proxyPassword=<Passwort>
```

[Danke](http://www.wertpapier-forum.de/topic/38306-portfolio-performance-mein-neues-programm/page__view__findpost__p__787163)