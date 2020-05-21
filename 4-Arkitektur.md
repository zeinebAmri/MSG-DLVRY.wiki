# Arkitektur
Syfte för denna wiki-sida att ge en omfattande arkitektonisk översikt över hela systemet, med hjälp av ett antal olika arkitektoniska vyer för att skildra olika aspekter av systemet. Avseendet är att fånga och förmedla de betydande arkitektoniska beslut som har fattats i systemet. En mer noggrann beskrivning finns i ett Arkitektur-dokument.  

### Projekt
Vårt projekt går ut på att med hjälp av en meddelande-applikation skicka ett meddelande till Google's firebase realtime database som sedan visuellt ska displays på vår display-applikation. 

### Applikation
- Vi använder React och Node.js
- Arkitekturen av applikationen görs i HTML
- Designen av applikationen görs i CSS 

### Arkitekturmål och begränsningar
1.	Komponenterna måste vara sammankopplade i realtid så att användaren kan skriva in sitt meddelande och det 
        visas direkt på displayen. 
2.	Meddelande-applikationen måste vara tillgängligt för användaren. 
3.	Display-applikationen måste vara tillgänglig för användaren och andra intressenter som kan komma att 
        behöva åtkomst till meddelandet. 
4.	Meddelande-applikationen måste vara anpassad efter användarens behov och mål. 
5.	Display-applikationen måste hostas av en tillförlitlig aktör.
6.	Meddelande-applikationen måste hostas av en tillförlitlig aktör.
7.	Databasen måste finnas hos en tillförlitlig aktör. 


### Konceptmodell 
![Konceptmodell](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/Arkitekturmodell%20(3).png)

1.	Användaren går in på meddelande-applikationen som hostas av IBM Hosting och skickar ett meddelande. 
2.	Webbservern tillhandhåller webbsidan meddelande-applikationen.
3.	Meddelande-applikationen skickar en förfrågan om uppkoppling till databasen. 
4.	Meddelandet skickas in i databasen som är uppsatt via Google Firebase realtime database. 
5.	Display-applikationen skickar en förfrågan om uppkoppling till databasen.
6.	Meddelandet skickas från databasen till display-applikationen som hostas av IBM Hosting.
7.	Webbservern tillhandhåller display-applikationen. 
8.	Intressenter kan kolla på meddelandet via display-applikationen. 

### Klassdiagram
![Klassdiagram](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/Class%20diagram%20(1).png)

Ovan visas ett diagram på hur den interna strukturen för varje specifik komponent ser ut. Meddelande-applikationen använder sig av många fler filer än display-applikationen detta därför att det är en applikation med fler sidor, meddelande-applikationen är mer utformad som en vanlig hemsida bestående av flera sidvyer för användaren att bläddra mellan. Medan display-applikation endast består av en sidvy. Projektgruppen har använt sig av ramverket React och verktyget Node.js. React är ett ramverk som medlemmar i projektgruppen tidigare använt sig av. Det är lätthanterligt och har en bra testmiljö. Projektgruppen har byggt upp .js filer för varje sidvy som ska visas på hemsidan samt några fåtal andra filer för att få det funktionella att fungera. Det finns även .css filer för designen, det visuella som användaren ser, även kallat gränssnitt.

### 4+1 arkitektonisk modellvy
![arkitektonisk-modellvy](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/4%2B1%20modellvy.png)

#### Logisk vy
Arkitekten har lagt stor vikt på att analysera och implementera smarta designval för att få användarvänligheten så bra som möjligt. Detta har lett till att applikationerna har hög funktionalitet vilket gynnar både användare och intressenter. 

#### Processvy
Integrationen har varit lätthanterlig då projektgruppen har använt sig av modeller, diagram och UseCases inför varje implementation. Detta för att minimera risker och ha en så bred förståelse för implementationen som möjligt. Skalbarheten för systemet har definitivt sårbarheter då endast en användare kan skriva in ett meddelande i taget vilket inte lagras om meddelandet skulle skrivas över. Det är inte heller möjligt för flera användare att skriva meddelande samtidigt utan de skulle skriva över varandras meddelande. Detta skulle kunna lösas med ett inlogg så att varje meddelande kopplades ihop med respektive användare. 

Prestandan för applikationerna anses hög då projektgruppen lagt ner mycket tid på väldefinierade designval. Applikationerna hostas även hos en tillförlitlig aktör IBM Cloud, vilket gör att riskerna minskar. 

#### Utvecklingsvy
Det funktionella i systemet såsom uppkoppling av databas har letts av konstruktion- och utvecklingsansvarig. Projektet har använt sig av ramverket React och verktyget Node.js detta var ett gemensamt beslut i projektgruppen. 
4.2.4	Fysisk vy
Applikationen är öppen för alla användare som har tillgång till URL:ena. Eftersom URL:ena inte har specifikt enkla namn är risken låg att det skulle komma in obefogade användare, men det är ingenting som kan uteslutas. Toleransen för felhantering på applikationerna är hög då både applikationerna har ett specifikt syfte. Syftet att skicka ett meddelande som sedan displays på en annan applikation är precist. Allt innehåll som finns är konstruerat för att detta syfte ska uppnås. 

####  Scenarios 
Kontentan av alla ovanstående beskrivningar leder fram till att systemet som implementerats är ett skräddarsytt projekt vars enda mål är att uppfylla kravspecifikationen. Det finns risker med systemet vid uppskalning, men eftersom detta är ett skolprojekt med begränsad tid kan inte åtgärder för alla risker implementeras. Projektet är uppbyggt på ett sätt som är lätthanterligt för användare och potentiella intressenter. Det är även ett lätthanterligt system för medlemmarna i projektgruppen och varje individ kan självmant lägga till funktioner. Sammanhållningen av komponenter i systemet är enkelt och uppbyggt utifrån modeller och UseCases för att få en så smidig implementation som möjligt. 

### UI 
Projekt har tagit hänsyn till färger, ljus, kontraster, typsnitt, formatering och bilder för att användaren ska få en så behaglig upplevelse som möjligt när den besöker applikationerna. Målet var att försöka få applikationernas utseende att ge en bra känsla för användaren. 

### UX
Projektgruppen har analyserat användarupplevelsen. Användarupplevelsen är högst relevant för projektet då projektets bas är en applikation. Analyserna som gjorts har lett till en del olika åtgärder på applikationen allt för att användaren enkelt ska kunna navigera sig och nå sina mål med applikationen. 


### Användningsfallsmodell (kod)
![UseCaseCode](https://github.com/Missmountainvalley/MSG-DLVRY/blob/master/Wikimaterial/UC%20code.png)


