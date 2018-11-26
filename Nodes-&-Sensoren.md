## Recherche

Welche Sensoren brauchen wir?
1. Lautstärkesensor
* [von Grove](https://www.reichelt.de/arduino-grove-lautstaerkesensor-grv-loudness-p191192.html?&trstct=pol_15)
* [Liste vieler Mikrophone](https://www.digikey.de/products/de/development-boards-kits-programmers/evaluation-and-demonstration-boards-and-kits/787?k=microphone&pkeyword=&sf=0&FV=ffe00313&quantity=&ColumnSort=0&page=1&pageSize=25)
2. WiFi Counter
* [Build a People Counter for $30 Using an ESP8266 and NodeMCU](https://ubidots.com/blog/build-a-people-counter-with-an-esp8266-nodemcu-and-ubidots/)

## Test mit einfachen Mikrofonen
[Sunfounder Arduino Lesson 24: Microphone Sensor & High-sensitive Voice Sensor](https://www.sunfounder.com/learn/sensor_kit_v1_for_Arduino/lesson-25-microphone-sensor-sensor-kit-v1-for-arduino.html)
* beide Mikrofone reagieren sehr unempfindlich auf verschiedene Lautstärken (auch nach Verstärken der Sensibilität)
* nur durch Anpusten konnte eine Reaktion abgelesen werden  
* das LoRa-Shield scheint das Signal zusätzlich abzuschwächen (evtl. weitere Stromquelle für Sensor nötig); könnte aber auch am billigen Mikrofon liegen

Fazit: wir brauchen empfindlichere Mikrofone

## Zu Bestellen
* Mikrofon-Sensoren
* evtl. Teile für Paxcounter
* Stromversorgung je Node (Batteriefach + Batterien?)
* unscheinbare Hülle, die die Empfindlichkeit des Mikrofon-Sensors nicht stört
