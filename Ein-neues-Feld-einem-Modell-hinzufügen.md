__Hier am Beispiel Postleitzahlen__.


Im Commit [95a356f](https://github.com/morris-frank/buergerwerke-portal/commit/95a356feeccaba02e205e044dbc8c8b491d9bed1) finden sich die Veränderungen, die hier beschrieben werden.

Ich hatte die Genossenschaften bereits definiert, wollte aber irgendwann ein neues Attribut Postleitzahlen hinzufügen. Dazu muss man folgende Schritte durchgehen.

## 1.Migration

Zuerst muss die Migration mit der Veränderung der Datenbank definiert werden (siehe _Struktur der Modelle_). Die Migration findet sich in `20180719105838_add_zip_to_cooperatives_and_plants.rb`. Diese ist so einfach, dass man sie selbst schreiben könnte, muss man aber nicht mal. Der Befehl

```bash
rails generate migration add_zip_to_cooperatives zip:integer
```

erstellt diese Migration für uns (das wäre jetzt nur die für _Cooperatives_ nicht auch die für _Plants_). Rails erkennt um welche Tabelle es geht aus dem Namen.

Als nächstens muss diese Veränderung einmal lokal ausgeführt werden (der Dev-Maschine):

```bash
rails db:migrate
```

dadurch wird auch die `/db/schema.db` aktualisiert.

## 2.Validation hinzufügen

Je nachdem welche Art Feld man hinzugefügt hat, sollte eine bestimmte _Form_ erzwungen werden. Deutsche Postleitzahlen sind fünfstellige Ziffer, habe ich mir sagen lassen. Heißt, in unseren Formularen, wollen wir auch nichts Anderes (Bsp: _4434_ oder _4d3_ ...) zulassen. Dafür füge man eine Validierung in die Model Datei `/app/models/cooperative.rb` hinzu:

```ruby
validates_format_of :zip, :with => /\d{5}/, :message => "sollte 5-stellige Nummer sein", allow_blank: true
```

Das gehört schon zu den komplizierteren Validierungen, besagt aber einfach über den [Regulären Ausdruck](https://www.cheatography.com/davechild/cheat-sheets/regular-expressions/) `\d{5}`, dass der Wert 5 Stellen an Ziffern entsprechen soll.

## 3. Active Admin anpassen

Verändern sich die Modelle muss man eigentlich immer das Adminpanel manuell anpassen. Für die Genossenschaften steht das in `/app/admin/cooperative.rb`. Hier werden die Tabellen und Formulare definiert, wie sie im Adminpanel erscheinen sollen. Im Block `form do |f|` ist das Formular definiert, das dann bei _Neue Genossenschaft erstellen_ und bearbeiten verwendet wird. Wir fügen einfach

```ruby
f.input :zip
```

an der Stelle hinzu, an die wir das Eingabefeld haben wollen. Man beachte man muss Rails nicht sagen, welche Art von Formularfeld es verwenden soll, das passiert automatisch. Damit das Attribut akzeptiert wird, muss man dieses auch explizit erlauben. Bedeutet in der Zeile `permit_params` muss `:zip` hinzugefügt werden (__vergisst man gerne__).

Für die Genossenschafts-Seite habe ich auch den Block `show do` explizit definiert (muss man nur in speziellen Fällen). Hier fügt man `row :zip` auch einfach hinzu und die Postleitzahl erscheint in der Übersicht, wenn man bei einem einzelnen Eintrag im Adminpanel auf _Anzeigen_ drücke. Will man die Postleitzahl auch in der Übersichtstabelle anzeigen lassen, muss noch der Block `index do` verändert werden.

## 4. Views erweitern

Es gibt jetzt mehr Daten, die wollen wir natürlich auch Anzeigen lassen. Im Fall der Postleitzahlen, stehen diese auf einer einzelnen Übersichtsseite (Anzeigen -> Aktion _show_) einer BEG. Der entsprechende View findet sich unter `/app/views/cooperatives/show.html.erb`. Hier findet man in der rechten Spalte eine Zusammenfassung der Genossenschaft, unter anderem mit der Adresse. Die Adresseanzeige bereits erweitert um die Postleitzahl sieht dann so aus:

```erb
<p class="panel-block">
    <span class="panel-icon"><i class="fas fa-location-arrow" aria-hidden="true"></i></span>
    <% if @cooperative.street? %> <%= @cooperative.street %>, <% end %>
    <% if @cooperative.zip? %> <%= @cooperative.zip %>, <% end %>
    <%= @cooperative.city %>
</p>
```

`@cooperative` ist im entsprechenden Controller `/app/controllers/cooperatives_controller.rb` im _show_ Block als die aktuelle Genossenschaft definiert. Der Ausdruck `<%= _variable_ %>` gibt die Variable aus, im Fall oben die Postleitzahl. Da wir aben ein Komma ausgeben wollen, das aber nur wenn auch eine Postleitzahl vorhanden ist, umschließen wir die Ausgabe in einer if-Bedingung. `@cooperative.zip?` ist _Wahr_, wenn zip nicht leer ist.

## 5. Formulare anpassen

In unserer App bieten wir dem normalen Benutzer _gott-sei-dank_ nicht so viele Möglichkeiten selber Daten einzugeben, aber Benutzer mit der Eigenschaft `is_editor` können die Daten ihrer eigenen BEG bearbeiten. Da es jetzt mehr Daten gibt, muss auch dieses Formular angepasst werden. Bearbeitet werden muss also der View der das Formular zum Bearbeiten der eigenen BEG anzeigt (Bearbeiten -> Aktion _edit_). Dieser findet sich natürlich unter `/app/views/cooperatives/edit.html.erb`.

Wir fügen einfach in den HTML Code ein:

```erb
<div class='field'>
    <%= form.label :zip, class: 'label' %>
    <div class='control has-icons-left'>
        <%= form.text_field :zip, class: 'input' %>
        <span class="icon is-small is-left">
            <i class="fas fa-location-arrow"></i>
        </span>
    </div>
</div>
```

Im Gegensatz zu den Formularen in ActiveAdmin, müssen wir hier mehr selber definieren, `form.text_field` nicht einfach nur _input_. Das liegt auch einfach daran, dass wir für die normale Oberfläche ein eigenes Design haben mit Bulma haben und so die Formulare eine bestimmte Form haben müssen. Z.B. dass das dem Label und dem Textfeld die Klassen `label` und `input` gegeben werden müssen.

Damit die Eingabe in dieses Formular auch beim Abschicken akzeptiert wird, muss wieder der Parameter zip __explizit__ erlaubt werden.  Das geschieht im Cooperative Contoller in der privaten Funktion `cooperative_params` die dann so aussieht (einfach `:zip` hinzugefügt:

```ruby
def cooperative_params
    params.require(:cooperative).permit(:name, :email, :street, :city, :zip, :additional_board, :website, :description)
end
```

## 6. Übersetzen

Im letzten Schritt muss das neue Attribut noch einen deutschen Namen bekommen. Macht man das nicht, steht in allen Formularen etc. _Zip_ was unverständlich ist. Alle eigenen Übersetzungen habe ich bisher in einer einzelnen Datei gesammelt `/config/locales/de.yml`, die kann irgendwann mal aufgespaltet werden, aber bisher haben wir nicht so viele Übersetzungen, dass sich das lohnt.

Um dem Attribut `zip` des Modells `cooperative` eine Übersetzung zu geben, braucht es einen Eintrag für `de.activerecord.attributes.cooperative.zip`.

Man kann also einfach die Datei wie folgt erweitern und fertig:

```yml
de:
    activerecord:
        attributes:
            cooperative:
                zip: 'Postleitzahl'
```

Allerdings werden auch die Anlagen (Modell _Plant_) Postleitzahlen bekommen und wir wollen Dinge nur einmal machen, wenn das einfach möglich ist. Daher habe ich im einen Bereich `activerecord_commons` definiert, der Übersetzungen beinhaltet die in mehreren Modellen vorkommen. Zusammengefasst sind die Änderungen:

```yml
de:
    activerecord:
        activerecord_commons: &commons
            zip: 'Postleitzahl'
        attributes:
            cooperative:
                <<: *commons
            plant:
                <<: *commons
```

(Dieser Syntax für geteilte Bereiche ist wirklich unerwartet!)

__Das sind alle Veränderungen die zum Hinzufügen der Postleitzahlen nötig waren__
