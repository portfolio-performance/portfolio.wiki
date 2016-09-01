# Frequently Asked Questions

### Exit Code=13

*Portfolio Performance startet mit der Fehlermeldung "Java was started but returned exit code=13".*

Das Problem ist eine falsche Bit Version des Programms.
Relevant ist leider nicht die Bit Version des Betriebsystems.
Wenn man auf einem 64bit Windows ein 32bit Java installiert, brauchst man auch die 32bit Version von PP.

### Mac OS X: Unresolved requirement

*Nach dem Start kommt folgende Fehlermeldung:*
```
Unresolved requirement: Require-Capability: osgi.ee; filter:="(&(osgi.ee=JavaSE)(version=1.7))"
```

Portfolio Performance braucht Java in der Version 8. Unter Mac OS X muss man dazu das [Java Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installieren. Es reicht nicht, nur die Java Runtime Environment (JRE) zu installieren. Aus welchen Gründen auch immer wird die nicht gezogen und stattdessen das alte (legacy) Java 6 von Apple verwendet.

### Wie kann ich einen Proxy konfigurieren?

Eine Proxy kann man über die Einstellungen konfigurieren:

<img src="https://raw.githubusercontent.com/buchen/portfolio/1a6f15366d827df788496a28b8216498f4265308/images/nn_proxy_config.png" width="471" height="295">

Falls eine Proxy-Server-Authentifizierung notwendig ist, kann man den Benutzer und das Passwort in der `PortfolioPerformance.ini` ergänzen. Dazu fügt man *unterhalb des Eintrags `-vmargs`* folgende Zeilen hinzu:
```
-Dname.abuchen.portfolio.proxyUser=<benutzer>
-Dname.abuchen.portfolio.proxyPassword=<passwort>
```

### Kann man historische Kurse mehrerer Wertpapiere gleichzeitig exportieren?

Man kann alle Kurse auf einmal exportieren mit *Datei* -> *Exportieren...* -> *Wertpapiere* -> *Alle historischen Kurse*. Das Ergebnis ist einen [CSV](http://de.wikipedia.org/wiki/CSV_%28Dateiformat%29) Datei die man in Excel öffnen kann. Für jedes Wertpapier gibt es eine eigene Spalte.

### Ist es möglich Aktiensplits im Nachhinein zu editieren oder wieder zu löschen?

Das ist aktuell nicht implementiert. Man kann die Information aus dem XML löschen in dem man die XML Datei in einem Texteditor öffnet, nach folgendem Text sucht und löscht (mit einer Kopie arbeiten!):

```xml
<events>
  <event>
    <date>2013-04-24</date>
    <type>STOCK_SPLIT</type>
    <details>1:10</details>
  </event>
</events>
```

Das löscht natürlich nur die Info dass es einen Stock Split gab. Wenn Kurse umgerechnet wurden, dann bleiben die wie sie sind. Wenn Buchungen umgerechnet wurden, dann bleiben die die wie sie sind.

Die Aktiensplit Funktionalität ist etwas "brute force" implementiert - es werden die historischen Kurse und Buchungen verändert.

[Forum](http://www.wertpapier-forum.de/topic/38306-portfolio-performance-mein-neues-programm/page__st__1480__p__1004856#entry1004856)

### Was tun wenn Yahoo Finance keine (historischen) Kurse hat?

Alternativ kann man eine URL konfigurieren. Die Webseite wird dann heruntergeladen und es wird nach einer Tabelle gesucht, die Kursdaten enthält. Im Forum gibt es dazu ein Beispiele [hier](http://www.wertpapier-forum.de/topic/38306-portfolio-performance-mein-neues-programm/page__view__findpost__p__1021093).

### Woher den aktuellen Goldkurs nehmen?

Im Prinzip in dem man ein passendes Wertpapier findet. Siehe [hier für Unzen](http://www.wertpapier-forum.de/topic/38306-portfolio-performance-mein-neues-programm/page__st__700__p__911611#entry911611) oder [hier für Gramm und Kilo](http://www.wertpapier-forum.de/topic/38306-portfolio-performance-mein-neues-programm/page__view__findpost__p__1009508). Oder [Silber](http://www.wertpapier-forum.de/topic/38306-portfolio-performance-mein-neues-programm/page__view__findpost__p__1015040).


### Können Anleihen erfasst werden?

Aktuell werden die Besonderheiten von Anleiheninvestments (Stückzinsen, Stückelung, etc.) vom Programm nicht direkt unterstützt, die Implemntierung ist [angedacht](https://github.com/buchen/portfolio/issues/177). In der Zwischenzeit lassen sich Anleihen über Umwege als einfaches Wertpapier abbilden, [siehe Anregung im Forum](http://www.wertpapier-forum.de/topic/38306-portfolio-performance-mein-neues-programm/page__st__960__p__941469#entry941469).