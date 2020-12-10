Els mòduls D1 mini són una opció molt interessant i econòmica. Porten l'antena serigrafiada i 4MB de flash, de forma que podem dedicar els 3MB que no fa servir actualment el codi d'arduino per simular una SD de 3 MB. 

![D1 mini](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/pinout%20D1%20mini.jpg)

## Enllaços
* [https://wiki.wemos.cc/products:d1:d1_mini](https://wiki.wemos.cc/products:d1:d1_mini)
* [http://robotpersonal.es/product.php?id_product=223](http://robotpersonal.es/product.php?id_product=223)

## Pin Out:
* D0 GPIO16
* D1 GPIO5
* D2 GPIO4
* D3 GPIO0
* D4 GPIO2
* D5 GPIO14
* D6 GPIO12
* D7 GPIO13
* D8 GPIO15

## Especificacions
* A0 va connectat a un divisor de tensió amb mostra 1/3 (100k + 220k) per ADC, de forma que A0 pot mesurar en el rang 0:3,3V
* D4 va connectat al led intern (HIGH = apagat, LOW = encés). A més a més porta un pull-up de 12k.
* D3 porta un pull-up de 12k. També porta connexió a la senyal DTR/RTS utilitzada per programar el xip, per tant bloqueja sortir del RST si està a LOW en engegar!
* D8 porta un pull-down de 12k.
* SoftwareSerial no funciona amb D0, si amb la resta de pins ([veure fòrum Arduno](https://forum.arduino.cc/index.php?topic=354933.0))
* A la versió 3.0.0 SJ1 permet connectar D0 a RST

* [Esquema (V3.0.0)](https://github.com/jorts64/kit-D1-mini/blob/master/docs/sch_d1_mini_v3.0.0.pdf)