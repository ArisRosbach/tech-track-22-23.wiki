Je wilt zorgen dat een verhaal bij een lezer overkomt.

**Waarom?**
* Het is een goede manier om mensen te verbinden
* Het blijft bij mensen hangen

**Hoe?**
* Uitleggen waarom
* Inspelen op emotie
* Houd het simpel
* Creëer verwachting
* Gebruik nieuwsgierigheid

## Transitions
Met transities kun je vertellen dat iets van A naar B moet.

Voordelen:
* We gebruiken het om te switchen tussen states (hover, focus, etc)
* Het is toe te passen op veel CSS properties
* Het is de meest memory efficiënte manier om te animeren

Nadelen:
* Het heeft user input nodig

## CSS keyframes
Met een keyframe kun je punten definiëren op een soort tijdlijn.

Voorbeeld in css: <br>
```
@keyframes turn {
  0% {
    transform: rotate(0deg);
  },
  100% {
    transform: rotate(360deg);
  }
}
```


Als je geen volledige controle nodig hebt over je animatie is dit heel handig.<br>
Want is de animatie eenmaal begonnen, dan heb je er verder geen controle meer over.

## JS animations
Met JavaScript animaties behoud je alle controle en flexibiliteit.

Library: [GreenSock](https://greensock.com/)

Hiermee kun je eenvoudig, gecompliceerdere animaties maken. <br>
Het voordeel is dat je een tijdlijn kunt toevoegen, waardoor je meerdere animaties achter elkaar kunt afspelen en voorwaardes kunt toevoegen.
