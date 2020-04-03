# Design och utveckling
Här beskrivs kod och kodmoduler, förslag på ansvarsområden för utvecklare, utvecklingsramverk och organisation, implementationsstruktur och driftanvisningar för produkten. En mer noggrann beskrivning finns i ett Design dokument, i en Utvecklingsplan och i ett Implementations- och driftdokument.

## Utveckling av kod
- Koden utvecklas i Java Script med ramverket React och npm
- Koden kommenteras med vanliga kommentarer vid behov
- Namngivning av variabler och funktioner sker enligt CamelCase
- Namngivning av konstanter sker med stora bokstäver som skiljs med ett understreck
- Filer och filnamn namnges enligt CamelCase eller med stor bokstav i början
- Test av kod och system enligt följande, [se Test](url)
- commit och push varje gång man avslutar sitt arbete för det passet, merge till master efter gemensamt beslut i projektgruppen.
- utvecklingsordning av kod och "release"-plan

## Ansvarsområden för utvecklare
Innan design av källkoden börjar så är det bra att fundera på hur ansvars- och arbetsfördelning mellan de olika utvecklarna kan se ut. Önskan är att ha separerade kodmoduler (liten koppling mellan moduler och hög inklapsling) som kan utvecklas och testas var för sig.

Ansvarsfördelning skall/bör utnyttja strukturen i den valsa Arkitekturen men också **passa för en kommande design av koden**.

**Lägga in bild på ansvarsfördelning**

### Fil-beroenden
Filer (och paket) för kod är i analogi med arkitekturen (ger spårbarhet)

**Lägga in bild på ansvarsfördelning i filer**

### Filkataloger för kod

**Lägga in bild på fil/mapp struktur**

## Implementation i driftmiljö

## Driftanvisningar
