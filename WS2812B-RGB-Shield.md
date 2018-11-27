Aquest mòdul porta un led RGB  WS2812B, que fa servir un protocol d'un sol fil (connectat a D2). 
Malauradament D2 s'utilitza típicament com SDA al bus I2C. Es a dir, si utilitzem aquest mòdul, no podrem fer servir cap shield amb I2C. 

![RGB shield](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/234-990-thickbox.jpg)

## Exemples de codi
* Utilitzant la [llibreria Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) podem fer [variacions de colors](https://github.com/jorts64/kit-D1-mini/blob/master/examples/RGB/RGB.ino)
* Personalment a mi m'agrada molt aquestes [variacions de colors](https://github.com/jorts64/kit-D1-mini/blob/master/examples/Peana/Peana.ino) que vaig fer per un llum ficat a un suport d'una escultura translúcida fets amb la meva impressora 3D.
* Podem canviar via web el color amb un [Color_Picker](https://github.com/jorts64/kit-D1-mini/blob/master/examples/Color_Picker/Color_Picker.ino) o amb uns [slider](https://github.com/jorts64/kit-D1-mini/blob/master/examples/slider/slider.ino)

## Enllaços
* [https://wiki.wemos.cc/products:d1_mini_shields:ws2812b_rgb_shield](https://wiki.wemos.cc/products:d1_mini_shields:ws2812b_rgb_shield)
* http://robotpersonal.es/product.php?id_product=234
