We created an account on TTN 

Username: HTWG-Konstanz-LoRaWAN
Password: X4>8g6m?

We created a test application called htwg-konstanz-testapp 

Then we added an Integration (HTTP-Integration) via the Integrations tab and registered a Device to our application
The (virtual) device we created is able to simulate up and downlinks. 

We then used a free online service that allows you to receive requests like GET, POST, PUT, etc. and we were able to see the messages sent from our device.

A message with payload "12 34" when received looks like this:

HEADERS
host: postb.in
connection: close
user-agent: http-ttn/2.6.0
content-type: application/json
accept-encoding: gzip
connect-time: 0
total-route-time: 0
content-length: 377

BODY
app_id: htwg-konstanz-testapp
dev_id: test123
hardware_serial: B827EBFFFE54D89B
port: 1
counter: 0
payload_raw: EjQ=
metadata: [object Object]
downlink_url: https://integrations.thethingsnetwork.org/ttn-eu/api/v2/down/htwg-konstanz-testapp/htwgkonstanz-testintegration?key=ttn-account-v2.d7Q2pGiB97SPJFjr_WphmoaZKctmJRE93MhC6T9rP-g

note that the raw payloed "EjQ=" is base64 encoded and the byte representation of that string is:
0001 0010 0011 0100  (="1 2 3 4" in decimal)


cloud anbindung über azure

---noch in arbeit---



evtl. nützliche links:
https://github.com/JeeWeetje/ttn-azure-workshop/blob/master/TheThingsNetwork.md
https://www.mbmltd.co.uk/connecting-ttn-azure-functions/
