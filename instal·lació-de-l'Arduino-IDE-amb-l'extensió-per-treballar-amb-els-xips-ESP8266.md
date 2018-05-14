Ens caldrà un arduino IDE modern que permeti l'extensió a nous xips amb el _Gestor targes_. Nosaltres actualment fem servir la versió 1.8.5, però també hem fet servir la versió 1.6.8 sense cap problema.

Una vegada instal·lat, hem d'anar a _Fitxer->Preferències_

![https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP1.png](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP1.png)

I omplir l'opció _URLS adiccionals de Gestors de plaques_ amb 

`http://arduino.esp8266.com/stable/package_esp8266com_index.json`

![https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP2.png](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP2.png)

Ara podem anar a _Eines-> Tarja -> Gestor targes_ i escollir _esp8266_ per instal·larla

![https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP3.png](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP3.png)

![https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP4.png](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP4.png)

Finalment baixem l'arxiu [https://github.com/esp8266/arduino-esp8266fs-plugin/releases/download/0.3.0/ESP8266FS-0.3.0.zip](https://github.com/esp8266/arduino-esp8266fs-plugin/releases/download/0.3.0/ESP8266FS-0.3.0.zip) i el descomprimiu a la carpeta _tools_ (potser haureu de crear aquesta carpeta) de la carpeta _Arduino_ del vostre espai personal

![https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP5.png](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/arduinoESP5.png)


Podeu trobar més informació a [https://github.com/esp8266/Arduino](https://github.com/esp8266/Arduino)