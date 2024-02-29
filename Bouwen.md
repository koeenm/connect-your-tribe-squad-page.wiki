# Bouwen

Ik ben begonnen met een opzetje te maken van de html. De forms waarin de filters zitten en daarnaast de kaartjes van elk persoon, waar ik nu ieders naam en fotootje in heb gezet: 

``` html
  <ul>
    <% persons.forEach(person => { %>
      <li><a href="./person/<%= person.id %>"><%= person.name %></a><%= person.squad_id %>
        <img src="<%= person.avatar %>" alt="person avatar"></li>
    <% }) %>
  </ul>
```

Het handige aan werken met ejs is dat ik nu informatie uit de api, ofwel database, kan halen. Door middel van <%= person.name %> kan ik dus nu, in dit geval iedereens eigen naam ophalen uit de database. Maar ik kan hier dus ook andere informatie ophalen, zoals iedereens avatar, of achternaam bijvoorbeeld:


<img width=600 src="https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/8731f90f-e0a8-4b52-b040-5d8ab6112771">\

Ik snap alleen niet hoezo iemand heeft geschreven dat ik 21 ben want dat duurt nog wel een paar jaar

## Bouwen met node

We hebben een hele start-up gekregen om mee te werken. Omdat deze koude best heel moeilijk is, zeker om mee te beginnen. Dit zit in de server.js.


``` js
// Importeer het npm pakket express uit de node_modules map
import express from 'express'
```

Het begint met het importeren van het npm pakket 'express' uit de node modules map. 

Express is een web applicatie dat node.js ondersteund, waar wij mee werken. 

Node.js is een applicatie dat javascript op serverside kan laten draaien. Dus werkende kan krijgen. Dit betekend dus dat de applicatie (Node.js) een website kan laten draaien zonder dat deze lokaal is gemaakt. Dit kan weer helpen bij het ophalen van api's. 
Dat is in dit geval de WHOIS api. Waar alle ingevulde gegevens van alle leerlingen en docenten van de opleiding in staat.

``` js
const apiUrl = 'https://fdnd.directus.app/items'
```

In dit stukje is de link van de WHOIS api te zien. Deze link word hier gedefinieerd zodat je hier later makkelijker mee kan werken:

Daardoor kan je stukje code er zo uit zien:

``` js
  fetchJson(apiUrl + '/person/' + request.params.id).then((apiData) => {
```

In plaats van een andere, minder snel aanpassende code regel:

``` js
  fetchJson('https://fdnd.directus.app/items/person/' + request.params.id).then((apiData) => {
```

Deze regel zorgt ervoor dat de Json de informatie 'fetched' via de apiUrl (https://fdnd.directus.app/items). Het /person/ gedeelte zorgt dat de personen worden opgehaald.

En het 'request.params.id' zorgt ervoor dat er een specifiek persoon word opgehaald, op basis van de persoons id.

## Berichtjes vestuurder bouwen

#### Html gedeelte

Ik heb een functie gemaakt waar ik berichten kan versturen. Ik vond dit misschien wel het lastigste om te maken tot nu toe. Het kostte me lang het te begrijpen en nog steeds vind ik het wel lastig. 

Om te beginnen moeten we een form maken in ons ejs bestand.

``` HTML
    <form method="POST" action="/detail/<%= person.id %>>
        <input type="hidden" name="id" value="<%= person.id %>">
        <label>
            Berichtje:
            <textarea required name="bericht"></textarea>
        </label>
        <button type="submit"> Verstuur bericht </button>
    </form>
```

Je maakt dus een form met als methode "POST". Dit betekend dat de ingevoerde waarde op de site te zien word. Ook kan je in plaats van "POST", "PATCH" schrijven, wanneer je dit doet komt de ingevoerde waarde in de zoekbalk bovenin. Als dat duidelijk is uitgelegd.

#### Server.js gedeelte

Om deze berichten functie te maken moet je niet alleen in de html code schrijven, maar ook in de server.js.

Om te beginnen schrijven geven we de berichten een benaming:

``` js 
const messages = []
```

Dit zorgt ervoor dat 'messages' zichzelf definieerd. Dus in de code zou er dan 
messages staan, omdat hij zichzelf definieerd.

Vervolgens schrijven we een GET route voor de index. De index is de hoofdpagina van de website. 

``` js
// Maak een GET route voor de index
app.get('/', function (request, response) {
```

Vervolgens halen we alle personen op uit de WHOIS api met de regel waar we eerder al naar hebben gekeken:

``` js
  // Haal alle personen uit de WHOIS API op
  fetchJson('httpLs://fdnd.directus.app/items/person').then((apiData) => {
    // ?filter={"squad_id":3}
    // &sort=name
    // apiData bevat gegevens van alle personen uit alle squads
    // Je zou dat hier kunnen filteren, sorteren, of zelfs aanpassen, voordat je het doorgeeft aan de view
```

Hier kan je dus ook de regel schrijven als:

``` js
   fetchJson(apiUrl + '/person/').then((apiData) => {
```

Je kan via deze regel ook al filteren. Door achter items/person nog bijvoorbeeld ?filter={"squad_id":3} te schrijven: 

``` js
fetchJson(apiUrl + '/person/?filter={"squad_id":3}')
```

Dit zorgt er voor dat hij in plaats van iedereen op de hele opleiding te laten zien, alleen de personen uit squad 3 laat zien. Dus dat is klas 1D.

Als laatste regel van de GET route schrijf je nog:

``` js
    // Render index.ejs uit de views map en geef de opgehaalde data mee als variabele, genaamd persons
    response.render('index', {
      persons: apiData.data, 
      squads: squadData.data,
      messages: messages
    })
  })
})
```

Dit betekend dat de index.ejs uit de views map word gerenderd, en dat de opgehaalde data mee word gegeven als variabelen. In eerst instantie stond hier alleen de persons en squads. Omdat we eerst alleen die informatie op gingen halen. Maar omdat we nu ook berichten willen kunnen versturen schrijven we hier ook messages op. Zodat deze ook opgehaald worden. 

Wanneer we klaar zijn met het schrijven van de GET route is het tijd om de POST route voor de index te maken. Dit zorgt ervoor dat de berichten die je verstuurd, en hebt opgehaald uit de GET route, ook daadwerkelijk kan plaatsen op de site. Vandaar ook 'POST' route.

``` js
// Maak een POST route voor de index
app.post('/', function (request, response) {
```

Hierna moeten we een nieuw bericht toe voegen aan de messages array. Een array kan meerdere items onder een enkele variabele plaatsen.

``` js
  // Voeg een nieuw bericht toe aan de messages array
  messages.push(request.body.bericht)
```

Hierna moeteen we nog de POST afhandelen:

``` js

  // Er is nog geen afhandeling van POST, redirect naar GET op /
  response.redirect(303, '/')
})
console.log('1')
```

Dit zorgt er voor dat wanneer je een bericht hebt verstuurd je word doorgestuurd naar een andere, of dezelfde pagina. De index.ejs is '/' dus, referen we nu naar '/'.









