# Waveshare Modbus TCP Integration für Home Assistant

Diese Home Assistant-Integration ermöglicht die direkte Anbindung von **Modbus-TCP-fähigen Waveshare-Geräten**.

## 🧠 Was kann diese Integration?

- **Erkennung & Ansteuerung von Waveshare-Hardware** über Modbus TCP
- Jeder einzelne Relaiskanal wird als **eigenständiges Gerät mit separater Entität** dargestellt
- Dadurch ist eine **individuelle Raumzuordnung und Automatisierung pro Kanal** möglich
- Live-Aktualisierung der Gerätestatus über DataUpdateCoordinator, damit Home Assistant jederzeit den aktuellen Zustand der Relais kennt, auch wenn es extern geschaltet wurde.
- Einrichtung komplett über die Benutzeroberfläche (Config Flow)
- Unterstützung für mehrere Geräte gleichzeitig
- Zuverlässige Kommunikation durch integrierten **DataUpdateCoordinator**


![image](https://github.com/user-attachments/assets/138ccc5b-7559-4654-ae0a-d5c00552161e)
