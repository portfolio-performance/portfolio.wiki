# Frequently (and Infrequently) Asked Questions

## Exit Code=13

Portfolio Performance startet mit der Fehlermeldung "Java was started but returned exit code=13".

Das Problem ist eine falsche Bit Version des Programms. 
Relevant ist leider nicht die Bit Version des Betriebsystems.
Wenn man auf einem 64bit Windows ein 32bit Java installiert, brauchst man auch die 32bit Version von PP.

## Wie kann ich einen Proxy konfigurieren?

Eine Proxy kann man über die Einstellungen konfigurieren:

<img src="https://raw.githubusercontent.com/buchen/portfolio/1a6f15366d827df788496a28b8216498f4265308/images/nn_proxy_config.png" width="471" height="295">

Falls eine Proxy-Server-Authentifizierung notwendig ist, kann man den Benutzer und das Passwort in der `PortfolioPerformance.ini` ergänzen. Dazu fügt man *unterhalb des Eintrags `-vmargs`* folgende Zeilen hinzu:
```
-Dname.abuchen.portfolio.proxyUser=<benutzer>
-Dname.abuchen.portfolio.proxyPassword=<passwort>
```

## Kann man historische Kurse mehrerer Wertpapiere gleichzeitig exportieren?

Man kann alle Kurse auf einmal exportieren mit *Datei* -> *Exportieren...* -> *Wertpapiere* -> *Alle historischen Kurse*. Das Ergebnis ist einen [CSV](http://de.wikipedia.org/wiki/CSV_%28Dateiformat%29) Datei die man in Excel öffnen kann. Für jedes Wertpapier gibt es eine eigene Spalte.