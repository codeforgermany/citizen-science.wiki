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
- Heatmap mit Sensordaten (Freifunk) (Chemnitz)

## Feinstaub:
_Sensoren im selbstbau für Feinstaubmessungen_ 
### Köln
Im Rahmen von Stoppt den Gürtel (http://deinefreunde.koeln/verkehr/niehler-guertel/) ist die Überlegung eine mobile Messstation entlang der jetzigen Strecke und an einem Abschnitt, der jetzt schon als Strasse genutzt wird zu bauen, um die Messwerte vergleichen zu können. Da es mit den Stromanschlüssen an der Strasse eng ist, sollte man Solarmodule nutzen (http://www.electan.com/wireless-sensor-node-solar-kit-p-3188-en.html) -> 
bzw. auch in Einzelteilen und mit mehr Leistung: 
 - (http://www.exp-tech.de/seeed-studio-grove-xbee-carrier)
 - (http://www.exp-tech.de/seeed-studio-2w-solar-panel-81x181)
 - (http://www.exp-tech.de/lipo-akku-4400mah)

Die Station sollte haben:
 - Feinstaub (http://www.exp-tech.de/seeed-studio-grove-dust-sensor) dafür brauch man aber noch die richtige Spannung: (http://www.exp-tech.de/sparkfun-ncp1402-5v-step-up-breakout-prt-10968)
 - Temperatur/Luftfeuchtigkeit (http://www.amazon.de/SparkFun-SEN-10167-Feuchte-und-Temperatur-Sensor-DHT22/dp/B005A9KJ4I)
 - Mikrophon/Lautstärkemessung (http://www.exp-tech.de/adafruit-electret-microphone-amplifier-max4466-with-adjustable-gain)
 - Datenerfassung auf SDCard (optional)

Im besten Fall werden die Daten direkt übertragen, damit bei "Verlust" der "wild" angebrachten Module wenigsten noch die Daten gerettet sind:
  - Entweder über WLAN und Router in der Nähe mit einem Modul vom Solarboard Anbieter (http://www.exp-tech.de/xbee-module-zb-series-2-2mw-with-wire-antenna-xb24-z7wit-004) oder die günstige und Stromfressendere Variante ESP8266 _(Ebay)_
 - Oder mit sehr vielversprechender neuer Antenne (https://www.rutronik24.com/product/microchip/rn2483-irm/6917341.html) die bis zu 15Km sendet und zurzeit nur in großen Stückzahlen geliefert wird. Kostet dann ab 10 Euro das Stück. Mann könnte aber mal Samples anfordern und die Option auf Abnahme großer Stückzahlen in den Raum schmeißen... ;-)

 




https://www.rutronik24.com/product/microchip/rn2483-irm/6917341.html
### Berlin
### Stuttgart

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

