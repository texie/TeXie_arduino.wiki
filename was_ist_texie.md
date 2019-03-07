# Was ist TeXie

Texie ist eine IoT-Plattform, über die sehr einfach mehrere Mikrocontroller, ESPs, Raspberry Pi's,
Beaglebones etc. untereinander Informationen austauschen können.

Hierfür verbinden sich die Geräte mit unseren Servern.
Sind sie Verbunden, so können sie Datensätze lesen und schreiben. Hierfür wird zu jedem Datenstrom
ein Stream-Name angegeben, unter dem die Datensätze organisiert sind.

Soll nun z.B. das Ergebnis einer Temperaturmessung eines ESPs auf einem Raspberry Pi angezeigt werden,
so schreibt der ESP die Daten in den Stream "esp/temperatur". Anschließend kann der Pi die aktuellen
Messwerte auslesen und weiter verarbeiten.

Mit dieser Basisfunktionalität können allerlei Projekte beschleunigt umgesetzt werden.
Darüber hinaus kann man sich den Zeitlichen Verlauf und die aktuellen Messwerte im
[Texie Borad](https://board.texie.io/) eingesehen werden. 