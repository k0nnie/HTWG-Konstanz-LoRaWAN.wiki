### Hardware
- Raspberry Pi / Beagle Board
- Radio frequency transceiver
- Antenne
- günstig: Kosten ca. 50€
- einfach aufzubauen
- kein downlink: downlink support is required for OTAA and for using Adaptive Data Rate
- keine FSK Modulation[¹]

### SCG im Einsatz
- als **Testsystem** durchaus brauchbar
- TTN: "We do not recommend starting to set up gateways by setting up single-channel gateways. Single-channel gateways are **not LoRaWAN-compliant and only offer poor coverage**. For this reason, we have chosen to hide single-channel gateways from our gateway map."[²]  
- "Not officially supportes basically means that you **can't complain when it's not fully working**. However, our **backend can handle traffic from single channel gateways just fine**. How well it works depends mostly on the forwarder that you're running"[³]
- "(...) less than 2% of the capacity of a real gateway"[³]


[¹]: https://de.wikipedia.org/wiki/Frequenzumtastung.  
[²]: https://www.thethingsnetwork.org/docs/gateways/start/single-channel.html.  
[³]: https://www.thethingsnetwork.org/forum/t/the-future-of-single-channel-gateways/6590.