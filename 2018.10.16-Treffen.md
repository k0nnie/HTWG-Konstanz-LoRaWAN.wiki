## Gateway
### 1. Selbst bauen
- Lora Shield + Raspberry Pi + Arduino MEGA [Anleitung](https://www.instructables.com/id/Use-Lora-Shield-and-RPi-to-Build-a-LoRaWAN-Gateway/) - nur **Single Channel**!
- [LoRa Concentrator Board](https://shop.imst.de/wireless-modules/lora-products/8/ic880a-spi-lorawan-concentrator-868-mhz), BeagleBone oder Raspberry Pi [Anleitung](https://www.thethingsnetwork.org/docs/gateways/start/build.html), Kosten ca. 119€ + Steuer + 7,90€ Versand für Concentrator Board

### 2. Fertigen Gateway bestellen
- Lora Gateway, Kosten ca. 300€ (Lieferung aus UK)

### Zu beachten
- wenn außen installiert: Überspannungsschutz, outdoorsicher (wetterfest), diebstahlsicher
- evtl. bessere Antennen bestellen für höhere Reichweite

## Nodes
- jeweils Arduino + Lora Shield + Sensor(en)

## Netzwerk-Server
- wie nimmt man Verbindung auf (Go, Java, Node-RED, Node.js, Python: [APIs](https://www.thethingsnetwork.org/docs/applications/sdks.html))
- Packet Forwarder (TTN)
---
## Ideen für Sensoren
- Füllstand von Mülleimern (evtl. mit Lautsprecher)
- Ampel / Verkehr (Vibrationssensor, Feinstaub, Lautstärke, Luftqualität insges.)
- Feuchtigkeitsmessung von Pflanzen im Raum (Bodenfeuchtigkeitssensor)
- Mensa Menschendichte (Lautstärke)

## Sonstige Überlegungen
- ApplicationServer benötigt (Daten verarbeiten und darstellen)
- Web-API für andere Entwickler
- Lastenheft (Requirements)
- limitierte Paketgröße beachten (Application package size = 51 – 222 Bytes; möglichst klein halten)
- Stromversorgung (bestehende Stromquelle, Solar, Batterien)
- Single Channel ausreichend? --> ansonsten zusätzliche Hardware nötig (Gateway, Concentrator Board + RasPi)

## ToDo
- [x] git Repo erstellen → HTWG-Konstanz-LoRaWAN 
- [x] Wiki erstellen im Repo
- [ ] bei TTN [registrieren](https://account.thethingsnetwork.org/register)
- [ ] je nach Gateway benötigte Hardware bestellen (was, wo, wieviel)
- [ ] Stadtwerke kontaktieren je nach Sensorstandort

## Nützliche Links
- [TTN Status Page](https://status.thethings.network)