# Anleitungen

[TTN Zürich (neuste Anleitung)](https://github.com/ttn-zh/ic880a-gateway/wiki)  
[Anleitung von Feb. 2018](http://craigmiles.co.uk/how-to-build-lorawan-gateway/)  
[Anleitung von Sep. 2017](https://frightanic.com/iot/build-a-lorawan-gateway-for-the-things-network/)  
[Videoanleitung von Jan. 2017](https://www.youtube.com/watch?v=ZFVA6cQyheY)  

[TTN gateway configuration](https://github.com/TheThingsNetwork/gateway-conf)  

[Verbindung zu eduroam](https://gist.github.com/chatchavan/3c58511e3d48f478b0c2)
* für Linux User:  
`sudo apt-get install screen`  
`screen /dev/ttyUSB0 115200`


# Aufbau
| Beschreibung | iC880a Pin | PRi Pin |
|----------|----------|-----------|
| Ground | 22 | 9 |
| 5V | 21 | 2 |
| NSS (grün) | 17 | 22 |
| MOSI (blau) | 16 | 23 |
| MISO (magenta) | 15 | 21 |
| SPI CLK (grau) | 14 | 19 |
| Reset (weiß) | 13 | 24 |

- Vorbereitung RPi: [DietPi](https://dietpi.com/) Installation

Gateway-EUI: B827EBFFFE43E985
![LoRa Gateway is connected!](https://i.imgur.com/Pb5jNdk.png)
# Nützliches
- [iC880A Datasheet](https://wireless-solutions.de/downloads/Radio-Modules/iC880A/iC880A_Datasheet_V1_0.pdf)
- [iC880A-SPI QuickStartGuide](https://wireless-solutions.de/downloads/Radio-Modules/iC880A/iC880A-SPI_QuickStartGuide.pdf)