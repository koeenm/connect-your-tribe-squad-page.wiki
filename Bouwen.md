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