## Recherche

Welche Sensoren brauchen wir?
#### 1. Lautstärkesensor
* [von Grove](https://www.reichelt.de/arduino-grove-lautstaerkesensor-grv-loudness-p191192.html?&trstct=pol_15)
* [Liste vieler Mikrophone](https://www.digikey.de/products/de/development-boards-kits-programmers/evaluation-and-demonstration-boards-and-kits/787?k=microphone&pkeyword=&sf=0&FV=ffe00313&quantity=&ColumnSort=0&page=1&pageSize=25)
* [Electret Microphone Amplifier - MAX9814 with Auto Gain Control](https://www.adafruit.com/product/1713)

#### 2. WiFi Counter
* [TTN Diskussion zum Paxcounter](https://www.thethingsnetwork.org/forum/t/wifi-ble-paxcounter-project-with-esp32-boards/13175)
* [Github Repo zum ESP32-Paxcounter](https://github.com/cyberman54/ESP32-Paxcounter)
* People counter mit Bewegungssensor: [Build a People Counter for $30 Using an ESP8266 and NodeMCU](https://ubidots.com/blog/build-a-people-counter-with-an-esp8266-nodemcu-and-ubidots/)

Bestandteile:
* [ESP32 Überblick](https://www.espressif.com/en/products/hardware/esp32/overview), [Datenblatt](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
* TTN Diskussion zu [The ESP32 microcontroller and SX127x / RFM9x LoRa transceivers](https://www.thethingsnetwork.org/forum/t/big-esp32-sx127x-topic-part-2/11973) => scheinbar alles Lösungen mit kleinem Display, das wir nicht brauchen

#### 3. Ultraschallsensor HC-SR04
* Ultraschallsensoren auf der Treppe der Mensa anbringen (2 mal 4 Sensoren messen Abstände)

## Test mit einfachen Mikrofonen
[Sunfounder Arduino Lesson 24: Microphone Sensor & High-sensitive Voice Sensor](https://www.sunfounder.com/learn/sensor_kit_v1_for_Arduino/lesson-25-microphone-sensor-sensor-kit-v1-for-arduino.html)  
[KY-038 Microphone sound sensor module](http://sensorkit.en.joy-it.net/index.php?title=KY-038_Microphone_sound_sensor_module)
* beide Mikrofone reagieren sehr unempfindlich auf verschiedene Lautstärken (auch nach Verstärken der Sensibilität)
* nur durch Anpusten konnte eine Reaktion abgelesen werden  
* das LoRa-Shield scheint das Signal zusätzlich abzuschwächen (evtl. weitere Stromquelle für Sensor nötig); könnte aber auch am billigen Mikrofon liegen

Fazit: Wir brauchen empfindlichere Mikrofone.

## Test mit Ultraschallsensor
* [Sketch zu HC-SR04](https://funduino.de/nr-10-entfernung-messen)  

Fazit: Ultraschallsensor funktioniert u.A. nach zuverlässiger als das Mikrofon, aber die Standorte und Ausrichtungen müssen klug gewählt werden.

## Bestandsaufnahme
* 2 Dragino LoRa Shield v95
* 2 Dragino LoRa/GPS Shield v95
* 3 Arduino Uno
* 1 Arduino Mega
* 4 USB-Kabel (1 x Steven, 1 x Konstanze, 2 x HTWG)
* 2 Power Banks

## Zu Bestellen
* Mikrofon-Sensoren und/oder Ultraschall-Sensoren (Anzahl?)
* evtl. Teile für Paxcounter
* Stromversorgung für 2 Nodes
* unscheinbare Hülle, die die Empfindlichkeit des Mikrofon-Sensors nicht stört


## Umsetzung
* evtl. Frequenzen für Channels selbst definieren wegen verschiedenen duty cycles

## Fehlersuche
Nur eines der GPS-Shields konnte erfolgreich Daten an das Gateway schicken. Dies funktioniert mit unserem HTWG-Gateway wie auch mit einem TTN-Gateway mit Standort in Winterthur. Alle anderen Shields konnten sich weder mit dem TTN verbinden, noch Daten an die Gateways schicken. Getestet wurden mehrere Test-Sketches der [Arduino LMIC](https://github.com/matthijskooijman/arduino-lmic) sowie von uns selbst modifizierte Arduino-Dateien.  
Über die Arduino [RadioHead Library](https://www.airspayce.com/mikem/arduino/RadioHead/) konnten wir die LoRa-Technologie der Dragino Shields erfolgreich testen.  
Die Funktionstüchtigkeit des Gateways konnten wir zum einen durch das eine funktionierende GPS-Shield sowie auch durch die Verwendung von [tcpdump](http://www.tcpdump.org/) bestätigen.