Aquest mòdul porta un relé (connectat a D1) amb el qual podem controlar fins i tot circuits a CA de 220V.

Malauradament D1 s'utilitza típicament com SCL al bus I2C. Es a dir, si fe servir aquest mòdul no podrem utilitzar shields amb connexió I2C. 

![relay shield](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/226-929-thickbox.jpg)

## Exemples de codi
* [Intermitent 2s](https://github.com/jorts64/kit-D1-mini/blob/master/examples/relay/relay.ino)
* [Control remot WiFi](https://github.com/jorts64/kit-D1-mini/blob/master/examples/RelayRemote/RelayRemote.ino)

## Alternatives que no bloquen el bus I2C
* Robotdyn té un [relay shield amb el pin configurable](https://robotdyn.com/wifi-d1-mini-shield-contact-relay.html)

## Enllaços
* [https://wiki.wemos.cc/products:d1_mini_shields:relay_shield](https://wiki.wemos.cc/products:d1_mini_shields:relay_shield)
* [http://robotpersonal.es/product.php?id_product=226](http://robotpersonal.es/product.php?id_product=226)

