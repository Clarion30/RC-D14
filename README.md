# RC-D14 – Alte D14, neue Technik

**Graupner D14 / MC-15 Umbau · ESP32-S3 · ESP-NOW · 2,4 GHz · RC-Schiffsmodellbau**

[English project overview](#english-project-overview)

Eine alte Graupner D14 muss nicht in der Ecke verstauben. Warum also nicht die gute alte Fernsteuerung behalten und ihr ein neues Innenleben spendieren?

Genau daraus ist RC-D14 entstanden: ein selbst gebautes 2,4-GHz-Funksystem für den Schiffsmodellbau. Sender, Empfänger, Platinen, Software und passende 3D-Druckteile entstehen Stück für Stück auf der Werkbank.

![Umgebaute Graupner D14 mit OLED, Schaltern und Potis](bilder/d14-sender.webp)

## Die D14

Das Gehäuse und das vertraute Bediengefühl bleiben. Innen arbeitet ein ESP32-S3, und die Verbindung zum Boot läuft über ESP-NOW. Ein kleines OLED zeigt unter anderem die Bootsauswahl, Gasstellung, Akkuspannung und den Verbindungsstatus an.

- Eigene Senderplatine
- Knüppel, zusätzliche Potis und Schalter
- Modellauswahl und Einstellungen über ein Webinterface
- 1S-Akku, USB-C-Ladeanschluss mit Status-LEDs
- Selbst konstruierte Halter, Blenden und Abdeckungen aus dem 3D-Drucker

![Innenleben des D14-Prototyps](bilder/d14-innen.webp)

![USB-C-Ladeanschluss am Sender](bilder/d14-laden.webp)

So sah ein früherer Platinenentwurf aus (TX V07.1). Mittlerweile ist die Überarbeitung V07.2E entstanden.

![Senderplatine TX V07.1 – Vorder- und Rückseite](bilder/sender-layout-v07-1.webp)

## Der LR3-Empfänger

Zum Sender gehört natürlich auch der passende Empfänger. Beim Schiffsmodellbau reichen ein paar Servokanäle oft nicht aus: Beleuchtung, Pumpen, Radar, Sound und viele andere Sonderfunktionen möchten ebenfalls geschaltet werden.

Der bisherige Aufbau hat zwölf Servokanäle und zusätzliche Schaltfunktionen. Der neue LR3 W2 R2 ist für 16 Proportionalkanäle und 24 Schaltausgänge ausgelegt. Als Controller kommt ein XIAO ESP32-S3 zum Einsatz. Bei der neuen Hardware geht es auch darum, die Stromversorgung und die Anschlüsse für die vielen Verbraucher übersichtlich auf einer Platine unterzubringen.

![Früherer LR3-Prototyp auf der Werkbank](bilder/lr3-prototyp.webp)

### Der neue LR3 als 3D-Ansicht

![LR3 W2 R2 – Vorderseite](bilder/lr3-r2-vorderseite.webp)

![LR3 W2 R2 – Rückseite](bilder/lr3-r2-rueckseite.webp)

Die neue Platine ist eine Weiterentwicklung. Die gezeigten 3D-Ansichten sind der Entwurf, keine Fotos einer bereits fertig getesteten Platine.

## Was aus dem 3D-Drucker kommt

Nicht alles lässt sich mit einer Platine lösen. Für den Umbau entstehen auch die kleinen mechanischen Teile selbst: Akkuhalter, Displayrahmen, Schalter- und Potiblenden, USB-C-Halter und eine neue Abdeckung für die alte Quarzöffnung.

| Akkuhalter | USB-C-Blende |
| --- | --- |
| ![Gedruckter Akkuhalter mit Akku](bilder/d14-akkuhalter.webp) | ![Konstruktionsansicht USB-C-Blende](bilder/usb-c-blende.webp) |

![Konstruktionsansichten der Quarzabdeckung](bilder/quarzabdeckung.webp)

### OLED-Display: die Einbauteile

Damit das 1,54-Zoll-OLED auch ordentlich im alten Sendergehäuse sitzt, haben wir eine eigene Displayblende mit Hülse und einen Innenrahmen zum Befestigen konstruiert. Die kleine Plexiglasscheibe schützt das Display. Die Teile sind für den 3D-Druck ausgelegt; die Passform für D14 und MC-15 wird am jeweiligen Gehäuse geprüft.

![OLED-Displayhalter: Außenblende B29 mit Hülse links und ASA3-Innenrahmen Nr. 2 rechts – direkt aus unseren STL-Modellen gerendert](bilder/oled-einbauteile-3d.webp)

*Links die Außenblende mit Hülse, rechts der Innenrahmen mit Befestigungslöchern.*

![B29 OLED-Displayrahmen für Graupner MC-15 und D14, Vorder- und Rückseite](bilder/oled-blende-b29.webp)

![Konstruktionsskizze einer Plexiglasauflage und des Innenrahmens für das B29-Displayfenster](bilder/oled-plexiglas-aufbau.webp)

*Die Plexiglasauflage zeigt einen Entwicklungsstand mit 2-mm-Scheibe.*

## Stand des Projekts

Die ersten Sender und Empfänger wurden bereits aufgebaut und auf der Werkbank ausprobiert. Die überarbeiteten Platinen sind der nächste Schritt. Ausgiebige Tests der neuen Hardware, insbesondere Stromversorgung, Funkverbindung und Verhalten bei Funkverlust, stehen noch an.

Hier soll man einfach sehen können, wie das Projekt wächst – vom ersten Entwurf über die Platine bis zum fertigen Einbau. Es ist ein Hobbyprojekt, kein fertiges Kaufprodukt.

Viel Spaß beim Stöbern!


---

## English project overview

**RC-D14** is a DIY 2.4 GHz radio control transmitter and receiver project for RC model boats and functional scale ship models. We are converting a vintage Graupner D14 transmitter with our own ESP32-S3 electronics, ESP-NOW wireless communication, an OLED display, USB-C battery charging, model selection and a web configuration interface.

The LR3 receiver is designed for servo control and auxiliary switching functions such as model lighting, pumps and sound. The new LR3 W2 R2 design uses a Seeed Studio XIAO ESP32-S3 and is intended for 16 proportional channels and 24 switch outputs. It has not yet completed full hardware testing.

The project also includes custom 3D-printed OLED display mounts, front bezels, inner brackets, battery holders and other enclosure accessories for the Graupner D14 and MC-15 conversion. The pictures above show real workshop prototypes alongside our original CAD and PCB design previews.

This is a hobby project in development, not a finished commercial RC system. At this stage the repository contains project documentation and pictures.
