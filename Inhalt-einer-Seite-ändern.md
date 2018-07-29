Welche Schritte muss man gehen, um die Darstellung einer einzelnen Seite zu ändern, ohne irgendwelche Vorinformationen?

## Beispiel 1: Anlagenliste

Sagen wir ich habe die Seite der Liste aller Anlagen einer Genossenschaft und will die Tabelle um die Spalte _jährliche Erzeugung_ erweitern.

### Schritt 1: Welcher Controller und View

Wie finde ich den View und Controller, die für diese Seite zuständig sind? Das kann man relativ leicht aus der Url erschließen, aber manchmal auch nicht. In diesem Fall haben wir z.B. den URL-Slug `/cooperatives/1/plants`.

Wenn wir `rails routes` ausführen finden wir:

```
cooperative_plants      GET   /cooperatives/:cooperative_id/plants(.:format)          plants#index
                        POST  /cooperatives/:cooperative_id/plants(.:format)          plants#create
new_cooperative_plant   GET   /cooperatives/:cooperative_id/plants/new(.:format)      plants#new
edit_cooperative_plant  GET   /cooperatives/:cooperative_id/plants/:id/edit(.:format) plants#edit
cooperative_plant       GET   /cooperatives/:cooperative_id/plants/:id(.:format)      plants#show
                        PATCH /cooperatives/:cooperative_id/plants/:id(.:format)      plants#update
                        PUT   /cooperatives/:cooperative_id/plants/:id(.:format)      plants#update

```

Der Slug hat keine Zahl (-> :id) am Ende, noch _new_, also kann es sich nur um die oberen zwei Routen handeln. Da wir die Seite mit dem Browser betrachten, handelt es sich um einen Get-Request. Es handelt sich also um die oberste Route. `cooperative_plants` ist der Name der Route, `plants` der Controller und `index` die Action (von _plants#index_). Wie gesagt, das erschließt sich meistens sehr direkt aus dem Slug.

### Schritt 2: Controller ändern

Der Controller bereitet die Daten auf die dann im View angezeigt werden. Für diese Änderung ist zwar keine Änderung notwendig, aber trotzdem die relevanten Teile (in `/app/controllers/plants_controller.rb`):

```ruby
def index
    @cooperative = Cooperative.find(params[:cooperative_id])
    @plants = @cooperative.plants.order('name ASC')
end
```

Die Funktion `index` wird bei der gleichnamigen Aktion aufgerufen. `params[:cooperative_id]` ist die Zahl (hier: 1) aus der URL. Wir nehmen also zuerst die Genossenschaft mit der ID aus der URL. Alle Variablen die im Controller mit `@` beginnen, können im View verwendet werden (wir zeigen den Namen der Genossenschaft an, deswegen ist die auch notwendig). Der zweite Ausdruck nimmt sich alle Anlagen der Genossenschaft, und sortiert sie dem Namen nach aufsteigend (`name ASC`).

### Schritt 4: View ändern

Jetzt der wichtige Teil (und vermutlich der Schritt zu dem direkt springt). Der entsprechende View findet sich unter `/app/views/plants/index.html.erb`.

So sieht der relevante Teil der Tabelle aus:

```erb
<table class="table is-filterable is-fullwidth is-striped is-hoverable">
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>kWp</th>
    </tr>
  </thead>
  <tbody>
  <% @plants.each do |plant| %>
    <tr>
      <td><%= link_to plant.name, cooperative_plant_path(plant.cooperative_id, plant) %></td>
      <td><%= plant.plant_type %></td>
      <td><%= plant.peak_power %></td>
    </tr>
  <% end %>
  </tbody>
</table>
```

Wie im Controller definiert, ist `@plants` eine Liste aller Anlagen der Genossenschaft. Durch den Ausdruck `<% @plants.each do |plant| %><% end %>` iterieren wir durch die Anlagen und wiederholen den eingschlossenen Block.

Um die Tabelle zu erweitern muss man also nur folgende Zeile hinzufügen:

```erb
<td><%= plant.annual_generation %></td>
```

und einen Tabellenkopf hinzufügen:

```erb
<th>kWh/a</a>
```
