Crontab:
crontab -e

* * * * * cd /home/ubuntu/HTWG-LoRaWAN/Appserver && /bin/sh cronScript.sh

cronScript.sh:
Prüft, ob der receiver läuft, wenn nicht, dann wird er gestartet. Wird jede Minute durch Cron aufgerufen.

receiver.py:
-verbindet sich über mqtt zu der TTN Application
-hört durchgehend auf Nachrichten
-sobald eine Nachricht erhalten wird, wird evaluateData aufgerufen

evaluateData.py:
-lesen der aktuellen Daten
	-die Daten sind mit dem raw payload gespeichert
	-werden base64 decodiert und danach in hexadezimal umgewandelt, für einfachere berechnung
	-Datei mit allen Daten wird gelesen und die neuste Nachricht von jedem device zwischengespeichert
-lesen der letzen Daten. Also die der letzen Berechnung (dienen zur genaueren Berechnung beim aktuellen Stand)
-auswerten der Mikrofon Daten
	-jedes Mikrofon Device kann "beliebig" viele Bytes schicken. Jedes Byte repräsentiert eine Messung 00-FF (0-255)
	-wird der Durschnitt der einzelnen Daten innerhalb eines Devices berechnet
	-wird der Durschnitt der Devices berechnet
	-abhängig des berechneten Durchschnitts wird eine der 5 Stufen ausgewählt
-auswerten der Distanz Daten
	-die Distanz Sensor Daten werden abhängig vom Device Namen sortiert. Wenn also die richtige Bezeichnung gewählt ist, wieder dynamisch
	-jedes Distanz Device kann "beliebig" viele Bytes schicken, sollte aber vielfaches von 2 sein, da in links und rechts unterteilt, die erste Hälfte der Nachricht repäsentiert Links, die zweite Rechts.
	-jedes Byte (wieder 0-255) wird umgerechnet in 0 oder 1. Abhänging von > MIN_DISTANCE_TRIGGER
	-der Durchschnitt der einzelnen Distanz Sensoren wird berechnet
	-dieser Durschnitt jeder Sensoren wird in die Datei lastData gespeichtert
	-falls dieser Durchschnitt >= SENSOR_SENSITIVITY, dann wird dieser Sensor als belegt interpretiert
	-Algorithmus zur Berechnung der Warteschlange
		-Grundbestandteil: vom höchsten Sensor, die Warteschlange um 1 erhöhen solange keine 0 vorgekommen ist
		-die lastData wird verwendet, um eventuelle "Messfehler" zu umgehen
			-wenn die Anzahl der Daten >= >= SENSOR_SENSITIVITY um genau 1 kleiner ist als aktuell,
			 wird geprüft, ob eine Lücke "innerhalb" der Schlange entstanden ist und die Warteschlangenlänge
			 bleibt bei der vorherigen Größe
-berechnung wie voll die Mensa eigentlich ist
	-((leftQueue * WEIGHT_DISTANCE_LEFT + rightQueue * WEIGHT_DISTANCE_RIGHT + micData * WEIGHT_MIC_DATA) / (WEIGHT_DISTANCE_LEFT + WEIGHT_DISTANCE_RIGHT + WEIGHT_MIC_DATA))
	-dieses Ergebnis wird als Zahl zwischen 0 und 100 in der Datei currentData gespeichert.

-mehrere Werte, die initialiert werden, können und müssen beim Evaluieren der Sensoren angepasst werden:
	-MIC_0 - MIC_4: Microfon Bereiche
	-MIN_DISTANCE_TRIGGER: Distanz Sensor Trigger
	-SENSOR_SENSITIVITY: Wert, ab dem der Durchschnitt eines Distanz Sensor als belegt angesehen wird
	-WEIGHT_DISTANCE_LEFT: Gewichtung der Distanz Daten auf der linken Seite
	-WEIGHT_DISTANCE_RIGHT: Gewichtung der Distanz Daten auf der rechten Seite
	_WEIGHT_MIC_DATA: Gewichtung der Mikrofon Daten auf der linken Seite
-alle Mikrofon und Distanz-Devices werden automatisch erkannt, falls sie richtig benannt sind. Somit dynamische Berechnung möglich ohne weitere Code-Anpassungen

api_server.py:
	-hört auf Port 8080 und unter dem Pfade /current wird die main.html Datei augegeben
	-die html Datei werden Variablen eingefügt und aufgelöst (currentData)