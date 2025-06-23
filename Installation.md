_**🛠️ Installation der Waveshare Modbus TCP Integration**_

**_**Diese Anleitung führt dich Schritt für Schritt durch die Installation der Integration in Home Assistant.**_**



_**📁 1. Repository herunterladen**_

Lade das Projekt von GitHub herunter:

git clone https://github.com/BKifft68/Waveshare-Modbus-TCP-Home-Assistant.git

Alternativ kannst du auch einfach die ZIP herunterladen und entpacken.

_**📂 2. Dateien kopieren**_

Kopiere den Ordner "waveshare_relay" in dein Home Assistant-Verzeichnis unter:

/config/custom_components/

Pfad-Beispiel:

/config/custom_components/waveshare_relay/

Stelle sicher, dass die Datei- und Ordnerstruktur erhalten bleibt.

_**🔁 3. Home Assistant neu starten**_

Starte Home Assistant über die Benutzeroberfläche oder per SSH neu, damit die Integration erkannt wird.

_**⚙️ 4. Integration hinzufügen**_

Gehe in der Weboberfläche zu Einstellungen > Geräte & Dienste

Klicke auf Integration hinzufügen

Suche nach „Waveshare Modbus TCP“

Gib die IP-Adresse, den Port und – falls nötig – die Kanalanzahl deines Geräts ein

Fertig!

_**🧪 Hinweise**_

Jeder Relaiskanal erscheint als eigenes Gerät mit eigener Entität, sodass du diese einzelnen Kanäle flexibel in Räume und Automatisierungen einbinden kannst.

Die Integration verwendet DataUpdateCoordinator, um die Kommunikation zuverlässig und effizient zu gestalten.
***

***

***

***
