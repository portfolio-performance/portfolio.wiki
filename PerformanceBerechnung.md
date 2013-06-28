Eine kurze Zusammenfassung, was meiner Meinung nach Performance-Relevante Operationen sind und was nicht.

Hauptsächlich, um die Implementierung von #92 etwas "strukturierter" zu machen.

__Konto__

Operation | Perf-Relevant | Anzahl oder Kurs | Bemerkung
----------|:-------------:|:----------------:|----------
DEPOSIT | Nein | A | Kommt immer "von extern"
REMOVAL | Nein | A | Kommt immer "von extern"
TRANSFER_IN | Nein | A | Wenn das Gegenkonto mitbetrachtet wird (d.h. im gewählten Unterportfolio enthalten ist), dann "canceln" sich die beiden Operation eh raus - ansonsten sieht das "Performance-mäßig" so aus wie ein Deposit (Anzahl erhöht sich)
TRANSFER_OUT | Nein | A | Siehe TRANSFER_IN, nur eben evtl. REMOVAL
INTEREST | Ja | K | Zinsen sind wahrscheinlich zwar selten, aber wenn dann Performance-relevant
FEES | Ja | K | Gebühren sollten IMHO die Performance senken - wer das nicht will, darf sie bei der Erfassung weglassen
DIVIDENDS | Ja | K | 
TAXES | Ja/Nein | A/K | Hier gibt es wahrscheinlich "Diskussionsbedarf" - bzw. die Notwendigkeit einer Option - will man Brutto- oder Netto-Performance. Im Sinne einer besseren Vergleichbarkeit mit klassischen Bankanlagenwürde ich hier _erst einmal_ sagen: NICHT Performance-Relevant (denn bei klassischen Zinsen wird auch der Zins VOR KASt angegeben). Kann man später immer noch ändern / konfigurierbar machen.
*TAX_REFUND* | Ja/Nein | A/K | siehe TAXES. TAX_REFUND gibt es noch nicht, aber im Sinne einer "Symmetrie" macht das durchaus Sinn, das einzuführen (inzwischen habe ich auch die Issue dazu gefunden #41 )
BUY | Nein | - | das ist erstmal gegen die Intuition. Aber der Kauf eines Wertpapiers ohne Gebühren hat erstmal weder Auswirkungen auf Anzahl noch auf Kurs des virtuellen Wertpapiers. Ich muß allerdings noch einmal schauen, ob die Gebühren beim Buy als separate Transaktion verzeichnet werden oder nicht - je nachdem muß man den Buy trotzdem beachten
SELL | Nein | - | siehe BUY - evtl. trotzdem zu beachten wegen Gebühren!

__Depot__

Operation | Perf-Relevant | Anzahl oder Kurs | Bemerkung
----------|:-------------:|:----------------:|----------
BUY | Nein | - | siehe Konto/Buy - evtl. zu beachten wegen Gebühren - ABER entweder beim Depot ODER beim Gegenkonto - auf keinen Fall 2x :-)
SELL | Nein | - | siehe Konto/Sell und Depot/Buy
TRANSFER_IN | Nein | A | hmm, das ist schwierig, aber ich denke, das sollte so behandelt werden, wie ein Geldtransfer in/out. Entweder ist das Gegendepot im betrachteten Portfolio mit dabei - dann canceln sich die beiden Operationen oder es erhöht/verringert sich die "Einlage" im einen Depot um den beim Transfer angegebenen Preis. In diesem Fall könnte eine Performance-Differenz entstehen, wenn der Preis des Transfers != Anzahl*historischer Tageskurs des entsprechenden Wertpapiers ist - das sollte man im Auge behalten
TRANSFER_OUT | Nein | A | siehe TRANSFER_IN
DELIVERY_INBOUND | Nein | A | ein DELIVERY_INBOUND ist das Äquivalent zu "DEPOSIT + BUY" und sollte IMHO auch so abgehandelt werden ... d.h. zuerst erhöht sich die Anzahl (wegen des Deposits), danach wird u.U. der Kurs leicht gesenkt (falls Gebühren)
DELIVERY_OUTBOUND | Nein | A | siehe DELIVERY_INBOUND - das ist ein "SELL + REMOVAL"

So, damit habe ich mal einen Überblick, was unter welchen Umständen passieren muß.
Da die Transaktions per Default nur einen Tag haben (keine Stunde) denke ich, daß ich pro Tag folgendermaßen vorgehe:

1. Anzahl + Kurs Vortag holen - falls am Anfang: K "willkürlich" 1 (= 100% :-) ) , Anzahl entsprechend aus dem Portfolio-Wert bestimmen
2. mit dem Kurs vom Vortag alle Transaktionen abhandeln, die NICHT Performance-Relevant sind (sprich, nur Auswirkungen auf die Anzahl des virtuellen Wertpapiers haben)
3. dann aufgrund des Portfolio-Wertes (Kontostand + Wertpapierwerte) den neuen Kurs berechnen: Portfoliowert / neue Anzahl (bekannt) = neuer Kurs
4. die Werte speichern ... neuer Kurs = neue akkumulierte Performance; neuer Kurs - alter Kurs = delta-Performance

2 + 3 könnte man auch umgekehrt machen, aber irgendwie finde ich es so "intuitiver" - außerdem hat man dann auch bei einem Kauf eines Fonds den durch den Ausgabeausschlag verursachten Performance-Verlust gleich mit drin - und nicht erst am nächsten Tag.
Theoretisch könnte man natürlich auch 2+3 "durcheinander" machen, je nachdem wie die Transaktionen kommen (wäre sogar eigentlich der "richtige" Weg), aber wenn die Transaktionen eh innerhalb des Tages nicht geordnet sind, ist das IMHO Quatsch.

Falls mir jemand zeigt, daß die Reihenfolge der Durchführung SIGNIFIKANTE Auswirkungen auf die Performance-Berechnung hat, kann man das immer noch umstricken - im Moment glaube ich das eher nicht.