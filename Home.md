## Programmierung des Flatpack2-Controllers ohne Entwicklungsumgebung
### Programmiertool AVRDUDESS
[AVRDUDESS Download](https://github.com/ZakKemble/AVRDUDESS/releases/latest/)
### USB zu seriell Konverter
Die Verbindung zum Controller-Board wird mit einem USB zu seriell Konverter hergestellt, z.B. [usb-zu-ttl-uart-modul-cp2102](https://www.roboter-bausatz.de/p/usb-zu-ttl-uart-modul-cp2102). Der Controller wird wie folgt mit dem Konverter verbunden. Die Stromversorgung erfolgt durch den Konverter, der Controller sollte dabei vom Flatpack2 getrennt werden.
| Konverter | Controller |
|-----------|------------|
| GND       | GND        |
| +5V       | +5V        |
| TXD       | RXD        |
| RXD       | TXD        |
| DTR       | DTR        |
### Programmierung
Unter **Presets** wird **Arduino Nano (ATmega328P)** ausgewählt. Weiterhin wird die Datei **Firmware.hex** benötigt und unter **Flash** ausgewählt. Der **COM-Port** muss noch evtl. an die tatsächlichen Gegebenheiten angepasst werden. Die Programmierung wird mit **Program!** gestartet.

![bc2151a4becc8bf411794237d93485e2](https://github.com/user-attachments/assets/03884b99-7f7a-4fca-b025-d6a7a4adf4bb)
