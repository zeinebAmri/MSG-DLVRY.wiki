# Design och utveckling
Här beskrivs kod och kodmoduler, förslag på ansvarsområden för utvecklare, utvecklingsramverk och organisation, implementationsstruktur och driftanvisningar för produkten. En mer noggrann beskrivning finns i en Utvecklingsplan.

## Utveckling av kod
- Koden utvecklas med ramverket React, Node.js och npm
- Koden skrivs i språken JavaScrip, HTML och CSS
- Koden kommenteras med "//" eller "/*...*/" kommentarer vid behov
- Namngivning av varabler, funktioner mm sker enligt:
  - Variabler namnges enligt CamelCase
  - Funktioner namnges enligt CamelCase.
  - Konstanter namnges med stora bokstäver där orden skiljs med ett understreck.
  - Klasser namnges enligt PascalCase [2].
  - Filer namnges enligt CamelCase eller PascalCase.
- Test av kod och system enligt följande, [se Test](https://github.com/Missmountainvalley/MSG-DLVRY/wiki/6-Test)
- Commit och push sker varje gång man avslutar sitt arbete för det passet, merge till master efter gemensamt beslut i projektgruppen.

### Fil-beroenden
Filerna i meddelande applikationen har beroende enligt följande bild:
![Strukturdiagram](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/Strukturdiagram.png)

Filerna i display applikationen har beroende enligt följande bild:
![Strukturdiagram2](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/Strukturdiagram_%20display.png)

Meddelande webbsidans sidor kommunicerar enligt följande bild:
![meddelande sida](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/Strukturdiagram%20-%20Page%202.png)


### Filstruktur
Filstrukturen över root mappen i GitHub

![root map](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/mappar.png)

Filstrukturen över webbapplikationerna. Meddelande applikationen visas som exempel.

![filestructure](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/map.png)


## Ansvarsområden för utvecklare
Ina och Amanda är ansvariga för funktionaliteten på meddelande webbapplikationen.

Jasmine är ansvarig för utseende och användar vänlighet på webbapplikationerna.

Zeineb är ansvarig för IBM Cloud och display applikationen.

Cornelia är ansvarig för att skapa och implementera automatiska tester i koden.

Nya ansvarsområden tilldelas löpande i projektet.


## Implementation i driftmiljö
Implementation sker varje gång kod pushas till GitHub. Meddelande webbsidan och display applikationen hostas av IBM Cloud med en databas på Google Firebase. En ny deploy av webbapplikationerna sker varje gång något pushas till master grenen i GitHub.

## Driftanvisningar
För att köra webbsidan lokalt krävt npm.

Kör kommandon:

npm install

npm start

Webbsidan ligger uppe på IBM Cloud.[Länk](https://simple-toolchain-20200323152203982.eu-gb.mybluemix.net/)