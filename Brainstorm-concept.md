Nu ik mijn eigen API heb gevuld met data van de attracties in Disneyland Paris, is het tijd om te gaan nadenken wat voor data visualisatie ik wil gaan maken. <br>
Het is de bedoeling dat je een interactieve visualisatie maakt. <br>

## Ideeën
In mijn API kan ik veel werken met cattegorieën. Een attractie kan van het zelfde soort zijn of van hetzelfde type. Maar ook kan het zich in het ene park of in het andere park bevinden. Sterker nog, het kan zich in een bepaald gebied binnen het park bevinden. <br>
Ook heb ik te maken met de duur van een attractie, getallen waar eventueel mee te rekenen valt. Er was zelf informatie te vinden over de capaciteit van de attracties, dit zouden eventueel ook getallen kunnen zijn waarmee gerekend kan worden. <br>

Inspiratie genoeg dus, dus dan kijken naar wat je allemaal met D3.js kunt maken. Als je kijkt bij de [D3 galerij](https://observablehq.com/@d3/gallery) op observablehq.com is er eigenlijk al snel de conclusie te trekken dat alles wat ik zou willen kan.

## Voorbeelden
Ook ben ik een beetje gaan rondkijken naar bestaande datavisualisaties. Ik heb er een aantal kunnen vinden die mij inspireren:
* https://vasturiano.github.io/treemap-chart/example/flare/
* https://www.dropbox.com/s/ipqlth27lbiykbd/companies-disney-owns.jpg?dl=0
* https://podio.com/site/creative-routines
* https://betfy.co.uk/internet-realtime/
* https://touringplans.com/blog/wdw-attraction-wait-times-a-visual-representation/

## Voorkeur
Mijn voorkeur gaat al snel uit naar een treemap. Een visualisatie die interactief kan zijn en goed valt vorm te geven, denk ik. <br>
Als snel komt het idee tot stand om met de gebieden van de parken te werken. Alle attracties bevinden zich in een gebied dus is het leuk om te kijken hoeveel en welke je kunt vinden op welke plek in Disneyland Paris.

Dus wat gaat het worden:
* Een treemap
* Gebaseerd op aantal attracties per gebied
* De treemap is zoomable
* Een geüpdatet treemap gebaseerd op duur van elke attractie

## Vormgeving
Ik ben een beetje gaan rond kijken op [Pinterest](https://nl.pinterest.com/ArisRosbach/tech-track-22-23/) om inspiratie te krijgen:
<p align="center">
  <img width="80%" src="https://user-images.githubusercontent.com/94171125/204502074-22a4f1b3-e193-477a-8bbd-f979d6ac7537.png" />
</p>

### concept
Mijn focus ligt vooral op het maken van een werkende treemap met D3. Toch is het fijn om een soort houvast te hebben aan wat ik wil gaan maken. <br>
Wat ik voor nu in mijn hoofd heb is te zien op de onderstaande schets:
<p align="center">
  <img width="80%" src="https://user-images.githubusercontent.com/94171125/204504897-ac231acb-a3cc-4994-9210-f07fd184bc6b.png" />
</p>