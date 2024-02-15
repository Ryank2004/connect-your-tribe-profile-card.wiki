# 👋🏼 Hi!

Welkom op de wiki van mijn repository. Hier zal ik alles loggen over het verloop van de opdracht.
Deze wiki heeft een iteratieve structuur. Dit houd in dat ik alle dev-lifecycles chronologisch noteer.
Ik noteer per cyclus. Vaak doorlopen we elke week één cyclus door de code-reviews die zich vrijdag plaatsvinden.


## Cyclus 1 - 5/2/2024

### Analyseren 

In de analyse fase moet ik uitzoeken hoe ik NodeJS installeer en toepas.

1. De eerste stap is NodeJS downloaden. Ik heb versie 20.11.0 gedownload de website van [NodeJS](https://nodejs.org/en).
2. Daarna heb ik de leertaak geforked en geopend in VScode.
3. Na alles in VScode te hebben staan opende ik mijn terminal met ``` ^` ```. Door het commando ``` npm install ``` uit te voeren. Daarmee installeer ik express inclusief alle afhankelijkheden.
4. Met ``` npm start ``` start ik het voorbeeld op van het visitekaartje. Dan komt er een melding te staan over het opstarten van de server: Application started on http://localhost:8000/, deze url open ik in de browser.
5. Nu heb ik gezien dat het werkt. Ik gebruik ``` ^c ``` om de huidige taak te stoppen en weer controle te krijgen.

### Bouwen

In de bouwfase zet ik mijn eerdere visitekaartje over naar Node.

1. Ik heb als eerste mijn stylesheet en content overgezet naar mijn Node code.
2. Ik begreep gelijk hoe ze de HTML hadden opgesplitst. Ik heb de HTML van mijn visitekaartje opgesplitst en overgezet. <br>

```html 

<%- include('./partials/head') %>

```

Met deze HTML verbind je eigenlijk de andere HTML files.


### Testen

In de testfase kijk ik kort of mijn visitekaartje nu werkt met Node.

1. Ik start mijn visitekaartje op door in de terminal ``` npm start ``` uit te voeren. Daarna open ik de [localhost](http://localhost:8000/) en krijg mijn werkende visitekaartje te zien.
2. Na alles gecheckt te hebben zet ik mijn server uit door ``` ^c ``` in te voeren.

### Evaluatie

Tijdens de presentatie over NodeJS schrok ik een klein beetje, maar had ik er ook wel zin in. Ik had niet verwacht dat ik dit zo snel begreep. Ik ben erg tevreden over de eerste stap met NodeJS en ben benieuw wat nog zal komen.

## Cyclus 2 7/2/2024

### Analyseren

We moeten ons visitekaartje opnieuw ontwerpen. We gaan hiervoor de data gebruiken uit de whois FDND API.
Ik wil niet teveel knutselen met mijn visitekaartje, dus ik zal meer kijken naar het verwerken van de data.

### Ontwerpen

Ik heb een ontwerp getekend voor een paar nieuwe kleuren en een nieuwe achterkant. Op de achterkant zal de informatie komen te staan uit de database. Het jammere is dat ik mijn ontwerp ben vergeten op school en nu niet hier in kan zetten. Het is gelukkig een simpel design dat ik uit mijn hoofd kan maken.

### Bouwen

Voor het bouwen heb ik dus wat CSS aangepast voor wat nieuwe kleuren. Ook heb ik een nieuwe font er ingezet. 
Allemaal niet super spannend. Het koppelen van de data heb ik als volgt gedaan:

```HTML 

<div class="card">
    <div class="front">
          <h1><%= name %> <%= surname %></h1>
              <p>Frontend designer en developer</p>
    <div class="front-image-container">
       <img src="<%= avatar %>" alt="profielfoto"> 
    </div>
  </div>

```

Normaal schrijf je data.name maar dat hoeft in mijn code niet. Dit komt door deze regel code:
```const { data } = await fetchJson('https://fdnd.directus.app/items/person/20')```
Door { } om data te zetten hoef je dit niet meer in je HTML te gebruiken. Erg handig.

### Integreren 

Als met een server werkt zoals NodeJS kan je je website niet via Github Pages live zetten. Dit moet via Cyclick.
Op de website van Cyclick heb ik mijn Github account gekoppeld en kon ik kiezen welke repository ik live wou zetten. Na er een gekozen te hebben maakt Cyclick een live URL aan. Nu kan ik ook pushen op Github en word het gelijk aangepast op de Cyclick link.








