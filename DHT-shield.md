Sensor de temperatura i humitat DHT11 amb protocol I2C.

Temperatura: -20~60°C (±0.5°C) 
Humitat: 20-95%RH (±5%RH)

Nota de WeMos:
> Les dades de temperatura i humitat llegits del sensor son el resultat de la darrera mesura (el sensor farà una nova mesura després de llegir les dades del sensor). Per a obtenir dades en temps real, cal llegir dues vegades. No es recomana llegir repetidament el sensor, l'interval de lectura ha de ser superior a 2 segons per a assegurar mesures precises.

![Sensor DHT](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/258-1141-large.jpg)

Nosaltres hem separat el sensor del shield, així podem utilitzar el shield com a connector del bus I2C

A la [V3.0.0](https://wiki.wemos.cc/products:d1_mini_shields:dht_shield) el fabricant ha canviat la connexió del sensor: si es separa cal un connector específic. Per això a la revisió [[kit-D1-mini-R1]] ja no separem aquest sensor i cal implementar connexions I2C a la triple base.

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/dht_v3.0.0_1_16x9.jpg)

## Exemples de codi
* És molt fàcil el seu ús amb la llibreria [WEMOS_DHT12_Arduino_Library](https://github.com/wemos/WEMOS_DHT12_Arduino_Library). En aquest exemple es [llegeix la temperatura i la humitat i es mostren pel canal sèrie](https://github.com/jorts64/kit-D1-mini/blob/master/examples/DHT/DHT.ino)
* Podem crear un servidor web que fa una gràfica de les dades amb la llibreria [canvasjs](https://github.com/jorts64/kit-D1-mini/blob/master/examples/canvasjs/canvasjs.ino)
* Podem veure gràficament les dades en temps real amb la llibreria [gauge](https://github.com/jorts64/kit-D1-mini/blob/master/examples/gauge/gauge.ino)
* Podem enregistrar a ThingSpeak les nostres dades, com veieu als exemples thingspeak](https://github.com/jorts64/kit-D1-mini/blob/master/examples/thingspeak/thingspeak.ino) i [thingspeak2c](https://github.com/jorts64/kit-D1-mini/blob/master/examples/thingspeak2c/thingspeak2c.ino) 


## Enllaços
* [https://wiki.wemos.cc/products:d1_mini_shields:dht_shield](https://wiki.wemos.cc/products:d1_mini_shields:dht_shield)
* [http://robotpersonal.es/product.php?id_product=258](http://robotpersonal.es/product.php?id_product=258)