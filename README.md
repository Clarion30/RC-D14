# RC-D14 – Alte D14, neue Technik

**Graupner D14, D4-8 und MC-15 umbauen · 2,4-GHz-Fernsteuerung · ESP32-S3 · ESP-NOW · LR3-Empfänger · Schiffsmodellbau**

Eine alte Graupner D14 muss nicht in der Ecke verstauben. Warum also nicht die gute alte Fernsteuerung behalten und ihr ein neues Innenleben spendieren?

Genau daraus ist RC-D14 entstanden: ein selbst gebautes 2,4-GHz-Funksystem für den Schiffsmodellbau. Sender, Empfänger, Platinen, Software und passende 3D-Druckteile entstehen Stück für Stück auf der Werkbank.

GitHub nutze ich in erster Linie als mein eigenes Projekttagebuch. Hier halte ich fest, was ich gebaut und ausprobiert habe, damit ich später nichts vergesse. Wer sich ebenfalls für den Umbau interessiert, kann hier gerne mitlesen.

![Umgebaute Graupner D14 mit OLED, Schaltern und Potis](bilder/d14-sender.webp)

Unsere Senderplatine passt auch in die Graupner D4-8. Damit ist der Umbau nicht nur auf die D14 und MC-15 beschränkt.

## Was der Sender kann

Bis zu 32 Boote mit eigenen Einstellungen speichern, Servos und Sonderfunktionen steuern sowie Kanäle, Mischer, Schalter, Ebenen, Abläufe und Akkuwarnungen bequem im Webportal einstellen. Das neue System ist für 16 Proportionalkanäle und 24 Schaltfunktionen ausgelegt.

## Ein kleiner Blick ins Webportal

Über das eigene Webportal lassen sich die Boote und Sender verwalten. Hier ein kurzer Blick auf die Hauptreiter des Senders und die Startseite des Empfängers, mit Beispieldaten aus früheren Softwareständen.

**Hauptreiter im Sender-Webportal**

![Hauptreiter des D14-Webportals: Kanäle, Schalter, Akkus, Mischer, Ebenen, Ausgänge, Abläufe und Anzeige](bilder/webportal-hauptreiter.webp)

**Startseite des Empfängers**

<img src="bilder/webportal-empfaenger.webp" alt="Startseite des LR3-Empfängerportals" width="390">

## Die D14 – Umbau der Graupner-Fernsteuerung

Das Gehäuse und das vertraute Bediengefühl bleiben. Innen arbeitet ein ESP32-S3, und die Verbindung zum Boot läuft über ESP-NOW. Ein kleines OLED zeigt unter anderem die Bootsauswahl, Gasstellung, Akkuspannung und den Verbindungsstatus an.

- Eigene Senderplatine
- Knüppel, zusätzliche Potis und Schalter
- Modellauswahl und Einstellungen über ein Webinterface
- 1S-Akku, USB-C-Ladeanschluss mit Status-LEDs
- Selbst konstruierte Halter, Blenden und Abdeckungen aus dem 3D-Drucker

![Innenleben der Graupner D14 mit eigener Senderplatine, OLED und Akkuhalter](bilder/d14-innen.webp)

*So sieht der Umbau im Sendergehäuse aus.*

| Hauptschalterplatine | USB-C-Ladeanschluss mit Status-LEDs |
| --- | --- |
| ![TX V06.2 Hauptschalterplatine im D14-Gehäuse](bilder/d14-hauptschalter.webp) | ![USB-C-Ladebuchse und rote sowie grüne LED](bilder/d14-laden.webp) |
| ![Hauptschalterplatine beim Einbau](bilder/d14-hauptschalter-einbau.webp) | ![USB-C-Ladebuchse mit eingebauter Blende und Status-LEDs](bilder/d14-usb-c-blende-eingebaut.webp) |

### Senderplatine TX V07.2E – aktueller Entwicklungsstand

Die aktuelle Senderplatine ist die TX V07.2E. Die folgenden Bilder dokumentieren die früheren Versionen.

**TX V06.2 – bisheriger Aufbau**

| Vorderseite | Rückseite |
| --- | --- |
| ![Senderplatine Graupner D14 TX V06.2 mit Steckverbindern](bilder/tx-v06-2-vorderseite.webp) | ![Rückseite der Senderplatine TX V06.2](bilder/tx-v06-2-rueckseite.webp) |

**TX V07.1 – früherer Platinenentwurf**

![Senderplatine TX V07.1 – Vorder- und Rückseite](bilder/sender-layout-v07-1.webp)

## Der LR3-Empfänger – Servos und Schaltfunktionen

Zum Sender gehört natürlich auch der passende Empfänger. Beim Schiffsmodellbau reichen ein paar Servokanäle oft nicht aus: Beleuchtung, Pumpen, Radar, Sound und viele andere Sonderfunktionen möchten ebenfalls geschaltet werden.

