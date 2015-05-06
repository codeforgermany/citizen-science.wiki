# Technik

## Kabelgebunden

### Ethernet

* Beispiele:
* http://arduino.cc/en/Main/ArduinoEthernetShield
* Vorteile:
  * Stromversorgung möglich
  * Relativ Preisgünstig
* Nachteile:
  * Sensoren müssen meist im Freien angebracht werden -> Verlegen von zusätzlichen Kabel eher schwer
  * WLAN
* Beispiele:
  * http://arduino.cc/en/Main/ArduinoWiFiShield

## Funk

**Infos**

* http://de.wikipedia.org/wiki/ISM-Band
* http://de.wikipedia.org/wiki/Short_Range_Devices
* http://www.bundesnetzagentur.de/

**dBm <-> mW**

P<sub>(mW)</sub> = 1mW · 10<sup>(P<sub>(dBm)</sub>/ 10)</sup>

dBm | mW
----|--------
10  | 10.00
13  | 19.95
20  | 100.00


### ESP8266

* Seit Mitte/Ende 2014 neuer Stern -> mit 2-10 Euro sehr preiswert
* http://www.mikrocontroller.net/articles/ESP8266
* https://nurdspace.nl/ESP8266
* http://www.esp8266.com/
* http://hackaday.com/2014/12/17/esp-gets-fcc-and-ce/
* Vorteile:
  * ESP8266 sehr preiswert
  * Nutzung von vorhandenen Infrastrukturen (Freifunk ...)
* Nachteile:
  * Im Vergleich zu anderen Funktechniken relativ kurze Reichweite
  * Z-Wave
* Beispiele:
  * http://de.wikipedia.org/wiki/Z-Wave
  * http://www.zwave.de/
* Gedacht für Homeautomation

### ZigBee

* http://de.wikipedia.org/wiki/ZigBee

### 802.15.4

* http://de.wikipedia.org/wiki/IEEE_802.15.4

### RFM69

* http://www.mikrocontroller.net/articles/RFM69
* Technische Daten:
  * Spannung: 1.8 bis 3.6V
  * Max. Datenrate: 300 kbit/s
  * Frequenz: 433MHz oder 868MHz
  * Sendeleistung:
    * RFM69CW: 13dBm
    * RFM69HCW: 20dBm (in Deutschland nicht einsetzbar, siehe http://de.wikipedia.org/wiki/Short_Range_Devices)
  * Empfindlichkeit: -120dB
  * Strom:
    * Standby: 0.1uA
    * Empfangen: 16mA
    * Senden: 45mA
  * SPI
  * AES-Verschlüsselung
  * CRC
  * 66 Byte FIFO
  * Temperatur: -40 bis 85°C
* Quellen:
  * RFM69CW (Pollin: 4.60€)
  * RFM69HCW (Pollin: 5,85€)
* Vorteile:
  * Je nach Frequenz größere Entfernungen überbrückbar
  * Stromsparend
  * Antenne relativ einfach möglich (Stückdrat mit Länge x)
* Nachteile:
  * Protokoll für Sensornetz muss selbst entwickelt werden
  * Einbindung in bestehende Infrastruktur nur über zusätzlichen Gateway möglich
* Libs
  * https://github.com/LowPowerLab/RFM69
    * Node und Gateway möglich
  * http://www.airspayce.com/mikem/arduino/RadioHead/
    * Node und Gateway möglich
    * Mesh Funktion

# Protokolle

### MQTT

* Verbreitet sich gerade bei IoT Bewegung
* http://mqtt.org/
* Server/Broker
  * http://mosquitto.org/
* Client
  * https://eclipse.org/paho/
* Vorträge/Folien
  * http://de.slideshare.net/PeterREgli/mq-telemetry-transport
  * http://de.slideshare.net/Angelo.Corsaro/whats-the-right-messaging-standard-for-the-iot

### HTTP mit CSV, JSON, BSON content representation

### ProtocolBuffers, etc.pp
