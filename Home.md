**Hardware control and measurement over the internet.**


De uiteindelijke doel van deze project is de mogelijkheid voor hardware aan te sturen via het internet. De microcontrollers wat hier gebruikt zijn de ESP32's. Aangezien dat de communicatie via de zmq library gebeurt hebben we alleen maar de mogelijkheid voor de waardes via de ESP32 te sturen. Voor boodschappen te ontvangen is de ESP32 te beperkt.

Aan 1 ESP32 is een temperatuur sensor en licht sensor verbonden. Dit stuurt zelfstandig de gegevens naar de broker onder een samengestelde bericht. Wanneer dat de temperatuur te hoog is zal de ventilator (nu in dit geval een licht) in werking treden.

Deze boodschap zal ook verstuurd worden dat de ventilator aan is. Dit onder Temperatuur>Bureau>Ventilator_staat_aan>"Waarde">. De samengestelde bericht wordt opgevangen door de client (de laptop) en ontleed.

De gebruiker heeft de mogelijkheid voor deze waardes te filteren via de cliënt code. Wanneer 1 ingedrukt wordt zal alleen de temperatuur gegeven worden onder de tag Temperatuur>Bureau>"waarde"> bij de reciever code. Hetzelfde geldt ook wanneer de gebruiker op 2 drukt voor de analoge waardes te zien van de lichtsensor. Dit onder de boodschap Licht>Bureau>"waarde">.

Ook is de mogelijkheid voor dit te doen bij de 2de ESP32 wat de temperatuur leest van de living op de gelijksvloer. Dit onder Temperatuur>Living>. Dit is te zien na commando 3. Dit is nog in productie (bootloader fout sparkfun ESP32).

Er moet niks herstart worden voor te wisselen tussen de sensoren. Dit gebeurt automatisch na indrukking. Wanneer dat de temperatuur boven de 26 graden stijgt zal de ESP32 een licht laten branden , dit kan vervangen worden door een kleine ventilator. Het zal ook de boodschap Temperatuur>Ventilator_staat_aan>"waarde"> sturen.

Voor de ventilator hardware matig aan te sturen , de client kan dan een boodschap achter de laptop doorsturen. Dit komt aan bij de raspberry pi wat het dan weer doorverstuurd naar de ESP32. De ESP32 kan wel deze boodschap ontvangen. Dit is nog in productie (kapotte sd kaart.)


