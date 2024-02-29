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



