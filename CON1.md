Es tracta d'una configuració típica del [[Shield de connexions]] utilitzada a diversos [prototips comercials](https://github.com/jorts64/kit-D1-mini/blob/master/docs/Projectes%20kit%20D1%20R1%20-%20Full%201.pdf) dels projectes realitzats a l'aula.

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/CON1-J4.jpg) ![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/CON1-J3.jpg)

Caldrà fer alguns ponts a la placa, de forma que 
* J4 té connexions a  D5 (3/4) i D0 (4/4) amb VCC = 3,3V (2/4)
* J3 té connexió a D6 (3/3) i VCC = 5 V (2/3)

D'aquesta manera podem connectar un servo a J3 i mòduls amb entrades o sortides digitals a J4.
S'han escollit D5 i D0 per a J4 per la seva baixa col·lisió amb altres shields en els projectes considerats.   