Der bisherige Aufbau hat zwölf Servokanäle und zusätzliche Schaltfunktionen. Der neue LR3 W2 R2 ist für 16 Proportionalkanäle und 24 Schaltausgänge ausgelegt. Als Controller kommt ein XIAO ESP32-S3 zum Einsatz. Bei der neuen Hardware geht es auch darum, die Stromversorgung und die Anschlüsse für die vielen Verbraucher übersichtlich auf einer Platine unterzubringen.

### Bisheriger Empfänger RX V07.3

Mit zwölf Servokanälen, Nautic-Anschluss und 16 Schaltfunktionen bietet der bisherige Empfänger bereits viele Möglichkeiten für Funktionsmodelle.

| Vorderseite | Rückseite |
| --- | --- |
| ![Empfänger RX V07.3 mit ESP32-S3 und Servoanschlüssen](bilder/lr3-prototyp.webp) | ![Rückseite RX V07.3 mit Anschlüssen für 16 Relais](bilder/rx-v07-3-rueckseite.webp) |

![Bisherige Senderplatine TX V06.2 und Empfänger RX V07.3 nebeneinander](bilder/sender-empfaenger-prototyp.webp)

### Auch das alte Nautic-Modul läuft

Das ältere Nautic-Schaltmodul mit Atmel ATmega8 funktioniert an unserem bisherigen Empfänger. Das habe ich bereits ausprobiert – vorhandene Nautic-Module dieses Typs lassen sich also weiterverwenden.

| Nautic-Modul mit ATmega8 | Test am Empfänger |
| --- | --- |
| ![Älteres Nautic-Schaltmodul mit Atmel ATmega8](bilder/nautic-atmega8.webp) | ![Nautic-Modul im Testaufbau mit dem RC-D14-Empfänger](bilder/nautic-empfaenger-test.webp) |

### Der neue LR3 als 3D-Ansicht

![LR3 W2 R2 – Vorderseite](bilder/lr3-r2-vorderseite.webp)

![LR3 W2 R2 – Rückseite](bilder/lr3-r2-rueckseite.webp)

Die neue Platine ist eine Weiterentwicklung. Die gezeigten 3D-Ansichten sind der Entwurf, keine Fotos einer bereits fertig getesteten Platine.

## Was aus dem 3D-Drucker kommt

Nicht alles lässt sich mit einer Platine lösen. Für den Umbau entstehen auch die kleinen mechanischen Teile selbst: Akkuhalter, Displayrahmen, Schalter- und Potiblenden, USB-C-Halter und eine neue Abdeckung für die alte Quarzöffnung.

| Akkuhalter | USB-C-Blende |
| --- | --- |
| ![Gedruckter Akkuhalter mit Akku](bilder/d14-akkuhalter.webp) | ![Konstruktionsansicht USB-C-Blende](bilder/usb-c-blende.webp) |

### Quarzabdeckung

![3D-Ansicht der Quarzabdeckung](bilder/quarzabdeckung.webp)

### OLED-Display: die Einbauteile

Damit das 1,54-Zoll-OLED auch ordentlich im alten Sendergehäuse sitzt, haben wir eine eigene Displayblende mit Hülse und einen Innenrahmen zum Befestigen konstruiert. Die kleine Plexiglasscheibe schützt das Display. Die Teile sind für den 3D-Druck ausgelegt; die Passform für D14 und MC-15 wird am jeweiligen Gehäuse geprüft.

![Eingebautes OLED der Graupner D14 mit Bootsauswahl](bilder/d14-oled-menue.webp)

*Die Bootsauswahl auf dem fertigen Display (früherer Softwarestand mit LR2).*

![OLED-Displayhalter: Außenblende B29 mit Hülse links und ASA3-Innenrahmen Nr. 2 rechts – direkt aus unseren STL-Modellen gerendert](bilder/oled-einbauteile-3d.webp)

*Links die Außenblende mit Hülse, rechts der Innenrahmen mit Befestigungslöchern.*

![B29 OLED-Displayrahmen für Graupner MC-15 und D14, Vorder- und Rückseite](bilder/oled-blende-b29.webp)

![Konstruktionsskizze einer Plexiglasauflage und des Innenrahmens für das B29-Displayfenster](bilder/oled-plexiglas-aufbau.webp)

*Die Plexiglasauflage zeigt einen Entwicklungsstand mit 2-mm-Scheibe.*

## Stand des Projekts

Die ersten Sender und Empfänger wurden bereits aufgebaut und auf der Werkbank ausprobiert. Die überarbeiteten Platinen sind der nächste Schritt. Ausgiebige Tests der neuen Hardware, insbesondere Stromversorgung, Funkverbindung und Verhalten bei Funkverlust, stehen noch an.

Hier soll man einfach sehen können, wie das Projekt wächst – vom ersten Entwurf über die Platine bis zum fertigen Einbau. Es ist ein Hobbyprojekt, kein fertiges Kaufprodukt.

Viel Spaß beim Stöbern!
