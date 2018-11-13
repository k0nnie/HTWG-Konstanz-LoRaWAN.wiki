# Anleitungen

[TTN Zürich (neuste Anleitung)](https://github.com/ttn-zh/ic880a-gateway/wiki)  
[Anleitung von Feb. 2018](http://craigmiles.co.uk/how-to-build-lorawan-gateway/)  
[Anleitung von Sep. 2017](https://frightanic.com/iot/build-a-lorawan-gateway-for-the-things-network/)  
[Videoanleitung von Jan. 2017](https://www.youtube.com/watch?v=ZFVA6cQyheY)  

[TTN gateway configuration](https://github.com/TheThingsNetwork/gateway-conf)  

# Aufbau
| Beschreibung | iC880a Pin | PRi Pin |
|----------|----------|-----------|
| Ground | iC880a 22 | RPi 9 |
| 5V | iC880a 21 | RPi 2 |
| NSS (grün) | iC880a 17 | RPi 22 |
| MOSI (blau) | iC880a 16 | RPi 23 |
| MISO (magenta) | iC880a 15 | RPi 21 |
| SPI CLK (grau) | iC880a 14 | RPi 19 |
| Reset (weiß) | iC880a 13 | RPi 24 |

# Nützliches
- [iC880A Datasheet](https://wireless-solutions.de/downloads/Radio-Modules/iC880A/iC880A_Datasheet_V1_0.pdf)
- [iC880A-SPI QuickStartGuide](https://wireless-solutions.de/downloads/Radio-Modules/iC880A/iC880A-SPI_QuickStartGuide.pdf)