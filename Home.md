# Citizen Science

Dies ist eine Ideen/Hardware Sammlung für Citizen Science Projekte in den OK Labs.
Anmerkung: Bitte unter die Themen die gewünschte Hardware packen (im Idealfall mit Bestelllink) bitte immer Lab und Namen dranschreiben. Danke!

## Fahrrad:
- Radzählanlage für Nordbahntrasse (Wuppertal)
- Radtählanlage (Karlsruhe)

## Wasserqualität:
- Wasserdaten kombiniert mit Tests (Karlsruhe)
(Wasserkits) bestellen

## Allgem. Sensoren:

### Chemnitz (OK Lab Chemnitz)

Entwickelt werden sollen Sensorknoten mit verschiedenen Sensoren zur Erfassung von Lufttemperatur, Luftfeuchtigkeit, Luftdruck, Lautstärke, Licht, Luftqualität, Windgeschwindigkeit, Windrichtung und Niederschlagsmenge. Momentan ist geplant zwei verschiedene Ausbaustufen von Sensorknoten zu entwickeln. Zum einen Sensorknoten die alle oder fast alle Werte erfassen und nur vereinzelt an zentralen Stellen aufgestellt werden sollen. Zum anderen Knoten mit weniger Sensoren, von denen dann möglichst viele über das Stadtgebiet verteilt werden können.

Vereinzelt werden bereits Wetter-/Sensorstationen im Stadtgebiet von privaten Personen betrieben. Momentan sind wir dabei die Betreiber zu kontaktieren und hoffen so schon einen Grundbestand an Messdaten zu erhalten.

Für die Datenübertragung soll das in der Stadt vorhandene W-LAN des Freifunk Projektes verwendet werden. Um jedoch auch größere Entfernungen(>200m) überbrücken zu können soll mit den günstigen RFM69-Modulen (868MHz) experimentiert werden.

**Ziele**

* Erstellen von Heatmaps
  * In welchen Gebieten ist der Lärmpegel wann wie hoch
* Wie verändert sich die Temperatur, Windrichtung und Windgeschwindigkeit in der Stadt
  * Rückschlüsse auf Bebauung, Geographie, Pflanzen, Flüsse, Seen, ...
* In welchem Stadtteil fällt wie viel Niederschlag
  * Lassen sich Vorhersagen treffen

**ToDos/Fragen**

* Aufbauen der Ladeschaltung
  * Messen der Solarzellen, unter welchen Lichtbedingungen fließt wie viel Strom
  * Stimmen Theorie und Praxis?
  * Wie lange Reicht der Strom?
* Aufbau Sensorknoten
  * Testen der Stromsparfunktionen des Mikrocontrollers
  * Wie wirkt sich der Takt auf den Stromverbrauch aus
* Sensoren
  * Auslesen der Daten
  * Wie viel Strom brauchen die Sensoren
  * Gibt es Energiesparfunktionen
* Datenübertragung
  * Welche Entfernung lässt sich überbrücken?
  * Wie viel Strom wird benötigt?
  * Wie lange dauert die Übertragung?
* Umwelt
  * Wie verhalten sich die Schaltung/die Akkus im Winter alternativ im Tiefkühlschrank? ;-)
  * Wie kann die Schaltung vor dem Wetter geschützt werden?


**Hinweis:** Die Bauteile für die Stromversorgung und den Node/Mikrocontroller sind so ausgelegt, dass 4 Basisknoten mit minimaler Beschaltung aufgebaut werden können.

**Solar/Stromversorgung**

* [x] 10x 1N 4148 :: Planar Epitaxial Schaltdiode, DO35, 100V, 0,15A
  * 0.02€ http://www.reichelt.de/1N-4148/3/index.html?ARTICLE=1730
* [ ] 4x Seeed Studio 0.5W Solar Panel
  * 2,50 http://www.exp-tech.de/seeed-studio-0-5w-solar-panel
* [x] 2x 8 Stück Ni-MH-Akkus
  * 11,49€ http://www.amazon.de/AmazonBasics-Vorgeladene-Ni-MH-Akkus-typisch-800%C2%A0mAh/dp/B00CWNMXQW
* [x] 4x HALTER 4XUM4-QDK
  * ca. 0.40€ http://www.reichelt.de/Batteriehalter-fuer-Micro-Lady/HALTER-4XUM4-QDK/3/index.html?ARTICLE=57126
* [x] 4x CLIP 9V
  * ca. 0.25€ http://www.reichelt.de/Batterieclip-fuer-9V/CLIP-9V/3/index.html?ARTICLE=6665

