**Hardware control over the internet.**



De uiteindelijke doel van deze project is de mogelijkheid voor hardware aan te sturen via het internet. De microcontrollers wat hier gebruikt is is een ESP32 . Aan de ESP32 zit een temperatuur en een lichtsensor. Deze sturen de waardes van deze sensoren door via het internet naar de broker.

De gebruiker heeft de mogelijkheid voor deze waardes te filteren via de cliënt code. Wanneer 1 ingedrukt wordt zal alleen de temperatuur gegeven worden onder de tag Temperatuur>"waarde"> bij de reciever code. Hetzelfde geldt ook wanneer de gebruiker op 2 drukt voor de analoge waardes te zien van de lichtsensor. Dit onder de boodschap Licht>"waarde">.

Er moet niks herstart worden voor te wisselen tussen de sensoren. Dit gebeurt automatisch na indrukking. Wanneer dat de temperatuur boven de 26 graden stijgt zal de ESP32 een licht laten branden , dit kan vervangen worden door een kleine ventilator. Het zal ook de boodschap Temperatuur>Ventilator_staat_aan>"waarde"> sturen.


