_**🖥️ Setup in VirCom Schritt für Schritt**_

_**Requirements:**_ Verkabeltes Waveshare TCP Gerät, VirCom Software (https://files.waveshare.com/upload/4/42/VirCom_en.rar)

Im folgenden Screenshot siehst du die wichtigen Felder, die für den Betrieb des Waveshare PoE ETH 16CH Modbus TCP Relaismoduls angepasst werden müssen. 

_****📘 Part 1: Geräte Einstellungen (Device Settings)****_


Work Mode: ➤ TCP Server auswählen – nur so kann Home Assistant dein Gerät als Server ansprechen.

Local Port: ➤ Setze auf 502 – das ist der offizielle Standardport für Modbus TCP-Kommunikation.

Transfer Protocol: ➤ Stelle sicher, dass hier Modbus_TCP Protocol eingestellt ist – andernfalls kann Home Assistant nicht mit dem Gerät kommunizieren.

IP Mode: ➤ Wähle Static, um eine feste IP-Adresse zu vergeben (empfohlen für stabile Verbindungen).

IP Address / Subnet Mask / Gateway: ➤ Trage gültige Werte aus deinem Netzwerk ein, z. B. 192.168.0.160, 255.255.255.0, 192.168.0.1.

Multi-TCP Connection: ➤ Aktiviere diese Option, damit mehrere Clients (z. B. Home Assistant + Diagnose-Tools) gleichzeitig auf das Gerät zugreifen können.

Dest-IP: ➤ Stelle sicher, dass die dest.ip in der VirCom-Konfiguration auf die IP-Adresse deines Home Assistant Geräts gesetzt ist – nur so kann die Kommunikation korrekt erfolgen.

Modify Setting + Restart Dev: ➤ Klicke auf „Modify Setting“, um die Änderungen zu speichern, und danach auf „Restart Dev“, um das Gerät neu zu starten.



![Screenshot 2025-06-23](https://github.com/user-attachments/assets/0a212233-2b09-44ec-a74c-8a9147d9fc44)



_**📘 Part 2: Erweiterte Einstellungen (Advanced Settings)**_
>

Modbuds-Gateway-Type: ➤ Stelle sicher, dass der Modbus-Gateway-Type in VirCom auf Simple Modbus TCP to RTU gesetzt ist – nur so ist die Kommunikation mit dem Gerät zuverlässig möglich.

Timeout / Heartbeat / Connect Retry (optional): ➤ Diese Werte können zur Optimierung verwendet werden – für den Basisbetrieb sind sie aber nicht zwingend erforderlich.

Other Settings (nur falls sichtbar): ➤ Optionen wie Send parameter every 5 min oder Restart on disconnect kannst du aktivieren, um Verbindungsabbrüche zu überbrücken.

Wenn alle Einstellungen richtig konfiguriert sind auf "Modify Setting" klicken das Fenster erneut öffnen und auf "Restart Dev" klicken, fertig jetzt sollte das Waveshare Board in Home Assistant erkannt werden.

![penisdsi](https://github.com/user-attachments/assets/82988c8a-bdd4-4522-8634-e4ea910c12b7)
