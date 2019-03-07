# Erste Schritte mit TeXie

## 1 Voraussetzungen

### 1.1 Library installieren

Für die Nutzung von Texie kannst du die von uns bereitgestellte Library verwenden.
Die Python-Library findest du in einem separaten
[Repository](https://github.com/texie/TeXie_python), falls du dich dafür
interessierst.

#### 1.1.1 Arduino IDE

Die Library kann einfach über den Library-Manager installiert und später
aktualisiert werden:

Werkzeuge → Bibliothek Manager → Suche: "texie" → TeXie arduino Client → Install

#### 1.1.2 PlatformIO

Unter PlatformIO ist die Installation ebenfalls sehr einfach über die Library
Verwaltung möglich:

PIO Home → Libraries → Suche: "texie" → TeXieClient → Install

### 1.2 Hardware

Aktuell wird für die Nutzung von Texie ein ESP8266 empfohlen.

Andere Mikrocontroller, die eine Verbindung zum Internet aufbauen
können, sollten ebenfalls funktionieren. Da dies aber nicht getestet
ist, kann es sein, dass aus verschiedenen Gründen keine Verbindung zu
texie hergestellt werden kann.

# 2 Erster Scatch

Für unseren ersten Scatch soll alle 10 Sekunden ein Datensatz gespeichert werden.

## 2.1 Speichern von Daten

Mit Texie können Daten in Streams gespeichert werden, damit diese einerseits im Dashboard eingesehen
werden können und andererseits anderen Controllern zum Auslesen bereit stehen.

### 2.1.1 Beispiel-Code

```cpp
#include "TeXie_arduino.h"
#include "Arduino.h"

TeXie texie;
int ticks = 0;

void print_texie_read_data(dataset d)
{
	Serial.println("Got read value: "+d.stream+" ("+d.type+") "+d.value);
}

void setup()
{
	Serial.begin(115200);
	texie = TeXie("demo", "demo");
	texie.addAP("ssid1", "pass1");
	texie.set_read_callback(&print_texie_read_data);
}

void loop()
{
	ticks++;
	texie.run();
	if (ticks >= 100)
	{
		ticks = 0;
		Serial.print("Texie-Status: ");
		Serial.println(texie.status());
		if(texie.status() == "ready")
		{
			texie.write("test", 1);
		}
	}
	delay(100);
}
```

### 2.1.2 Erläuterung

Zuerst muss die Library mit `#include "TeXie_arduino.h"`eingebunden werden.

Anschließend wir der TeXie-Client mit `TeXie texie;` definiert.

Damit wir alle 10 Sekunden Datensätze schreiben können, müssen wir wissen, wann 10 Sekunden vorbei sind.
Für eine einfache Implementierung nutzen wir einen simplen Zähler: `int ticks = 0;`.
In der `loop` verwenden wir eine konstante Verzögerung von `100ms` und können so in etwa bestimmen,
wann 10 Sekunden vorbei sind.

Im `setup` werde einige Dinge definiert:

0. Mit `texie = TeXie("<username>", "<apikey>");` verbindet man sich mit seinem Account.
0. Mit `texie.addAP("ssid1", "pass1");` wird dem ESP mitgeteilt, mit welchem WLAN er sich verbinden soll.
Es können mehrere WLAN-Netze angegeben werden, indem die Funktion mehrfach aufgerufen wird. Ist der
Controller bereits mit dem Internet verbunden, so kann dieser Schritt übersprungen werden.
0. Mit `texie.set_read_callback(&print_texie_read_data);` definieren wir, dass, wenn Daten
empfangen wurden, diese an die Funktion Namens `print_texie_read_data` übergeben werden.

In der `loop` schreiben wir anschließend alle 10 Sekunden einen Datensatz:

0. Zuerst zählen wir in jedem Durchlauf `ticks` um eins hoch. Pro Tick vergehen ca. `100ms`.
0. Anschließend rufen wir `texie.run();` auf. Die Funktion stellt die Kommunikation mit der Cloud sicher.
`texie.run();` muss in jedem Programm regelmäßig aufgerufen werden, da sonst keine Daten geschrieben oder
gelesen werden.
0. Mit `if (ticks >= 100)` prüfen wir, ob `100*100ms = 10s` seit dem letzten Schreibvorgang vergangen sind.
   0. Ist dies der Fall, so setzen wir mit `ticks=0;` den Zähler zurück.
   0. Mit `texie.status()`wird der aktuelle Verbindungsstatus ausgelesen. Ist dieser `"ready"`, 
   so sind wir mit der Cloud verbunden und haben uns mit unserem Account eingeloggt.
   In diesem Zustand können Daten gelesen und geschrieben werden.
   0. Mit `texie.write("<stream-name>", <value>);` wir der Datensatz `<value>` in den Stream
   `"<stream-name>"` gespeichert.


## 2.2 Lesen von Daten

Mit Texie können von anderen Controllern geschriebene Daten wieder ausgelesen werden.

### 2.2.1 Beispiel-Code

```cpp
#include "TeXie_arduino.h"
#include "Arduino.h"

TeXie texie;
int ticks = 0;

void print_texie_read_data(dataset d)
{
	Serial.println("Got read value: "+d.stream+" ("+d.type+") "+d.value);
}

void setup()
{
	Serial.begin(115200);
	texie = TeXie("demo", "demo");
	texie.addAP("ssid1", "pass1");
	texie.set_read_callback(&print_texie_read_data);
}

void loop()
{
	ticks++;
	texie.run();
	if (ticks >= 100)
	{
		ticks = 0;
		Serial.print("Texie-Status: ");
		Serial.println(texie.status());
		if(texie.status() == "ready")
		{
			texie.read("test");
		}
	}
	delay(100);
}
```

### 2.2.2 Erläuterung

Der Code ist sehr ähnlich dem des Schreibens von Daten. Die Basis und das `setup` stimmen überein.
Lediglich die Zeile, in der die Daten geschrieben wurde, hat sich geändert. Aus
`texie.write("<stream-name>", <value>);` wird `texie.read("<stream-name>");`.
Hat man diese Zeile Code ausgeführt, so wird eine Lesenfrage an die Server von Texie geschickt.
Wenn die Antwort zurück gekommen ist, so wird die definierte Callback-Funktion (hier `print_texie_read_data`)
mit dem Datensatz als Parameter aufgerufen.
Der Datensatz ist ein `struct` und hat folgendes Format:

```cpp
struct dataset
{
	String stream;
	char type;
	String value;
};
```

- stream: Name des Streams
- type: Datentyp des gelesenen Wertes, `"I"` für integer, `"F"` für float
- value: Aktueller Werte des Datenstroms als String

## 2.3 Nächste Schritte

Hiervon ausgehend kann man viele interessante Dinge mit Texie tun. Zum einen können
selbstverständlich in einem Programm verschiedene Datenströme verwendet werden und Daten gelesen sowie
geschrieben werden.
Des weiteren kann man Sensordaten in Texie speichern und sich nach einiger Zeit den Verlauf anschauen.