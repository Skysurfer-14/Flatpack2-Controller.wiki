## Programmierung des Flatpack2-Controllers ohne Entwicklungsumgebung
### Programmiertool AVRDUDESS
[AVRDUDESS Download](https://github.com/ZakKemble/AVRDUDESS/releases/latest/)
### USB zu seriell Konverter
Die Verbindung zum Controller-Board wird mit einem USB zu seriell Konverter hergestellt, z.B. [usb-zu-ttl-uart-modul-cp2102](https://www.roboter-bausatz.de/p/usb-zu-ttl-uart-modul-cp2102). Der Controller wird wie folgt mit dem Konverter verbunden. Die Stromversorgung erfolgt durch den Konverter, der Controller sollte dabei vom Flatpack2 getrennt werden.
| Konverter | Controller |
|-----------|------------|
| GND       | GND        |
| +5V       | +5V        |
| TXD *     | RXD        |
| RXD *     | TXD        |
| DTR       | DTR        |

*) Bei manchen Konvertern, z.B. auch beim oben genannten, sind die Bezeichnungen vertauscht. In dem Fall muss also TXD mit TXD und RXD mit RXD verbunden werden. 
### Programmierung
Unter **Presets** wird **Arduino Nano (ATmega328P)** ausgewählt. Weiterhin wird die Datei **Firmware.hex** benötigt (unter Actions / Artefacts zu finden) und unter **Flash** ausgewählt. Der **COM-Port** muss noch evtl. an die tatsächlichen Gegebenheiten angepasst werden. Die Programmierung wird mit **Program!** gestartet.

![bc2151a4becc8bf411794237d93485e2](https://github.com/user-attachments/assets/03884b99-7f7a-4fca-b025-d6a7a4adf4bb)
# Charger
Da die Strombegrenzung des Flatpack2 nicht geeignet ist, um eine Ladestrombegrenzung beim Laden eines Akkus zu realisieren, wurde die Controllersoftware für diesen Zweck angepasst. [Sourcecode](https://github.com/Skysurfer-14/Flatpack2-Controller/blob/main/src/main_charger.cpp)  
Nach dem Start ohne angeschlossenen Akku kann die Ladeschlussspannung und der Ladestrom eingestellt werden. Diese Parameter werden nichtflüchtig im Controller gespeichert. Der Ladevorgang startet nach Anschluss des Akkus an das Flatpack2. Alternativ kann der Akku auch schon vor dem Einschalten des Flatpack2 angeschlossen werden.

![vlcsnap-2024-09-24-18h49m22s411](https://github.com/user-attachments/assets/1726ba7f-c56f-43ca-ab03-f357e97ed818)
