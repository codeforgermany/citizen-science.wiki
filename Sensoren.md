# Wetter
### Weather Meters

* https://www.sparkfun.com/products/8942
* https://learn.sparkfun.com/tutorials/weather-station-wirelessly-connected-to-wunderground
* Technische Daten:
  * Windrichtung in 16 Abstufungen
  * Windgeschwindigkeit
  * Niederschlag je 0.2794mm
* Vorteile
  * 3 Sensoren enthalten
  * Leicht zu montieren
* Nachteil
  * Werte müssen selbst ausgelesen werden (kein I2C, TWI, ...)
  * Niederschlag und Windgeschwindigkeit durch zählen von Schaltvorgängen -> Mikrocontroller immer an (eventuell Interrupts)
* Quellen
  * Watterott(ca. 75€): http://www.watterott.com/de/Wetter-Messeinheit

# Temperatur/Luftfeuchtigkeit:
### DHT22

* Datenblatt: https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf
* Technische Daten:
  * Digitale Temperatur: -40 bis 80°C ±0.5°C
  * Luftfeuchtigkeit: 0-100% 2-5% Genauigkeit
  * Geschwindigkeit: Neue Messwerte alle 2 Sekunden und gleitender Mittelwert
  * Spannung: 3.3 bis 6V
* Vorteile:
  * Vergleichbar günstig
* Nachteile:
  * Kommunikationsprotokoll ist proprietär
  * Nicht für außen/im Freien geeignet oder bei zu hoher Luftfeuchtigkeit geeignet!
* Quelle
  * watterott: ca. 11€ http://www.watterott.com/de/DHT22-temperature-humidity-sensor-extras
  * ebay: ca. 5-6€
  * amazon: 7,99€ http://www.amazon.de/SparkFun-SEN-10167-Feuchte-und-Temperatur-Sensor-DHT22/dp/B005A9KJ4I

### DS18B20

* Datenblatt: http://www.adafruit.com/datasheets/DS18B20.pdf
* Technische Daten:
  * 1-Wire
  * Spannung: 3.0 bis 5.5V
  * Temperaturbereich: -55°C to +125°C
  * Genauigkeit: ±0.5 zwischen -10°C bis 85°C
  * Daten: 9 bis 12 Bit (einstellbar)
  * Messzeit: 93.75ms bis 750ms (Je nach Datenbreite)
  * Strom:
    * Aktiv: 1 mA
    * Standby: 750 nA
* Vorteile
* Nachteile
* Quellen
  * exp-tech: 4,35€ http://www.exp-tech.de/ds18b20-digital-temperature-sensor-extras
  * ebay: ab 2€ mit Kabel und wasserdicht
  * reichelt: 1,65€ 

### HYT-221

* Datenblatt: http://www.farnell.com/datasheets/1643979.pdf
* Technische Daten:
  * I2C
  * Spannung: 2.7 bis 5.5V
  * Temperaturbereich: -40 bis 125°C
  * Luftfeuchtigkeit: 0 bis 100%
  * Strom:
    * Aktiv: 22uA (bei 1Hz Messrate); max 850uA
    * Standby: < 1uA
* Vorteile:
  * Sehr guter und sehr schneller (kein gleitender Mittelwer) Sensor
  * I2C-Kommunikation
  * Kann problemlos auch im Freien benutzt werden
* Nachteile:
  * Leider recht teuer
  * Nur Luftfeuchtigkeit
* Quellen
  * Voelkner ca. 27€ http://www.voelkner.de/products/207755/Feuchte-und-Temperaturesensor-digital-Hyt-221.html

# Luftdruck

### BMP180 Breakout

* https://www.sparkfun.com/products/11824
* Technische Details
  * I2C
  * Spannung: 1.8V bis 3.6V
  * Zusätzlicher Temperatursensor
* Vorteile
  * Kein Spannungswandler
  * Temperatursensor
* Nachteil
  * Kann nicht an 5V verwendet werden
* Quelle
  * exp-tech: 11,25€ http://www.exp-tech.de/sensoren/barometer/sparkfun-barometric-pressure-sensor-bmp180-breakout-barometer-drucksensor
  * ebay(deutschand): 6,39€ http://www.ebay.de/itm/GY-68-BMP180-BOSCH-Temperature-Pressure-Sensor-Modules-SE01005-/271548668052


# Lichtverschmutzung:

* http://www.lightpollutionmap.info/

### Grove - Digital Light Sensor

