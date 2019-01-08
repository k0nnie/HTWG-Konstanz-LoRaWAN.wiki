### Semtech [LoRa Transceivers](https://www.semtech.com/products/wireless-rf/lora-transceivers)

| Nummer | Beschreibung | Library | Eigenschaften | Datasheets |
|----------|----------|-----------|-----------|-----------|
| SX1261 | Long Range Low Power LoRa® RF Transceiver +15dBm, global frequency coverage |  | Programmable bit rate up to 62.5 kbps LoRa and 300 kbps FSK | [SX1261-SX1262 Product Datasheet](https://www.semtech.com/uploads/documents/DS_SX1261-2_V1.1.pdf) |
| SX1262 | Long Range Low Power LoRa® Transceiver +22dBm, global frequency coverage | | | [SX1261-SX1262 Product Datasheet](https://www.semtech.com/uploads/documents/DS_SX1261-2_V1.1.pdf) |
| SX1268 | Long Range Low Power LoRa® Transceiver +22dBm, China frequency bands | -- | falscher Frequenzbereich (150 MHz bis 960 MHz) | -- |
| SX1272 | Long Range, Low Power RF Transceiver 860-1000MHz with LoRa® Technology | [Arduino LMIC](https://github.com/matthijskooijman/arduino-lmic) | | [SX1272 Datasheet](https://www.semtech.com/uploads/documents/sx1272.pdf) |
| SX1276 | 137MHz to 1020MHz Long Range Low Power Transceiver |  [Arduino LMIC](https://github.com/matthijskooijman/arduino-lmic) | | [SX1276-7-8-9 Datasheet](https://www.semtech.com/uploads/documents/DS_SX1276-7-8-9_W_APP_V5.pdf) |
| SX1278 | 137MHz to 525MHz Long Range Low Power Transceiver | -- | falscher Frequenzbereich| -- |

### Microchip [LoRa Technology](https://www.microchip.com/design-centers/wireless-connectivity/low-power-wide-area-networks/lora-technology)
| Nummer | Beschreibung | Library | Eigenschaften | Datasheets |
|----------|----------|-----------|-----------|-----------|
| RN2483 | fully-certified 433/868 MHz module based on wireless LoRa® technology, embedded LoRaWAN™ Class A protocol | [TTN Arduino Device Lib](https://github.com/TheThingsNetwork/arduino-device-lib) | On-board LoRaWAN™ Class A protocol stack, ASCII command interface over UART, Device Firmware Upgrade (DFU) over UART | [RN2483 LoRa Technology Transceiver Module Data Sheet](http://ww1.microchip.com/downloads/en/DeviceDoc/50002346C.pdf) |
| RN2903 | -- | [TTN Arduino Device Lib](https://github.com/TheThingsNetwork/arduino-device-lib) | falscher Frequenzbereich (915+) | -- |

### RF Solutions [LoRa](https://www.rfsolutions.co.uk/radio-modules-c10/lora-c239)
| Nummer | Beschreibung | Library | Eigenschaften | Datasheets |
|----------|----------|-----------|-----------|-----------|
| RFM92W-868S2 | RF TXRX MODULE ISM<1GHZ | [Arduino LMIC](https://github.com/matthijskooijman/arduino-lmic) | Verkauf eingestellt | |
| RFM95W-868S2 | RF TXRX MODULE ISM<1GHZ | [Arduino LMIC](https://github.com/matthijskooijman/arduino-lmic) | | [Datasheet RFM95, 96, 97, 98W](https://www.rfsolutions.co.uk/downloads/1463993415RFM95_96_97_98W.pdf) |

## Umsetzung
### EBYTE E32-868T20D  
Dieses Modul besitzt einen Semtech SX1276 LoRa Transceiver.
Leider können wir dieses Modul nicht verwenden, da es nicht LoRaWAN / TTN fähig ist ([Diskussion im TTN Forum](https://www.thethingsnetwork.org/forum/t/dragino-problems-and-solutions-topic-part-2/19143/45)).  
* [Manual](http://www.ebyte.com/en/downpdf.aspx?id=132)