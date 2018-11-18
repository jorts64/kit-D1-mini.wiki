A l'hora de passar del prototip de desenvolupament o viabilitat al prototip de comercialització un dels problemes que em vaig trobar al llarg del curs 2017-18 va ser la connexió de maquinari extern.
La placa triple amb el seus pins mascle al 3r bloc facilita molt aquesta connexió al prototip de desenvolupament, en el qual els alumnes comproven la distribució correcta de pins i desenvolupen els programes de control.

Però al passar al prototip de comercialització, on els alumnes minimitzen el cost del producte i dissenyen una capsa amb la impressora 3D, l'única solució  a l'abast era l'ús de plaques de prototips per posar els connectors al maquinari extern. Aquesta és una solució lenta i, de vegades, complicada, ja que cal dissenyar aquesta placa i soldar-la correctament.

Per tot això a l'estiu del 2018 el meu nebot Javier i jo vam dissenyar i enviar a fabricar a Xina un shield de connexions configurable:

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/JORTS-CON-J4s.jpg) ![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/JORTS-CON-J3s.jpg)

A la cara superior (TOP) podem configurar el connector J4 de 4 pins, i a la cara inferior (BOT) el J3 de 3 pins. Per a cada senyal podem, a la cara superior, afegir una resistència de pull-up o pull-down.

## Connector J4 (TOP)

* pin 1: GND (indicat amb un quadrat)
* pin 2: VCC. Cal fer un pont entre 3.3V o 5V i el pad central per seleccionar aquest voltatge
* pin 3: podem escollir entre D0, D1, D5 o D7. Cal fer un pont entre el pad corresponent i el pad central
* pin 4: podem escoliir entre D0, D2, D6 o D8. Cal fer un pont entre el pad corresponent i el pad central

## Connector J3 (BOT)

* pin 1: GND (indicat amb un quadrat)
* pin 2: VCC. Cal fer un pont entre 3.3V o 5V i el pad central per seleccionar aquest voltatge
* pin 3: podem escollir entre A0, D0, D2, D4, D5, D6, D7 o D8. Cal fer un pont entre el pad corresponent i el pad central

## Resistències de pull-up o pull-down (TOP)

Per a cada senyal podem posar una resistència si ens interessa fixar un valor per defecte a aquest senyal.
* Si la resistència arriba al forat indicat per un quadrat serà un pull-down (valor per defecte 0V)
* Si la resistència és una mica més curta i connecta al forat indicat per un cercle serà un pull-up (valor per defecte VCC per a aquest connector)

A continuació podeu veure un exemple real d'aplicació. Uns alumnes meus necessitaven per a un prototip de comercialització del seu treball de recerca un connector per a l'entrada analògica A0. Amb aquest shield el van tenir funcionant en 5 minuts: 

![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/JORTS-CON-J4r.jpg)  ![](https://github.com/jorts64/kit-D1-mini/blob/master/wiki-img/JORTS-CON-J3r.jpg)







 