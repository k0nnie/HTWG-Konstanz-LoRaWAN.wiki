## Aufgabe
Senden und Empfangen von Datenpaketen von einem zum anderen LoRa-Node.
### Warum?
Könnte als Repeater nützlich sein.

## Hardware
- 2 LoRa Shields mit Antennen
- 2 Arduinos
- USB-Kabel

## Software
[RadioHead Library Dokumentation](https://www.airspayce.com/mikem/arduino/RadioHead/)
Genauer dieser Driver: [RH_RF95](https://www.airspayce.com/mikem/arduino/RadioHead/classRH__RF95.html)  
- Für Semtech SX1276/77/78/79. Unterstützt Long Range (LoRa), FSK/GFSK/OOK (noch) nicht unterstützt
- Driver zum Senden und Empfangen von unadressierten, unsicheren/unzuverlässigen  Datenpaketen über einen LoRa-fähigen Radio-Transceiver (mehr Details [hier](https://www.airspayce.com/mikem/arduino/RadioHead/classRH__RF95.html#details)).

## Hinweise
- zur Installation [aktuelle Library-Version 1.87 als zip](http://www.airspayce.com/mikem/arduino/RadioHead/RadioHead-1.87.zip) downloaden und in arduino library Ordner verschieben (`/Arduino/libraries/`)
- evtl. Datei **RH_RF95.cpp** anpassen:
- richtige Frequenz angeben: **868.1** MHz (wird gesetzt mit `setFrequency(868.1)`, diesen Wert in der Datei anpassen)
- wenn man Beispiel-Sketches verwendet, für alle Server-Sketches `/Arduino/libraries/RadioHead-1.87/RadioHead/examples/rf95/rf95_server` die `led=9` auf anderen Pin umstellen z.B. 8 (9 ist RESET)
- beim LoRa Shield mit GPS den RESET Knopf **vor** dem Sketch-Upload drücken und **gedrückt halten** bis zum Ende des Uploads