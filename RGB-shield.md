Aquest mòdul porta 7 leds RGB WS2812B, que fan servir un protocol d'un sol fil (per defecte connectat a D4). 
Nosaltres el farem servir connectat a D8, així que amb un cutter tallarem la connexió a D4 i soldarem un pont al selector de D8:
![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/rgb_led_v1.0.0_1_16x9.jpg) ![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/rgb_led_v1.0.0_2_D8.jpg)
## Exemples de codi
* Utilitzant la [llibreria Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel), que podem instal·lar des del gestor de llibreries, podem provar aquest [senzill exemple](https://github.com/jorts64/kit-D1-mini/blob/master/examples/RGB_test/RGB_test.ino)
* Utilitzant la [llibreria Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) podem fer [espirals de color](https://github.com/wemos/D1_mini_Examples/blob/master/examples/04.Shields/RGB_LED_Shield/simple/simple.ino). Recordeu canviar el pin a D8.
* Utilitzant la [llibreria Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) podem fer [variacions de colors](https://github.com/jorts64/kit-D1-mini/blob/master/examples/RGB/RGB.ino). Aquest exemple és per la versió d'un solo LED, per tant només veurem el LED central encés. Recordeu canviar el pin a D8.
* Podem canviar via web el color amb un [Color_Picker](https://github.com/jorts64/kit-D1-mini/blob/master/examples/Color_Picker/Color_Picker.ino) o amb uns [slider](https://github.com/jorts64/kit-D1-mini/blob/master/examples/slider/slider.ino). Aquest exemple és per la versió d'un solo LED, per tant només veurem el LED central encés. Recordeu canviar el pin a D8.
* Aquest [semàfor](https://github.com/jorts64/kit-D1-mini/tree/master/examples/semafor_RGB_Wifi) està inspirat en el repte [#retoSemaforo](https://twitter.com/hashtag/retoSemaforo) que van llançar @dcuartielles i @lahoramaker a twitter. Podem canviar el temps per a cada fase via WiFi. 

## Enllaços
* [https://wiki.wemos.cc/products:d1_mini_shields:rgb_led_shield](https://wiki.wemos.cc/products:d1_mini_shields:rgb_led_shield)

