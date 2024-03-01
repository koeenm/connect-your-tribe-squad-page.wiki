# Analyse

Elke frontender van FDND staat in een database die te bereiken is via de API op whoisfdnd.nl. Samen met Jesse en Yu-Jing ga ik een website ontwerpen en maken zodat we met elkaar in contact kunnen blijven. Op deze site is het de bedoeling dat je kan filteren en sorteren, zodat je gerichter kan zoeken naar personen.

Ik ga verschillende ideeen en schetsen bedenken voor deze website. Met deze website wil ik op een (interactieve) manier mede-studenten kunnen opzoeken, gegevens bekijken, een student pingen, een vraag kunnen stellen, of iets anders. 

We werken allemaal verschillende ideeen uit met Node en JSON en daarna kiezen we het beste, mooiste of leukste ontwerp.

We hebben eerst in groepjes bedacht en geleerd wat goede organisatiesystemen zijn. Er zijn hier twee categorieen voor. Je hebt een exacte catogerie, wat bijvoorbeeld alfabetisch, chronologisch of numeriek kan zijn. En je hebt een ambigue catogerie; dit is een stuk breder en bevat bijvoorbeeld een doelgroep, onderwerp of een metafoor. 

### Eerste 'oplevering'

Na een week hebben we met zijn drieen ons werk gedeelt met elkaar. We moesten hieruit besluiten wat we goed vonden werken en wilden behouden. En dingen die we wilden schrappen. 

Jesse liet zijn visitekaartje layout zien en dat was wel een prima overzichtje voor een kaart. Wel vonden Yu-Jing en ik dat de bio achterwege mocht blijven aangezien dit te veel ruimte in beslag ging nemen. Dus hebben we besloten dat beter op de detail pagina te houden.

Ik had bedacht een output te maken waar te zien is welke filters je hebt ingeklikt. Dit was iets te complex om te realiseren dus hebben we besloten dat dit niet een vereiste was.

### Werken met Node, Express en EJS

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

De param in dit stukje code is de gerefereerde id waar ik op heb geselecteerd in dit voorbeeld. Dus als ik een id wil refereren zorgt de params ervoor dat alle data daarvan word opgehaald.

EJS staat voor Embedded Javascript. Dit betekend dus je javascript in een html document kan schrijven, of andersom. 



