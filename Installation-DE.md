## Benötigte Bauteile:
1. Raspberry Pi
2. Soundkarte wie diese: USB 2.0 Headtset-Adapter (http://www.conrad.de/ce/de/product/872300)
3. SD-Karte 16GB Class 10 (Der Speicherbedarf richtet sich nach dem was ihr installiert. Soll nur DoorPi laufen oder auch noch andere Dinge? Mindestens sollten es jedoch 4GB sein. Class 10 beschreibt die Lese- und Schreibgeschwindigkeit, welche möglichst hoch sein sollte; http://www.conrad.de/ce/de/product/284241)
4. PiFace oder Relais für GPIO

## Installation der Software
### Installation des Betriebssystems Raspbian
1. Ladet euch die aktuelles Version von der Seite: [raspberrypi.org](http://downloads.raspberrypi.org/raspbian_latest)
2. Folgt den Installationsanweisungen unter: [raspberrypi.org image installation](http://www.raspberrypi.org/documentation/installation/installing-images/README.md)
3. Setzt die Karte in euren Pi ein und startet diesen.
4. Nun ist euer Pi soweit betriebsbereit. Zusätzliche Konfigurationsmöglichkeiten mittels raspi-config könnte ihr [HIER](http://raspberrycenter.de/handbuch/grundinstallation-raspi-config) nachlesen. (Falls ihr eine SD-Karte mit mehr als 4GB habt sollte ihr das Dateisystem vergrößern)

### Installation von DoorPi
1. Kopiert euch am besten die [DoorPI.sh](http://raspberrypi.roxxs.org/EPSPi/packs/DoorPI.sh) in euer Home-Verzeichnis unter /home/pi/..
2. Die Datei ausführbar machen mit `sudo chmod +x /home/pi/DoorPI.sh`
3. Jetzt führt ihr sie mittels `sudo ./home/pi/DoorPI.sh` aus.
4. Wartet ab bis die Installation beendet ist. Dies kann einige Zeit in Anspruch nehmen.
5. Nun könnt ihr die Konfigurationsdatei mittels `sudo nano /home/DoorPI/conf/doorpi.cfg` bearbeiten.