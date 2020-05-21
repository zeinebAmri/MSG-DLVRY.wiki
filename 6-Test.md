# Test
Under iteration 2 har ett test utförts på arkitekturen med hjälp av ett sekvensdiagram.
![Sekvensdiagram](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/Sekvensdiagram.png)

# Test ramverk
Under iteration 3 bestämdes att ramverket Jest och Enzyme skulle användas för att införa unit testing i projektet. Jest är ett ramverk utvecklat för att köra tester på JavaScript och passade därför perfekt till detta projekt. Enzyme är ett ramverk utformad för att testa React komponenter vilket var ett bra tillägg till jest för att testa programmet fullt ut. 

För att köra igång testerna körs kommandot npm test i terminalen. Watchman användes för att testerna skulle köras automatiskt när det skedde en ändring i koden. Figuren nedan visar hur watchman visar resultaten efter att alla tester har körts. Nu har alla fått en pass men om ett test får en fail så kommer watchman visa vilket test och vad som inte stämmer.

![Terminal](https://github.com/zeinebAmri/MSG-DLVRY/blob/master/Wikimaterial/Ska%CC%88rmavbild%202020-05-20%20kl.%2010.14.06.png)