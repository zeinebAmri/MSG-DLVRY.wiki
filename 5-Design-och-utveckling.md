# Design och utveckling
Här beskrivs kod och kodmoduler, förslag på ansvarsområden för utvecklare, utvecklingsramverk och organisation, implementationsstruktur och driftanvisningar för produkten. (En mer noggrann beskrivning finns i ett Design dokument, i en Utvecklingsplan och i ett Implementations- och driftdokument.)??

## Utveckling av kod
- Koden utvecklas i Java Script med ramverket React och npm
- Koden kommenteras med vanliga kommentarer vid behov
- Namngivning av variabler och funktioner sker enligt CamelCase
- Namngivning av konstanter sker med stora bokstäver som skiljs med ett understreck
- Filer och filnamn namnges enligt CamelCase eller med stor bokstav i början
- Test av kod och system enligt följande, [se Test](https://github.com/Missmountainvalley/MSG-DLVRY/wiki/6-Test)
- Commit och push sker varje gång man avslutar sitt arbete för det passet, merge till master efter gemensamt beslut i projektgruppen.

## Ansvarsområden för utvecklare
Ina och Amanda är ansvariga för funktionaliteten på webbapplikationen.

Jasmine är ansvarig för utseende och användar vänlighet på webbapplikationen.

Zeineb är ansvarig för IBM Cloud och IoT displayen.

Cornelia är ansvarig för att skapa och implementera automatiska tester i koden.

Nya ansvarsområden tilldelas löpande i projektet.

### Fil-beroenden
Filerna har beroende enligt följande bild:
![Strukturdiagram](https://github.com/Missmountainvalley/MSG-DLVRY/blob/master/Wikimaterial/Strukturdiagram.png)

### Filkataloger för kod
![filestructure](https://github.com/Missmountainvalley/MSG-DLVRY/blob/master/Wikimaterial/filestructure.png)

## Implementation i driftmiljö
Implementation sker varje gång kod pushas till GitHub. Webbsidan hostas av IBM Cloud med en databas på Google Firebase och en display på Watson IoT på IBM.

## Driftanvisningar
För att köra webbsidan lokalt krävt npm.

Kör kommandon:

npm install

npm start

Webbsidan ligger uppe på IBM Cloud.[Länk](https://simple-toolchain-20200323152203982.eu-gb.mybluemix.net/)