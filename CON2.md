Es tracta d'una configuració típica del [[Shield de connexions]] utilitzada a diversos [prototips comercials](https://github.com/jorts64/kit-D1-mini/blob/master/docs/Projectes%20kit%20D1%20R1%20-%20Full%201.pdf) dels projectes realitzats a l'aula.

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/CON2-J4.jpg) ![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/CON2-J3.jpg)

Caldrà fer alguns ponts a la placa, de forma que 
* J4 té connexions a  D1 (3/4) i D2 (4/4) amb VCC = 3,3V (2/4)
* J3 té connexió a A0 (3/3) i VCC = 3,3 V (2/3)

D'aquesta manera podem connectar mòduls I2C a J4 (SCL/D1 a 3/4 i SDA/D2 a 4/4, 3,3V a 2/4, GND a 1/4) i sensors analògics a J3 (A0 a 3/3, 3,3V a 2/3, GND a 1/3)   