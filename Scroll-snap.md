## What is it?
Scroll snap is een manier die je kunt gebruiken voor storytelling. <br>
Je zorgt, op verschillende manieren, dat een gebruiker door een verhaal heen kan scrollen waarbij het scherm op een bepaalde manier in beeld komt. Een manier die jij hebt vast gesteld. Dus je gebruiker scrolt door je project en daarbij heb jij ervoor gezorgd dat deze naar een volgend punt gaat.
Hierbij kun je zelf kiezen hoe strikt dit scrollen snap gebeurt. <br>
In de afbeelding hieronder zie je daar een goed voorbeeld van, wanneer een gebruiker naar het volgende blok scrolt zal het blauwe punt altijd in het midden te zien zijn.
<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/94171125/201875065-5d60bee7-6f2e-485e-baa7-0ce30ce3930e.png" />
</p>


## How
Je hebt een overflow nodig om scroll snap points te maken <br>
Dit kan door Clipping, Horizontal scroll, Vertical scroll, Block en Inline. <br>
Maar ook kan het zowel horizontaal als vertical.

### The basics van Scroll snap
```
/* for the scroll port */
scroll-snap-type: x proximity;
scroll-snap-type: y mandatory;

/* for scroll items */
scroll-snap-align: start || center || end;
```

### Varianten
Maar naast de basics heb je ook andere varianten van de scroll snap. 
Hier een paar uitgelegd:
* Matrix &rarr; `scroll-snap-type: both madatory;` <br>
Laat je gebruiker zowel naar boven en onder als zowel links naar rechts scrollen
* Snap Stop &rarr; `scroll-snap-stop: always;` <br>
Daarbij is elke child belangrijk dus stopt het bij elke item
* Single Snap &rarr; `& > :nth-child(5)` <br>
Je geeft aan dat er alleen kan worden gesnapt naar het 5e item
* Inderect Snap &rarr; `& > .some > .nested > .child` <br>
Er wordt gesnapt naar een item in een item, die komt dan in het midden te staan
* Trapping Scroll &rarr; `overscroll-behavior: contain;`

### Looks
* Scroll padding &rarr; toe te passen op de scroll port
* Scroll margin &rarr; toe te passen op de scroll items
* Scroll Into View &rarr; je kunt een element targeten, op die manier kan een gebruiker altijd terug bij een bepaald item komen
* Snap After Layout &rarr; een item blijft altijd in het midden, ook wanneer je je scherm bijvoorbeeld draait
* In View &rarr; wanneer een item in scrollport is, kun je een class toevoegen
* Overscroll Effect &rarr; met een onzichtbaar item die niet snapable is kun je het laten lijken dat een gebruiker bij het eind is gekomen


## Ideas
Scroll snap geeft dus heel veel mogelijkheden voor het vertellen voor het verhaal.<br>
Een aantal ideeën die ik zou kunnen toepassen voor mijn project is een soort begin scherm waarop een grootte titel staat, en wanneer je scrolt kom je als gebruiker bij mijn treemap. Iets leuks wat daarbij zou kunnen passen is dat de tekst anders meebeweegt dan de pagina zelf. <br>
Ook vind het Matrix idee erg leuk, maar aangezien ik een zoomable treemap maak zou ik nog niet zo goed weten hoe ik dat zou kunnen toepassen. Mischien mijn bronnen weergeven?


## Bronnen
[Oh Snap | Adam Argyle](https://www.youtube.com/watch?v=34zcWFLCDIc) <br>
[Oh Snap That Scroll Control](https://oh-snap.netlify.app/)