**Node/Mikrocontroller + Datenübertragung**

* [x] 4x LP 2950 ACZ3,3
  * ca. 0.33€ http://www.reichelt.de/LP-2950-ACZ3-3/3/index.html?ARTICLE=122756
* [x] 2x MCP 1702-3302
  * ca. 0.52€ http://www.reichelt.de/MCP-1702-3302/3/index.html?ARTICLE=90114
* [x] 2x ESP8266 ESP-01
  * 4.99€ https://www.it-wns.de/themes/kategorie/detail.php?artikelid=1123&source=2
  * 5.99€ https://www.ex-store.de/Funk-Netzwerk-Bluetooth/ESP8266/ESP8266-ESP-01-Version-1-WIFI-Wlan2Serial::220.html
* [ ] 4x RFM69CW 868MHz
  * ca. 4.60€ http://www.pollin.de/shop/dt/Njk2OTgxOTk-/Bausaetze_Module/Module/Funkmodul_HOPERF_RFM69CW_868_MHz_TX_RX.html
* [x] 4x STECKBOARD 1K2V
  * ca. 2,95 http://www.reichelt.de/STECKBOARD-1K2V/3/index.html?ARTICLE=67678
* [x] 4x ATMEGA 328P-PU
  * 2,65€ http://www.reichelt.de/ATMEGA-328P-PU/3/index.html?ARTICLE=119685
* [x] 4x 4,0000-HC49U-S
  * 0.13€ http://www.reichelt.de/Quarze/4-0000-HC49U-S/3/index.html?ARTICLE=32837
* [x] 4x 8,0000-HC49U-S
  * 0.15€ http://www.reichelt.de/Quarze/8-0000-HC49U-S/3/index.html?ARTICLE=32845
* [x] 8x KERKO 22P
  * 0,05€ http://www.reichelt.de/Scheiben/KERKO-22P/3/index.html?ARTICLE=9281
* [x] 4x KERKO 47N
  * 0,07€ http://www.reichelt.de/Scheiben/KERKO-47N/3/index.html?ARTICLE=9296
* [x] 20x KERKO 100N
  * 0,07€ http://www.reichelt.de/Scheiben/KERKO-100N/3/index.html?ARTICLE=9265
* [x] 20x METALL 4,70K
  * 0,049€ http://www.reichelt.de/1-4W-1-1-00-k-Ohm-9-76-k-Ohm/METALL-4-70K/3/index.html?ARTICLE=11784
* [x] 20x METALL 10,0K
  * 0,049€ http://www.reichelt.de/1-4W-1-10-0-k-Ohm-95-3-k-Ohm/METALL-10-0K/3/index.html?ARTICLE=11449
* [x] 4x RAD 10/35
  * 0,04€ http://www.reichelt.de/Elkos-radial-85-C/RAD-10-35/3/index.html?ARTICLE=23716

**Sensoren**

* [x] 1x Adafruit TSL2561 digitaler Lichtsensor
  * 5,76€ http://www.exp-tech.de/adafruit-tsl2561-digitaler-lichtsensor
* [x] 1x DS 18B20 :: Digital Thermometer
  * 1,65€ http://www.reichelt.de/DS-18B20/3/index.html?ARTICLE=58169
* [x] 1x DHT22
  * watterott: ca. 11€ http://www.watterott.com/de/DHT22-temperature-humidity-sensor-extras
  * ebay: ca. 5-6€
  * amazon: 7,99€ http://www.amazon.de/SparkFun-SEN-10167-Feuchte-und-Temperatur-Sensor-DHT22/dp/B005A9KJ4I
* [x] 1x BMP180 Breakout
  * exp-tech: 11,25€ http://www.exp-tech.de/sensoren/barometer/sparkfun-barometric-pressure-sensor-bmp180-breakout-barometer-drucksensor
  * ebay(deutschand): 6,39€ http://www.ebay.de/itm/GY-68-BMP180-BOSCH-Temperature-Pressure-Sensor-Modules-SE01005-/271548668052
* [x] 1x Adafruit INA219
  * exp-tech: 10,95€ http://www.exp-tech.de/sensoren/strom-spannung/adafruit-ina219-high-side-dc-current-sensor-breakout-26v-3-2a-max
* [x] 1x LDR Fotowiderstand
  * exp-tech: 1,50€ http://www.exp-tech.de/sensoren/licht/ldr-fotowiderstand

Für die ersten Tests nicht unbedingt notwendig.

