Wie die Modelle einer Rails-App definiert sind, ist ein wenig verwirrend. Die Informationen darüber strecken sich über drei Orte. Erstens die Migrations in `/db/migrate/*.rb`, dann in der Schemda Datei `/db/schema.rb` und in den Model-Dateien in `/app/models/*rb`.

## Migrations

__Die Migrations__ definieren die sukzessive, zeitlich-geordnete _Veränderung_ der Datenbank. Heißt, wenn ich etwas an den Modellen ändern will, schreibe ich eine neue Migration, die beinhaltet, wie sich die Datenbank vom aktuellen Zustand in den neuen Verändert. Beispiel: _Cooperatives_, bzw. _Genossenschaften_. Hinzugefügt wurde das Modell in der Migration `20180618031832_create_cooperatives.rb`, deswegen findet man in dieser Migration ein `create_table` Statement mit allen nötigen Spalten. Später sollten die Genossenschaften auch Postleitzahlen bekommen, deswegen gab es eine neue Migration `20180719105838_add_zip_to_cooperatives_and_plants.rb`, die unter Anderem der Tabelle `:cooperatives` die Spalte `:zip` hinzufügt. Die Migrations haben den Erstellungs-zeitpunkt im Namen, damit Rails weiß ob noch fehlende Migrations auszuführen sind. Das kann man mit dem Befehl `rails db:migrate` machen. Dann werden alle Migrations seit dem letzten mal Ausführen ausgeführt.

## Schema

__In der Schema Datei__ findet sich immer der aktuellste Gesamtzustand der Datenbank, also so etwas wie die Summe aller Migrations (nicht ganz!). Erstellt man eine neue Migration und führt sie das erste mal aus, wird die Schema Datei geändert. Sie wird __nie__ von Hand bearbeitet!, dient aber, finde ich, gut zum Überblick, wenn man mal was nachschauen muss.

## Models

Für jede neue Tabelle und jedes neue Model legt man meistens auch eine __Model Datei__ an. Die kann in einfachen Fällen auch leer sein, da sie nur Eigenschaften definiert, die nicht in der Datenbank direkt stehen. Das sind erstens Assoziationen zwischen Modellen, im Fall Genossenschaften z.B. `has_many :members`. (oder: `belongs_to`, `has_and_belongs_to_many`, `has_one_attached`). Zweitens wichtig sind die Validations, bei Genossenschaften findet man z.B.

```ruby
validates :latitude, allow_blank: true, numericality: { greater_than_or_equal_to: -90, less_than_or_equal_to: 90}
```

Die besagt Breitengrade müssen größer als -90 aber kleiner als 90 sein. `allow_blank: true` ist notwendig, da sonst eine leere Eingabe nicht akzeptiert wird (ist ja nicht in diesem Zahlenbereich :)). Das schöne hier ist, das man diese Validation nur __einmal__ definieren muss und sie überall verwendet wird. Heißt in den Formularen erscheint jetzt auch der passende Fehler, sollte die Eingabe nicht stimmen.

```ruby
validates :name, presence: true
```

Diese Validation erzwingt, dass ein Feld definiert sein muss, wenn ein neues Objekt erstellt wird (Heißt: ab jetzt gibt es das Sternchen im Formular beim Feld Name).

## Modelle des Bürgerwerke Intranets

* `User`. Ein abstraktes Modell für _passwort-geschützte_ Benutzer des Systems. Wir verwenden hier das Gem [Devise](https://github.com/plataformatec/devise), welches uns eigentlich alle arbeit abnimmt. Member und Admin sind Kinder des User Modells. Sie teilen sich damit bisher also auch die gleiche Tabelle und Eigenschaften, heißt ein Admineintrag in der DB hat z.B. theoretisch auch eine Spalte `Cooperative` aber die wird einfach nicht verwendet.
  * `Member`. Die Benutzer des Portals. Haben eine Genossenschaft und beliebig viele Gruppen. Werden per Mail eingeladen.
  * `Admin`. Benutzer des Adminpanels. Haben keine Genossenschaft oder Gruppen. Werden einfach mit Passwort hinzugefügt, nicht eingeladen.
* `Cooperative`. Eine Genossenschaft.
* `Plant`. Eine Anlage. Gehört zu genau einer Genossenschaft.
* `Fileclip`. Eine einzelne Datei, die bestimmten Genossenschaften und Gruppen zugeteilt wurde.
  * `FileclipsCooperative`. Hilfsmodell um Dateien mit Genossenschaften zu verknüpfen.
  * `FileclipsGroup`. Hilfsmodell um Dateien mit Gruppen zu verknüpfen.
  * `FileCategory`. Ein Kategorie von Dateien, besteht aus Namen und Beschreibung (erste Ebene Dateienanzeige).
  * `Filetag`. Eine Unterkategorie von Dateien. Besteht nur aus Namen. __Nicht__ hierarchisch organisiert.
* `Group`. Eine Gruppe.  Erstmal nur ein Name, mit angehängten Membern und angehängten Fileclips.
  * `GroupsUser`. Hilfsmodell um Gruppen mit Membern zu verknüpfen (heißt zwar _Users_, funktioniert aber nur mit _Members_).
