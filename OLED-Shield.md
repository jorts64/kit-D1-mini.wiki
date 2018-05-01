Aquest mòdul porta un display gràfic OLED de 64x48 pixels mitjançant el protocol I2C (D1 SCL, D2 SDA).

Les primeres versions del kit fan servir la [versió 1.1.0](https://wiki.wemos.cc/products:retired:oled_shield_v1.1.0). Els darrers kits fan servir la [versió 2.0.0](https://wiki.wemos.cc/products:d1_mini_shields:oled_shield), que inclou dos polsadors de connexió configurable (per defecte D3 i D4). 

![OLED shield](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/225-935-thickbox.jpg)

## Exemples de codi
* Els millors resultats els he aconseguit amb la [llibreria Sparkfun Micro OLED](https://github.com/sparkfun/SparkFun_Micro_OLED_Arduino_Library), encara que ha calgut un [exemple modificat](https://github.com/jorts64/kit-D1-mini/blob/master/examples/OLED/OLED.ino) configurat per a I2C i amb alguns canvis per a evitar problemes amb el WatchDog

## Enllaços
* [https://wiki.wemos.cc/products:d1_mini_shields:oled_shield](https://wiki.wemos.cc/products:d1_mini_shields:oled_shield)
* [http://robotpersonal.es/product.php?id_product=225](http://robotpersonal.es/product.php?id_product=225)