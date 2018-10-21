Aquest mòdul porta un relé (per defecte connectat a D1) amb el qual podem controlar fins i tot circuits a CA de 220V. Fixeu-vos que els límits de càrrega depenen de si aquesta la connectem a NO o a NC:
* NO: 5A(250VAC/30VDC), 10A(125VAC), MAX:1250VA/150W
* NC: 3A(250VAC/30VDC), MAX:750VA/90W

Nosaltres el farem servir connectat a D7, així que amb un cutter tallarem la unió amb D1 i farem un pont al selector de D7:
![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/relay_v2.0.0_1_16x9.jpg) ![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/relay_v2.0.0_2_D7.jpg)
## Exemples de codi
* [Intermitent 2s](https://github.com/jorts64/kit-D1-mini/blob/master/examples/relay/relay.ino). Recordeu canviar el pin a D7.
* [Control remot WiFi](https://github.com/jorts64/kit-D1-mini/blob/master/examples/RelayRemote/RelayRemote.ino) Recordeu canviar el pin a D7.

## Enllaços
* [https://wiki.wemos.cc/products:d1_mini_shields:relay_shield](https://wiki.wemos.cc/products:d1_mini_shields:relay_shield)
* [http://robotpersonal.es/product.php?id_product=226](http://robotpersonal.es/product.php?id_product=226)

