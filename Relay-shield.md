Aquest mòdul porta un relé (connectat a D1) amb el qual podem controlar fins i tot circuits a CA de 220V.

Malauradament D1 s'utilitza típicament com SCL al bus I2C. Es a dir, si fe servir aquest mòdul no podrem utilitzar shields amb connexió I2C. 

![relay shield](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/226-929-thickbox.jpg)

## Exemples de codi
* [Intermitent 2s](https://github.com/jorts64/kit-D1-mini/blob/master/examples/relay/relay.ino)
* [Control remot WiFi](https://github.com/jorts64/kit-D1-mini/blob/master/examples/RelayRemote/RelayRemote.ino)

## Alternatives que no bloquen el bus I2C
* Robotdyn té un [relay shield amb el pin configurable](https://robotdyn.com/wifi-d1-mini-shield-contact-relay.html)
* Wemos (actualment LOLIN) ha actualitzat el seu Shield en aquesta linia. Aquest és el Shield escollit al kit D1 mini R1, configurat amb el pin D7
![relay shield V2.0.0](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/relay_v2.0.0_2_16x9.jpg) 

## Enllaços
* [https://wiki.wemos.cc/products:retired:relay_shield_v1.0.0](https://wiki.wemos.cc/products:retired:relay_shield_v1.0.0)
* [http://robotpersonal.es/product.php?id_product=226](http://robotpersonal.es/product.php?id_product=226). Actualment aquest proveïdor ja serveix la versió 2 d'aquest shield

