https://portal.bw-cloud.org/project/  
Über bw-cloud eine VM mit 2GB RAM, 1 CPU und 12GB Festplattenspeicher angelegt  
Zugang erfolgt über SSH, username:ubuntu (z.B. mit PuTTY)  


python3 receiver.py zum Ausführen der Serverdatei, um die Nachrichten der TTN devices zu empfangen  
screen um den Prozess im Hintergrund laufen zu lassen, unabhängig der SSH Session  
ps aux | grep receiver um Prozess Id zu finden 


http://192.52.33.75:8080/current