### Überblick

| Hardware | Vorteile | Nachteile |
|----------|----------|-----------|
| Raspberry Pi / Beagle Board | günstig: ca. 50 € | keine Downlink-Messages[¹] |
| Radio Frequency Transceiver| einfacher Aufbau | keine FSK Modulation[²] |
| Antenne | als Testsystem brauchbar | viel geringere Kapazität als Multi-Channel-Gateway |

### Anleitungen mit verschiedener Hardware
- [Single Channel LoRaWAN Gateway](https://github.com/hallard/single_chan_pkt_fwd)
- [A DIY low-cost LoRa gateway](http://cpham.perso.univ-pau.fr/LORA/RPIgateway.html)

### SCG im Einsatz
- als **Testsystem** durchaus brauchbar (Proof of concept, Node testing)
- TTN: "We do not recommend starting to set up gateways by setting up single-channel gateways. Single-channel gateways are **not LoRaWAN-compliant and only offer poor coverage**. For this reason, we have chosen to hide single-channel gateways from our gateway map."[³]  
- "Not officially supportes basically means that you **can't complain when it's not fully working**. However, our **backend can handle traffic from single channel gateways just fine**. How well it works depends mostly on the forwarder that you're running"[⁴]
- "(...) less than 2% of the capacity of a real gateway"[⁴]

### How to build - Discussion
[Teil 1](https://www.thethingsnetwork.org/forum/t/single-channel-gateway-part-1/798)  
[Teil 2](https://www.thethingsnetwork.org/forum/t/single-channel-gateway-part-2/5999)  
[Teil 3](https://www.thethingsnetwork.org/forum/t/single-channel-gateway-part-3/11546)  

[¹]: Downlink Support wird benötigt für OTAA und Adaptive Data Rate.  
[²]: https://de.wikipedia.org/wiki/Frequenzumtastung.  
[³]: https://www.thethingsnetwork.org/docs/gateways/start/single-channel.html.  
[⁴]: https://www.thethingsnetwork.org/forum/t/the-future-of-single-channel-gateways/6590.