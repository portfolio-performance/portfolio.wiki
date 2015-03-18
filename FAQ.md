# Frequently (and Infrequently) Asked Questions

## Wie kann ich einen Proxy konfigurieren?

Falls jemand das Programm hinter einer Firewall verwenden will, kann man die notwendige Proxy-Konfiguration in der `PortfolioPerformance.ini` ergänzen. Dazu fügt man unterhalb des Eintrags `-vmargs` folgende Zeilen hinzu:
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
