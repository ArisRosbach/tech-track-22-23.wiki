Tijdens mijn [brainstorm sessie en online onderzoek](https://github.com/ArisRosbach/tech-track-22-23/wiki/Brainstorm-&-Research) ben ik tot de conclusie gekomen om mijn eigen API te maken. <br>
Hiervoor heb ik gebruik gemaakt van https://github.com/benborgers/opensheet waarin stap voor stap staat beschreven wat de bedoeling is als je een Google Sheet wilt omzetten naar een API.

## Google Sheet
Ik heb dus een Google Sheet gemaakt die een header row heeft. <br>
Daarbij is hij openbaargemaakt, dus iedereen met de link kan de Sheet bekijken.

https://docs.google.com/spreadsheets/d/1JTKk5zpB87MaeZzYJUnTSX2IsuHyLa8JF_l79Svn9P4/edit?usp=sharing 

De Google Sheet heb ik gevuld met alle Attracties in Disneyland Paris. Daarnaast heb ik allerlei meta data ingevuld. Bij de kolommen Duur en Capaciteit ontbreken er soms data. Dit is omdat de informatie dan niet van toepassing is. <br>
Omdat ik veel gekopieerd en geplakt heb, is de data niet erg consistent/schoon, een leuke uitdaging dus om daar mee aan de slag te gaan. 

## Bronnen Disneyland
-	https://www.disney-magic.be/activiteiten/entertainment/attracties/
-	https://www.disneylandparis.com/nl-nl/attracties
-	https://en.wikipedia.org/wiki/Disneyland_Paris#Attractions 
-	https://en.wikipedia.org/wiki/Star_Wars_Hyperspace_Mountain 
-	https://disney.fandom.com/wiki/Disneyland_Paris 

## API maken
Nadat ik mijn Google Sheet heb gemaakt en ingevuld met alle data die ik wil hebben, kan ik dit gaan omzetten naar een API. 

Wat ik daarvoor moet doen is de id van mijn document kopiëren en de naam van de tab onthouden. <br>
Vervolgens zet ik deze op de volgende manier neer: <br>
`https://opensheet.elk.sh/spreadsheet_id/tab_name `

In mijn geval wordt dit als volgt: <br>
`https://opensheet.elk.sh/1JTKk5zpB87MaeZzYJUnTSX2IsuHyLa8JF_l79Svn9P4/DisneylandParis`
