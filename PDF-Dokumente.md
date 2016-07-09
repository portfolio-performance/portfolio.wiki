# Buchungen aus PDF Dokumenten importieren

Historische Buchungen können aus PDF Dateien importiert werden. Typischerweise sind das die Dokumente, die man im Postfach seines Brokers herunterladen kann.

Aufruf über das Menü **Datei** -> **Importieren...** -> **Bank**.

Die PDF Datei wird zunächst in reinen Text umgewandelt. Anschliessend werden die Buchungsdaten per [regulären Ausdrücken](https://de.wikipedia.org/wiki/Regulärer_Ausdruck) ausgelesen. Darum kann der Import schon mal schief gehen, z.B. wenn die Bank ihr Format ändert, oder neue Abrechnungsinformationen auftauchen. Nicht ohne Grund ist die Funktionalität als "experimentell" gekennzeichnet.

Aktuell werden folgende Banken und Buchungstypen unterstützt:

| Bank | Kauf | Verkauf | Dividende |
| ----- | ----- | -------- | ---------- |
| comdirect | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Commerzbank | | | :heavy_check_mark: |
| Consorsbank *1)* | :heavy_check_mark: | | :heavy_check_mark: |
| Deutsche Bank | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DAB Bank | :heavy_check_mark: | | :heavy_check_mark: |
| DKB | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark: |
| Flatex *2)* | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| ING-DiBa | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Onvista | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| S Broker | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

Anmerkungen:

1. Bei der Consorsbank werden für Dividendengutschriftfen zwei Buchugnen generiert: einmal die Dividende selber, und einmal die Steuerbuchung.
2. Bei Flatex werden für Verkaufsbuchungen momentan nur "Sammelabrechnungen" unterstützt.

## Und andere PDF Dokumente?

Andere Dokumente kann im Source Code hinzufügen. Wer sich daran versuchen möchte, schaut sich z.B. den [Importer für die Deutsche Bank](https://github.com/buchen/portfolio/blob/master/name.abuchen.portfolio/src/name/abuchen/portfolio/datatransfer/pdf/DeutscheBankPDFExctractor.java) an. Ansonsten kann ich - wenn Zeit und Muße vorhanden ist - auch Dokumente hinzufügen. Dazu braucht es den Text:
* Im Menü "Datei" -> "Importieren..." -> "Debug: Text aus PDF extrahieren..." den Text aus der PDF Datei generieren
* Gegebenenfalls private Informationen wie Namen, Anschrift oder genaue Buchungswerte ändern. Dabei aber unbedingt darauf achten, dass man keine neuen Zeilen, keine Zeilenümbrüche, oder Leerzeichen oder ähnliches einfügt.
* Neuen [Github Issue](https://github.com/buchen/portfolio/issues/new) mit dem Text anlegen