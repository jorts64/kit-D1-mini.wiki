Per a facilitar el prototipatge, hem afegit un seguit de components externs:
* [Arduino Pro mini com a esclau I2C](https://github.com/jorts64/I2Csapm_firmware)
* mòdul [LED RGB](https://es.aliexpress.com/store/product/RGB-Module-for-Arduino-Module-LED-Module-Full-Color-LED-Module-Tri-color-LED/1038287_32822965537.html)
* mòdul [6 LEDs](https://es.aliexpress.com/item/5pcs-DC-3-12V-6-bit-Multicolor-LED-Module-Board-for-Arduino-DUE-UNO-MEGA2560-MEGA/32275491062.html)
* mòdul [4 polsadors](https://es.aliexpress.com/item/8pcs-Push-Button-Switch-4-Keyboard-Module-key-Board-Keypad-for-Arduino-DUE-Breadboard-Leonardo-ZERO/32281455411.html)
* mòdul sensor de llum I2C BH1750FVI, encara que també està disponible al fabricant com a [shield](https://wiki.wemos.cc/products:d1_mini_shields:ambient_light_shield)
* mòdul acceleròmetre + giroscopi I2C [GY-521](https://es.aliexpress.com/store/product/GY521-GY-521-GY-521-MPU-6050-Module-MPU6050-Module-3-Axis-Analog-Gyro-Sensors-3/2349095_32880000869.html)
* mòdul [potenciòmetre](https://sites.google.com/a/iepegasoviana.cat/activitats-arduino/moduls-pcb-tires/potenciometre)
* mòdul sensor temperatura DS18B20, encara que alguns fabricants fan un [shield](https://es.aliexpress.com/store/product/1PCS-LOT-DS18B20-temperature-sensor-module-measurement-module-FOR-WeMos-D1-mini-WIFI-extension-board-learning/1525680_32822769528.html) incompatible amb I2C, en utilitzar el pin D2.
* microservo 3,7g

Per facilitar a seva connexió hem afegit una bossa amb 10 cables Dupont F-F de 5 colors diferents

## Exemples de codi
* [BH1750](https://github.com/jorts64/kit-D1-mini/blob/master/examples/BH1750/BH1750.ino) ens dona pel canal sèrie el nivell de llum en lux
* [GY-521](https://github.com/jorts64/kit-D1-mini/blob/master/examples/GY-521/GY-521.ino) ens dona les dades d'acceleració, temperatura i gir d'aquest sensor
* [I2Cscanner](https://github.com/jorts64/kit-D1-mini/blob/master/examples/I2Cscanner/I2Cscanner.ino) fa un escombrat del bus I2C i ens dona les adreces connectades