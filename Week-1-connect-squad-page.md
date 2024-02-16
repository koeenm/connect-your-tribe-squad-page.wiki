# Analyse

Elke frontender van FDND staat in een database die te bereiken is via de API op whoisfdnd.nl. Samen met Jesse en Yu-Jing ga ik een website ontwerpen en maken zodat we met elkaar in contact kunnen blijven. Op deze site is het de bedoeling dat je kan filteren en sorteren, zodat je gerichter kan zoeken naar personen.

Ik ga verschillende ideeen en schetsen bedenken voor deze website. Met deze website wil ik op een (interactieve) manier mede-studenten kunnen opzoeken, gegevens bekijken, een student pingen, een vraag kunnen stellen, of iets anders. 

We werken allemaal verschillende ideeen uit met Node en JSON en daarna kiezen we het beste, mooiste of leukste ontwerp.

# Ontwerpen

<img width=600 src="https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/f7ec96dd-4cbb-4d39-94fe-3421a2ec0b1d">

<img width=600 src="https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/8ce8d22b-4c4c-4728-956e-c896f30c2a37">
<img width=600 src="https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/ee3ecdcb-d5ee-4f86-a6f1-d9edd1f76a80">

<img width=600 src="https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/24bbaa9b-1c11-44fb-9807-3954e61a87c8">

<img width=600 src="https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/4811ac43-2b30-4385-ba98-8e68c1a16e14">

# Bouwen

Ik ben begonnen met een opzetje te maken van de html . De forms waarin de filters zitten en daarnaast de kaartjes van elk persoon, waar ik nu ieders naam en fotootje in heb gezet: 

``` html
  <ul>
    <% persons.forEach(person => { %>
      <li><a href="./person/<%= person.id %>"><%= person.name %></a><%= person.squad_id %>
        <img src="<%= person.avatar %>" alt="person avatar"></li>
    <% }) %>
  </ul>
```

# Integreren

# Testen

Op de laatste vrijdag voor de vakantie hebben we met zijn drieen gezeten om te bespreken wat we volgende keer anders gaan doen. We hebben gekeken naar de visitekaartjes en Jesse had wel een goede indeling, waar hij samen met Sanne had gekeken hoe ze het beste de informatie van de mensen kan tonen.

Zo ziet een kaartje er dan uit:

``` html
  <ul>
    <% persons.forEach(person => { %>
      <li>
        <dl>
          <dt>Naam</dt>
          <dd><a href="./person/<%= person.id %>"><%= person.name %></a></dd>
          <dt>Achternaam</dt>
          <dd><%= person.surname %></dd>
          <dt>Squad</dt>
          <dd><%= person.squad_id %></dd>
          <!-- <dt>Bio</dt> -->
          <!-- <dd><%= person.bio %></dd> -->
        </dl>
        <img src="<%= person.avatar %>" alt="">
      </li>
    <% }) %>
  </ul>  
```

Dit is wel iets geavanceerder dan de mijne die ik op dit moment heb. 
Yu-Jing kwam daarbij wel met het idee om de bio weg te halen op het kaartje, en deze in de persons.ejs te zetten. Wat er voor zorgt dat de bio alleen zichtbaar is wanneer je op het kaartje hebt geklikt.

Wanneer je op het hamburger icoontje klikt, rechtsboven, dan klapt het filter- en sorteer menu open dat aan de linkerzijde staat.

Ook willen we er voor zorgen dat we realistisch behaalbare doelen zetten om (grote) tegenslag te voorkomen.
Bijvoorbeeld, wanneer je op een filter klikt, dan komt die filter als output onder de heading te staan, zodat je feedback krijgt dat die filter is geactiveerd, en je via daar de filter weer weg kan klikken. Dit is alleen misschien nog eventjes wat te complex.

![Team canvas Koen, Jesse en Yu-Jing](https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/db9f2725-39ea-4853-a1df-313503bc762b)