* http://www.seeedstudio.com/wiki/Grove_-_Digital_Light_Sensor
* Technische Daten:
  * I2C-Schnittstelle(400kHZ)
  * 0.1 - 40,000 LUX
  * 16-Bit Wert
* Temperatur: -40°C bis 85°C (-30 bis 70°C) Im Wiki sind zwei Werte hinterlegt
  * Spannung: 3.3 bis 5.1V
  * Zwei Sensoren Sichtbarer und IR und nur IR
* Vorteil:
  * I2C Schnittstelle
  * Ausreichender Temperaturbereich
  * Spannung
* Nachteile:
  * Spannungsregler (wenn er zu viel Strom verbraucht)

### Adafruit TSL2561 digitaler Lichtsensor

* Technische Daten:
  * I2C-Schnittstelle(400kHZ)
  * 0.1 - 40,000 LUX
  * 16-Bit Wert
  * Temperatur: -30°C bis 80°C
  * Spannung: 2.7 bis 3.6V
  * Strom:
  * Aktiv: 0.5mA
  * Power down: 15uA
* Vorteile:
  * I2C Schnittstelle
  * Ausreichender Temperaturbereich
  * Spannung
  * Sehr geringer Stromverbrauch
* Nachteile:
  * Nicht für 5V Arduino geeignet
* Quelle:
  * exp-tech: 5,76€ http://www.exp-tech.de/adafruit-tsl2561-digitaler-lichtsensor

# Luftverschmutzung und Feinstaub

### Sensortypen

* Sharp GP2Y1010AU0F
  * Vorteile: 
	 * günstig (nur ca 5€), verbraucht wenig Energie (0,1W im Betrieb bei 5V)
  * Nachteile: 
	 * kommt unkalibriert daher und Volumen der durchströhmenden Luft ist abhängig vom Versuchsaufbau. Somit lassen sich meiner Meinung nach Messungen von DIY-Gerät1 (mit Lüfter) nicht mit Messungen von DIY-Gerät 2 (ohne Lüfter) vergleichen.
  * Quellen:
 	* Datenblatt: http://media.digikey.com/pdf/Data%20Sheets/Sharp%20PDFs/GP2Y1010AU.pdf
 	* Arduino + Sensor (Code und Verdrahtung): http://sensorapp.net/sharp-dust-sensor-and-arduino/
* Grove - Dust Sensor / eigentlich ein PPD42NS
  * Kurzbeschreibung: "Grove is a modulated, ready-to-use tool set. Much like Lego, it takes a building block approach to assembling electronics." Quelle: http://www.seeedstudio.com/wiki/GROVE_System
  * Der Dust Sensor ist ein Sensor zum messen von Teilchen die größer 1µm sind
  * Der Sensor muss immer aufgehangen werden (siehe oberen beiden Bilder: http://www.howmuchsnow.com/arduino/airquality/grovedust/)
  * Vorteile: 
 	* Wird bereits über die beiden Potentiometer kalibriert ausgeliefert, er besitzt eine eigene Wärmequelle und sorgt somit für einen konstanten Luftstrom durch die Lichtschranke. Ein Lüfter wird nicht benötigt.
 	* Muss 3 Minuten vorheizen
  * Nachteile: 
     * Etwas höherer Energieverbrauch gegenüber den Sharp-Sensor (0,45W im Betrieb bei 5V), etwas teurer (15 bis 25 Euro)
  * Quellen:
 	* Datenblatt: http://www.sca-shinyei.com/pdf/PPD42NS.pdf
 	* Wiki Artikel zum Sensor + Arduino Beispiel: http://www.seeedstudio.com/wiki/Grove_-_Dust_Sensor
 	* Artikel Grove Dust Sensor + Arduino vs 290$ Messgerät: http://www.howmuchsnow.com/arduino/airquality/grovedust/
 	* Bauanleitung Air Quality Test Box (Arduino comatible+ Grove Dust Sensor): http://www.instructables.com/id/Air-Quality-Test-Box/    +  https://github.com/Seeed-Studio/Air_Quality_Test_Box
  * Beschaffung:
        * z.B. http://www.aliexpress.com/item/SHINYEI-dust-sensor-PPD42NS-PPD4NS-PPD42NJ-dust-sensor-with-cable/32305336628.html -- € 12,57 / Stück

# Lärm:

# Wassermenge (Durchfluss):

# Wasserqualität:

# Pegelstände von Flüssen/Seen/etc.

# Strom/Spannung:

# Müll:

*(Wie könnte man die Müllmenge die jeder produziert sinnvoll messen/wiegen?)

# Fahrradverkehr:

# Verkehrszählung
