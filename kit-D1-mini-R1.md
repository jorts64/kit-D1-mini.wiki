
Amb la intenció de guanyar compatibilitat entre els mòduls i millorar les prestacions del kit, a l'octubre del 2018 vaig dissenyar una revisió d'aquest on no em vaig limitar als productes disponibles al distribuïdor espanyol.

Amb aquest nou conjunt de materials és poden fer fàcilment multitud de [prototips comercials](https://github.com/jorts64/kit-D1-mini/blob/master/docs/Projectes%20kit%20D1%20R1%20-%20Full%201.pdf)

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/kit%20D1%20mini%20R1.jpg)

## Modificacions
* A la tripler base s'han afegit pins per tenir una sortida de servo a 5V (connectat a D6) i connexions I2C (s'elimina el connector DHT shield, que a la nova versió fa servir un connector específic en trencar la placa)
* Canvi de la WS2812B RGB Shield per la [[RGB shield]], configurable i amb 7 LEDs RGB (connectada a D8)
* [[Relay shield V2.0.0]], (configurada a pin D7) reemplaça l'anterior que era incompatible amb el bus I2C 
* [[Matrix-led-shield]] sense canvis
* [[1-button-shield]] sense canvis
* [[RTC shield]] reemplaça a Datalogger shield, per estalviar pins a costa de perdre la SD real (sempre es pot treballar el prototip amb la SD virtual, limitant la capacitat)
* [[Buzzer-shield]] sense canvis (pin D5)
* [[DHT-shield]] [V3.0.0](https://wiki.wemos.cc/products:d1_mini_shields:dht_shield), sense separar el sensor, ja que utilitza un connector específic. Reemplaça l'anterior que es separava per aconseguir el connector I2C, ara a la placa triple.
* Afegit [[IR controller Shield]]
* Afegit [[PIR shield]] (D6)
* Eliminat 2n D1-mini
* [[OLED shield]] [V2.0.0](https://wiki.wemos.cc/products:d1_mini_shields:oled_shield), però sense connectar els polsadors
* Eliminat Shield de semàfor, es pot simular amb la RGB shield.
* Afegits [[components externs]], com ara un [Arduino Pro mini com a esclau I2C](https://github.com/jorts64/I2Csapm_firmware), així com una funda amb 10 cables Dupont F-F
* Modificada capsa, disseny modular per a impressores petites en dos parts: [part 1](https://github.com/jorts64/kit-D1-mini/blob/master/docs/wemos%20kit%20P1%20R1.stl), [part 2](https://github.com/jorts64/kit-D1-mini/blob/master/docs/wemos%20kit%20P2%20R1.stl)
* Afegida [caràtula](https://github.com/jorts64/kit-D1-mini/blob/master/docs/VHS%20kit%20D1%20mini%20R1.pdf) per a la capsa VHS
## Materials per prototips comercials
Incorporació de nous materials per passar del prototip de viabilitat al prototip comercial (no inclosos en el kit de l'alumne), i així treballar el mecanitzat del prototip (Disseny i impressió 3D)
* Shields de connexions [[CON1]] (D6 i 5V a J3, D5 (3/4) D0 (4/4) i 3,3V a J4) i [[CON2]] (A0 i 3,3V a J3, D1 (3/4) D2 (4/4) i 3,3V a J4) configurades a partir d'un [[Shield de connexions]] de disseny propi en col·laboració amb el meu nebot Javi Orts, produïda a Xina i molt flexible en configuracions) 
* [Dual base](https://wiki.wemos.cc/products:d1_mini_shields:dual_base)
## ToDo (Ampliacions)
* Afegir [Barometric Pressure Shield](https://wiki.wemos.cc/products:d1_mini_shields:barometric_pressure_shield)
* Afegir [Ambient light Shield (BH1750)](https://wiki.wemos.cc/products:d1_mini_shields:ambient_light_shield)
* Afegir [Motor Shield](https://wiki.wemos.cc/products:d1_mini_shields:motor_shield)


