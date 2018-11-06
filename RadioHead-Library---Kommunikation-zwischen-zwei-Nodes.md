## Aufgabe
Senden und Empfangen von Datenpaketen über LoRaWAN mithilfe von zwei LoRa-Nodes.
### Warum?
- Einrichtung eines Repeaters
- Testen der Funktionsfähigkeit der Shields
- Testen von Reichweiten

## Hardware
- 2 LoRa Shields mit Antennen
- 2 Arduinos
- USB-Kabel

## Software
Die [RadioHead Library](https://www.airspayce.com/mikem/arduino/RadioHead/) bietet Low-Level-Zugriff auf eine Reihe von verschiedenen Paketfunkgeräten und anderen paketierten Nachrichtentransporten.  
Für unsere Dragino-Shields passt dieser Driver: [RH_RF95](https://www.airspayce.com/mikem/arduino/RadioHead/classRH__RF95.html)  
- Für Semtech SX1276/77/78/79. Unterstützt Long Range (LoRa), FSK/GFSK/OOK (noch) nicht unterstützt
- Driver zum Senden und Empfangen von unadressierten, **unverschlüsselten** und ggf. **unvollständigen** Datenpaketen über einen LoRa-fähigen Radio-Transceiver (mehr Details [hier](https://www.airspayce.com/mikem/arduino/RadioHead/classRH__RF95.html#details)).

## Hinweise
- alle Funktionen [hier](https://www.airspayce.com/mikem/arduino/RadioHead/classRH__RF95.html)
- zur Installation [aktuelle Library-Version 1.87 als zip](http://www.airspayce.com/mikem/arduino/RadioHead/RadioHead-1.87.zip) downloaden, entpacken und ersten Unterordner _RadioHead_ in arduino library Ordner verschieben (`/Arduino/libraries/`)
- in Datei **RH_RF95.cpp** richtige Frequenz angeben: **868.1** MHz (wird gesetzt mit `setFrequency(868.1)`, diesen Wert anpassen)
- für den Server-Sketch (unverschlüsselt und ohne ACKs) aus den Beispielen `/Arduino/libraries/RadioHead-1.87/RadioHead/examples/rf95/rf95_server/rf95_server.pde` die `led=9` auf anderen Pin umstellen z.B. 8 (9 ist RESET)
- beim LoRa Shield mit GPS den RESET Knopf **vor** dem Sketch-Upload drücken und **gedrückt halten** bis zum Ende des Uploads ([warum?](http://wiki.dragino.com/index.php?title=Lora/GPS_Shield#I_can.27t_upload_sketch_to_Arduino.2C_shows_.22stk500_not_in_sync.22))
- für die verschlüsselten Beispiele: in Datei `RadioHead.h` diese Zeile einkommentieren: `#define RH_ENABLE_ENCRYPTION_MODULE` und die Crypto-Bibliothek aus dieser [ArduinoLibs Cryptographic Library](http://rweather.github.io/arduinolibs/index.html) installieren  

## Beispiele (alle erfolgreich getestet)
- [Client](https://www.airspayce.com/mikem/arduino/RadioHead/rf95_client_8pde-example.html) und [Server](https://www.airspayce.com/mikem/arduino/RadioHead/rf95_server_8pde-example.html) unverschlüsselt
- [Client](https://www.airspayce.com/mikem/arduino/RadioHead/rf95_encrypted_client_8pde-example.html) und [Server](https://www.airspayce.com/mikem/arduino/RadioHead/rf95_encrypted_server_8pde-example.html) verschlüsselt
- [Client](https://www.airspayce.com/mikem/arduino/RadioHead/rf95_reliable_datagram_client_8pde-example.html) und [Server](https://www.airspayce.com/mikem/arduino/RadioHead/rf95_reliable_datagram_server_8pde-example.html) auf Vollständigkeit geprüft (ACKs)