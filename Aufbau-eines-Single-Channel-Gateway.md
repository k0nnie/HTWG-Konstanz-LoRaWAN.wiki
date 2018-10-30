## Hardware
- 2 Lora Shields
- Raspberry Pi 2 (mit Raspbian)
- Arduino MEGA 2560
- USB-Kabel
- Antennen (868MHz)
- Netzwerkkarte
- Dupont Lines


### Quelle
[Use Lora Shield and RPi to Build a LoRaWAN Gateway](https://www.instructables.com/id/Use-Lora-Shield-and-RPi-to-Build-a-LoRaWAN-Gateway/)

### Dokumentation
[LMIC Library für Arduino (älter)](https://github.com/matthijskooijman/arduino-lmic/blob/master/doc/LMiC-v1.5.pdf)  
[LMIC Library für Arduino (neuer)](https://github.com/mcci-catena/arduino-lmic)

### Nützliche Links
[Lora Shield Intro von Dragino](http://wiki.dragino.com/index.php?title=Lora_Shield#INTRODUCTION)


### Code-Beispiel
https://github.com/mcci-catena/arduino-lmic/blob/master/examples/ttn-abp/ttn-abp.ino


## Erste Schritte

- Arduino IDE öffnen, LMIC Library installieren (Es gibt 2 zur Auswahl. Diese sieht aktueller aus: https://github.com/mcci-catena/arduino-lmic)
- [Library-Konfigurationen beachten!](https://github.com/mcci-catena/arduino-lmic#configuration)
- Board per USB an Rechner anschließen
- in der IDE richtiges Arduino Board auswählen
- Port auswählen (Port ausgegraut? USB neu einstecken könnte helfen)
- Test Sketch öffnen, «Überprüfen» und «Hochladen»
- Seriellen Monitor öffnen
- wenn TTN Gateway verfügbar ist: TTN Webseite öffnen und anmelden, device uplink verfolgen (dazu müssen eine App und ein Device registriert werden und die jeweiligen Keys in den Sketch kopiert werden)