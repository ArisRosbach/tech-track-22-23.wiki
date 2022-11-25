Het is de bedoeling dat mijn project gedeployed wordt zodat deze online is te bekijken voor anderen. <br>
Hierbij kan er geen gebruik worden gemaakt van [Github pages](https://pages.github.com/) vanwege Node. <br>
Om dit project te laten werken moet er een command in Node.js woren uitgevoerd. Dit moet dus via een service geautomatiseerd worden.

## Vercel & Netlify
[Vercel](https://vercel.com/) is samen met [Netlify](https://www.netlify.com/) zo een service die dat kan. Beiden zijn gratis te gebruiken. <br>
Je kunt ze zien als een soort Plug and Play, je laad je project in en deze zal vervolgens uitgevoerd worden.

Lokaal zorgt de command `npm run dev` ervoor dat er een locale url wordt gemaakt waarin je je project op je eigen computer kunt zien. <br>
Met `npm run build` worden er een soort pakketjes voor je aangemaakt. Deze komen overeen met de bestanden die in je dist folder staan. Dit houd in dat ze beschikbaar zijn voor distributie, deze folder wil je dan ook online hosten.

Iets wat dus kan met Vercel en Netlify.

Als hobbiest en student met kleine projecten is Vercel en Netlify goed te gebruiken. Toch weet je met dit soort gratis services nooit hoelang zoiets gratis blijft. Iets om rekening mee te houden.

## Github pages
Bij GitHub heb je dus ook GitHub Pages. Met behulp van [GitHub Actions](https://github.com/features/actions) kun je daar tegenwoordig heel veel op draaien, waaronder dus Vite. Wat wordt gebruikt binnen dit project. 

Met Actions kun je allerlei acties en tests runnen. Hiervoor bestaan er al een aantal maar ook kun je je eigen workflow opzetten. <br>
Voor Vite is het nodig om je eigen script toetevoegen.

Met GitHub Actions heb je veel meer vrijheid dan bij Vercel en Netlify. <br>
Wel is het zo dat je maar een aantal acties per dag mag doen, daarna moet je ervoor betalen. Voor iemand die als hobbiest of student een klein project heeft waar die in zijn eentje aan werkt is GitHub Actions goed te gebruiken.

## Mijn Keus
Mijn voorkeur gaat naar Vercel of Netlify. <br>
Dit is omdat ze beiden GitHub ondersteunen om te deployen. Verder is het verschil tussen Vercel of Netlify niet heel groot. <br>
Omdat ik weet dat Vercel ontzetten makkelijk te gebruiken is voor mijn project heb ik die uiteindelijk gekozen (en stiekem ook omdat deze is voorgedaan in de les en dus weet ik precies welke stappen ik moet doorlopen).

### Een GitHub project deployen op Vercel
Hieronder staat beschreven welke stappen je door moet wil je zelf een project live zetten:
* Log in bij Vecel met je GitHub Account
* Voeg een nieuw project toe bij _Add New..._
* Ga door met GitHub
* Kies de repository die je live wil zetten en klik op _Import_
* Vercel ziet vervolgens automatisch welk framework er wordt gebruikt
* Daarnaast worden bij de _Build and Output Settings_ automatisch de build en install command en output directory ingevuld
* Klopt alles? Dan kun je klikken op _Deploy_

Als het goed is, is nu je project live gezet op Vercel. In mijn geval ziet dat er als volgt uit:
<p align="center">
  <img width="70%" src="https://user-images.githubusercontent.com/94171125/203956652-3c6fca45-2cd8-4ca3-8c2b-903a3a9a9dd9.png" />
</p>

## Bronnen
* https://pages.github.com/
* https://vercel.com/
* https://www.netlify.com/
* https://github.com/features/actions
* https://www.intuz.com/blog/netlify-vs-vercel-serverless-deployment-platform

