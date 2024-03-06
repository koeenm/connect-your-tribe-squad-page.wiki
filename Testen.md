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

## Berichten functie

Dit hele onderwerp was dus compleet nieuw voor me. Daarom liep ik ook zeker tegen een paar dingen aan bij het testen van mijn berichten functie. De berichten op de homepagina werden allemaal prima verzonden. Ze kwamen netjes op een rijtje te staan zoals ik wilde. Wanneer je een nieuw berichtje verstuurde kwam deze netjes onderaan te staan bij de andere berichten.

Maar wanneer ik precies dezelfde chat functie wilde hebben op de personen pagina ging dit minder goed; je had nog steeds de mogelijkheid berichten te versturen maar je werd wanneer je het bericht verstuurde terug gestuurd naar de homepagina. Dit was natuurlijk niet de bedoeling, want je moest gewoon op diezelfde pagina blijven. Ik probeerde dit aan te passen maar toen ik dat probeerde veranderde ik alleen maar het probleem. Nu kreeg ik in plaats van terug gestuurd te worden naar de homepagina, een foutmelding. Ik ben er nog niet precies achter

![Team canvas Koen, Jesse en Yu-Jing](https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/db9f2725-39ea-4853-a1df-313503bc762b)

#### Vragenlijst

<img src="https://github.com/koeenm/connect-your-tribe-squad-page/assets/144009715/e8841689-dd81-4748-b5af-516e10829b68">



