Aquest mòdul porta un display gràfic OLED de 64x48 pixels mitjançant el protocol I2C (D1 SCL, D2 SDA).

Les primeres versions del kit fan servir la [versió 1.1.0](https://wiki.wemos.cc/products:retired:oled_shield_v1.1.0). Els darrers kits fan servir la [versió 2.0.0](https://wiki.wemos.cc/products:d1_mini_shields:oled_shield), que inclou dos polsadors de connexió configurable (per defecte D3 i D4). 

![OLED shield](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/225-935-thickbox.jpg)

## Actualitzacions
Wemos (ara LOLIN) ha actualitzat aquest shield incorporant 2 polsadors laterals amb connexió configurable.
Encara que aqquesta és la versió escollida per la revisió 1 del kit, deixem els pins amb les connexions inicials (D3 i D4). Caldrà anar amb compte i no prémer aquests polsadors si treballem amb la [[IR controller shield]], que utilitza els mateixos pins (però podem utilitzar la pantalla OLED igualment).
![OLED Shield V2.0.0](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/oled_v2.0.0_2_16x9.jpg)

## Exemples de codi
* Els millors resultats els he aconseguit amb la [llibreria sparkfun/Micro_OLED_Breakout](https://github.com/sparkfun/Micro_OLED_Breakout), encara que ha calgut un [exemple modificat](https://github.com/jorts64/kit-D1-mini/blob/master/examples/OLED/OLED.ino) configurat per a I2C i amb alguns canvis per a evitar problemes amb el WatchDog
* Podeu jugar amb aquest exemple senzill de [text](https://github.com/jorts64/kit-D1-mini/blob/master/examples/OLED_test/OLED_test.ino) per començar.
* Podem mostrar imatges [bitmap](https://github.com/jorts64/kit-D1-mini/blob/master/examples/OLED_bitmap/OLED_bitmap.ino), que podem preparar amb aquesta [eina](http://javl.github.io/image2cpp/) (Draw mode: vertical)
* Podem [generar codis QR](https://github.com/jorts64/kit-D1-mini/blob/master/examples/OLED_QRCode/OLED_QRCode.ino) i mostrar-los al display
* Amb la [versió 2.0.0] podem [seleccionar una opció amb els polsadors](https://github.com/jorts64/kit-D1-mini/blob/master/examples/OLED_select/OLED_select.ino)
* Entre les moltes funcions disponibles, algunes són molt interessants, com ara scrollRight(). Podeu veure un llistat de totes les funcions a la web de [sparkfun](https://learn.sparkfun.com/tutorials/qwiic-micro-oled-hookup-guide/all#library-overview)

## Enllaços
* [https://wiki.wemos.cc/products:d1_mini_shields:oled_shield](https://wiki.wemos.cc/products:d1_mini_shields:oled_shield)
* [http://robotpersonal.es/product.php?id_product=225](http://robotpersonal.es/product.php?id_product=225)

# Fonts
## 5x7
En realitat es tracta del [Code page 437](https://en.wikipedia.org/wiki/Code_page_437) dels IBM dels anys 80.
Es poden fer virgueries artesanals en les presentacions (he tornat 35 anys enrera de cop, mare meva!)

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/font5x7s1.JPG)
![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/font5x7s2.JPG)
![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/font5x7s3.JPG)
![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/font5x7s4.JPG)
![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/font5x7s5.JPG)
![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/font5x7s6.JPG)

Un dels avantatges del codi lliure és poder adaptar-lo a les nostres necessitats. Ja no fem servir el símbol de les pesetes (ASCII 158), però no tenim el de l'euro. Podem substituir un per l'altre si a la línea 196 del fitxer font5x7.h de la llibreria canviem

`0xFF, 0x09, 0x29, 0xF6, 0x20,`

per

`0x14, 0x3E, 0x55, 0x41, 0x22,`

Fixeu-vos com queda ara el 8è caràcter de la primera fila

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/font5x7s7.JPG)

## Bitmaps

Podem mostrar imatges al nostre display seguint aquest passos:
* Carreguem la imatge al GIMP i escalem la mida per que hi càpiga al display (màxim 64x48)
 
![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/bitmap1.png) 

* Fixem la mida de la imatge a 64x48, centrant-la

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/bitmap2.png) 

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/bitmap3.png)

* Exportem la imatge com a BMP, amb 16 bits de codificació

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/bitmap4.png)

* Convertim la imatge en un array C amb l'eina [Bitmap converter](http://en.radzio.dxp.pl/bitmap_converter/), que a Linux funciona si la obrim amb Wine

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/bitmap5.png)

   
 