* [ ] 1x Weather Meters
  * ca. 75€ http://www.watterott.com/de/Wetter-Messeinheit
* [x] 2x MEBP 6-4S :: Modular-Einbaubuchse 6/4, schwarz
  * 0.25€ http://www.reichelt.de/MEBP-6-4S/3/index.html?ARTICLE=146058
* [ ] 1x NodeMCU http://www.nodemcu.com/index_en.html


## Feinstaub:
_Sensoren im selbstbau für Feinstaubmessungen_ 
### Köln
Im Rahmen von Stoppt den Gürtel (http://deinefreunde.koeln/verkehr/niehler-guertel/) ist die Überlegung eine mobile Messstation entlang der jetzigen Strecke und an einem Abschnitt, der jetzt schon als Strasse genutzt wird zu bauen, um die Messwerte vergleichen zu können. Da es mit den Stromanschlüssen an der Strasse eng ist, sollte man Solarmodule nutzen: 
 - 2X (http://www.exp-tech.de/adafruit-usb-dc-solar-lithium-ion-polymer-charger-v2)
 - 2x (http://www.reichelt.de/NTC-10K-0-2/3/index.html?&ACTION=3&LA=446&ARTICLE=151255&artnr=NTC+10K+0%2C2&SEARCH=10K+NTC+thermistor)
 - 2x (http://www.exp-tech.de/seeed-studio-2w-solar-panel-81x181)
 - 2x (http://www.exp-tech.de/lipo-akku-4400mah)
 - 1X (http://www.exp-tech.de/electronic-brick-acs712-stromsensor)
 - 4x (http://www.exp-tech.de/jst-ph-akku-verlaengerungskabel-500mm)
 - 2x (http://www.exp-tech.de/adafruit-switched-jst-ph-2-pin-smt-right-angle-breakout-board)
 - 2x (http://www.flikto.de/products/pololu-5v-step-up-step-down-voltage-regulator-s10v4f5)
 - 1x (http://www.ebay.de/itm/5xMicro-USB-A-Female-Breakout-Board-Modul-5V-Power-2-54mm-Header-Rot-/181743129715?pt=LH_DefaultDomain_77&hash=item2a50bc1473)

Das Board:
 - 2x (http://www.ebay.de/itm/MT7681-serial-Port-WIFI-module-MTK-mediatek-Wireless-Module-with-antenna-/191378277899?pt=LH_DefaultDomain_77&hash=item2c8f08c60b)

Die Station sollte haben:
 - 2x Feinstaub (http://www.exp-tech.de/seeed-studio-grove-dust-sensor) dafür brauch man aber noch die richtige Spannung: (http://www.exp-tech.de/sparkfun-ncp1402-5v-step-up-breakout-prt-10968)
 - Temperatur/Luftfeuchtigkeit 2x (http://www.ebay.de/itm/DHT21-AM2301-Digital-Temperature-Humidity-Sensor-SHT11-SHT15-For-Arduino-UNO-R3-/251757454966?pt=LH_DefaultDomain_77&hash=item3a9de9e676)
 - 2x Mikrophon/Lautstärkemessung (http://www.exp-tech.de/adafruit-electret-microphone-amplifier-max4466-with-adjustable-gain)
 - 2x Datenerfassung auf SDCard (optional) (http://www.ebay.de/itm/1x-Arduino-Micro-Speicher-SD-TF-Karte-Memory-Shield-Module-SPI-Reader-Neu-HOT-/111494183443?pt=LH_DefaultDomain_77&hash=item19f5923a13)

Im besten Fall werden die Daten direkt übertragen. Damit bei "Verlust" der "wild" angebrachten Module wenigsten noch die Daten gerettet sind braucht man Sender mit bis zu 1KM Reichweite:
  - 3x (http://www.ebay.de/itm/400446213622)
  - 3x (http://www.ebay.de/itm/200932672566)
Gerne die 3$ Standard Int'l Shipping bei einem Artikel angeben, dann bekommt man alle mit Tracking Nummer.

 




https://www.rutronik24.com/product/microchip/rn2483-irm/6917341.html
### Berlin

### Stuttgart
In Stuttgart wollen in der Fläche messen. Am Ende sollen es 300 Messknoten sein. Damit können wir sowohl die Hintergrundbelastung als auch die Peaks sichtbar machen. Zusammen mit der LUBW (http://www.lubw.baden-wuerttemberg.de) in Karlsruhe wollen wir einen Standard entwickeln, der den offiziellen Messstationen möglichst nahe kommt. Dadurch wollen wir einen fundierten empirischen Datensatz erhalten. Dabei geht es in erster Linie nicht um 100%-ige Genauigkeit, sondern vielmehr um ein Bild der Gesamtsituation. Durch die Zusammenarbeit mit der LUBW wird aber eine möglichst große Annäherung an reale Messergebnisse angestrebt.

Alle Informationen finden sich auf https://github.com/opendata-stuttgart<br />
Wiki: https://github.com/opendata-stuttgart/meta/wiki

## API
https://github.com/opendata-stuttgart/feinstaub-api

## Feinstaub:

### benötigte Bauteile
Vorraussichtlich für einen Sensor benötigte Bauteile

- ESP8266 (WLAN, Prozessor)
- PPD42NS (Feinstaub messen)
- Stromversorgung (MicroUSB/Handy-Netzteil oder Akku)
- Spannungsregelung (3.3V & 5V)
- Kleinkram (Käbelchen, Stecker, Lochrasterplatine, Breadboard, ...)

optional:
- DHT22/SHTxx o.ä. (Temperatur & Luftfeuchtigkeit)
- BMP180 (Luftdruck, Temperatur(?), Feuchtigkeit(?))
- MQ135 (Gas-Messung (CO2, etc))

### bitte bestellen:
- 25 x Feinstaub Sensor PPD42NS für Messgröße PM2.5/PM10<br />-> http://www.aliexpress.com/item/SHINYEI-dust-sensor-PPD42NS-PPD4NS-PPD42NJ-dust-sensor-with-cable/32305336628.html
- 25 x WLAN, Prozessor ESP8266-12<br />-> http://www.aliexpress.com/item/5pcs-esp-12-wifi-module-esp8266-remote-serial-port-wifi-wireless-module-coexistence-wireless-transceiver-module/32254606243.html

Gerne können von Feinstaub Sensor PPD42NS auch mehr bestellt werden, 50? Es geht bei uns ja um die Menge…
Falls es die große Stückzahl nicht bei dem Händler gibt, hat es noch mehr Händler: http://www.aliexpress.com/wholesale?SearchText=PPD42NS

### Leipzig
#### Projektvorschlag:
1. Wir wollen ein (mobiles) Feinstaubmessgerät bauen. Das Gerät soll sehr simpel gehalten werden. Es verbindet sich zu einem WLAN und sendet darüber seine gemessenen Werte an eine API im Internet. Dabei ist es egal, ob das Gerät auf dem Balkon liegt (und das heimische WLAN nutzt) oder per Tethering des Smartphones von unterwegs die Messwert versendet. _Erste Testes zwischen Arduino und Grove Dust Sensor waren bereits erfolgreich. Die alternative Firmware "nodemcu" wurde bereits auf einem ESP8226 installiert und ein Test als HTTP-Server verlief ebenfalls erfolgreich._

2. Zur API haben wir uns noch keine Gedanken gemacht. Es soll eine Django-Webanwendung werden, welche die gemessenen Werte aller Teilnehmer visualisiert. Wenn es bereits in einem anderen LAB eine API gibt, würden auch diese verwenden.

#### benötigte Hardware:
* ESP8266 Model ESP-01 (http://www.ebay.de/itm/5-X-ESP8266-Serial-WIFI-Wireless-Transceiver-Module-Send-Receive-LWIP-AP-STA-/141471028935?pt=LH_DefaultDomain_77&hash=item20f05496c7 )
* Grove Dust Sensor (http://www.ebay.de/itm/Dust-Sensor-Grove-/221717303172?pt=LH_DefaultDomain_3&hash=item339f618f84 ) _-> den gibts auch günstiger, ich suche weiter ..._
* Arduino _(müssen uns noch auf ein geeignetes Model einigen)_
* USB Powerbank _(suchen noch eine raus)_
* diverse Kabel +  evtl Breadboards (http://www.ebay.de/itm/120pcs-20cm-2-54mm-1pin-Jumper-Wire-Dupont-Cable-for-Arduino-/161099050167?pt=LH_DefaultDomain_77&hash=item2582406cb7  +  http://www.amazon.de/Steckbrett-Breadboard-Experimentierboard-Steckplatine-Kontakte-BB400/dp/B009P04XG8/ref=pd_bxgy_ce_text_z ) 

#### bitte bestellen:
 2 x http://www.amazon.de/RAVPower%C2%AE-10400mAh-Zusatzakku-Ladeger%C3%A4t-Smartphones/dp/B00B2XPJZU/ref=zg_bs_5520535031_2