# Buchungen aus PDF Dokumente importieren

Historische Buchungen können aus PDF Dokumenten importiert werden. Typischerweise sind das die Dokumente, die man im Postfach seines Brokers herunterladen kann.

Die PDF Datei wird zunächst in reinen Text umgewandelt. Anschliessend werden die Buchungsdaten per [regulären Ausdrücken](https://de.wikipedia.org/wiki/Regulärer_Ausdruck) ausgelesen. Darum kann der Import schon mal schief gehen, z.B. wenn die Bank ihr Format ändert, oder neue Abrechnungsinformationen auftauchen. Nicht ohne Grund ist die Funktionalität als "experimentell" gekennzeichnet.

Aktuell werden folgende Banken und Buchungstypen unterstützt:

| Bank | Kauf | Verkauf | Dividende |
| ----- | ----- | -------- | ---------- |
| comdirect | :heavy_check_mark: | | :heavy_check_mark: |
| Commerzbank | | | :heavy_check_mark: |
| Consorsbank *1)* | :heavy_check_mark: | | :heavy_check_mark: |
| Deutsche Bank | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DAB Bank | :heavy_check_mark: | | :heavy_check_mark: |
| Flatex *2)* | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

Anmerkungen:
1. Bei der Consorsbank werden für Dividendengutschriftfen zwei Buchugnen generiert: einmal die Dividende selber, und einmal die Steuerbuchung.
2. Bei Flatex werden für Kauf- und Verkaufsbuchungen momentan nur "Sammelabrechnungen" unterstützt.

## PDF Dokumente unterstüzten

Um neue PDF Dokumente zu unterstüzten:
* Im Menü "Datei" -> "Importieren..." -> "Debug: Text aus PDF extrahieren..." den Text aus der PDF Datei generieren
* Gegebenenfalls private Informationen wie Namen, Anschrift oder genaue Buchungswerte ändern. Dabei aber unbedingt darauf achten, dass man keine neuen Zeilen, keine Zeilenümbrüche, oder Leerzeichen oder ähnliches einfügt.
* Neuen [Githbu Issue](https://github.com/buchen/portfolio/issues/new) öffnen mit dem Text anlegen
