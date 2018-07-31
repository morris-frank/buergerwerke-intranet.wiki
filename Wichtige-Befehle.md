Hier sammele ich mal eine Übersicht wichtiger Rails Befehle. Das Internet ist in seinen Hinweisen leider oft sehr veraltet, deswegen finden sich generell oft alte Informationen. Zum Beispiel der Befehl `rake` wird überhaupt nicht mehr verwendet. Die einzigen Befehle die man für den Umgang mit der App braucht sind `rails` und `git`.

---

```bash
rails server
rails s
```

Startet den Rails Server.

---

```bash
rails console
rails c
```

Startet eine Rails Konsole im Terminal. In der Konsole kann man über eigene Befehle direkt mit der Datenbank arbeiten. Wenn man zum Beispiel direkt Einträge ändern will, oder bei einer Neuinstallation einen Admin-Account hinzufügen muss.

---

```bash
rails routes
```

__Sehr nützlicher__ Befehl. Zeigt alle Routen/URLs die auf der Webseite möglich sind.

Zum Beispiel folgender Eintrag sagt aus, dass der Aufruf von https://portal.buergerwerke.de/cooperatives/1/plants/4 an den Controller `plants`  mit der Aktion `show` geleitet wird, mit den Parametern `:cooperative_id = 1` und `:id = 4`.

```
cooperative_plant GET /cooperatives/:cooperative_id/plants/:id(.:format) plants#show
```

---

```bash
rails db:migrate
```

Führt alle noch nicht angewandten Migrations aus. Also nimmt das Datum der letzten Aktualisierung und führt dann alle Migrations mit aktuellerem Datum aus.

---

```bash
rails db:rollback STEP=1
```

Kehrt die letzte Migration um. Nützlich wenn ich nochmal was an der Migration ändern will und sie erneut ausführen. Damit gehen aber natürlich die inzwischen neuen Daten verloren (nur im Entwicklungsmodus zu machen).

---

```bash
rails db:seed
```

Befüllt die Datenbank mit den Beispieldaten, die in `/db/seeds.rb` definiert sind. Das hilft ungemein beim Entwickeln, wenn man die DAtenbank andauernd zurücksetzt und die Beispieldaten nicht immer von Hand hinzufügen will.

---

```bash
rails db:drop
```

Löscht (wirklich!) die Datenbank mit allen Daten.

---

```bash
rails db:create
```

Erstellt eine neue Datenbank.

---

Während dem Entwickeln habe ich oft diesen kombinierten Befehl benutzt für einen _Neuanfang_:

```bash
rails db:drop && rails db:create && rails db:migrate && rails db:seed
rails s
```

---

Führt Geocoding für alle BEGs aus. (Eigentlich nie notwendig, geocoding passiert beim Speichern des objekts)

```bash
rails geocode:all CLASS=Cooperative
```

---

## Zu verwendende Datenbank bestimmen

In Rails gibt es ja verschiedene _Enviroments_ also Umgebungen die eigene Einstellungen (in `/config/enviroments/*rb`) und Datenbanken haben. Typischerweise sind das _development_, _production_ und _testing_. Während ich entwickle führe ich den Server immer im _development_ Modus aus, aber auf dem Webspace wird der Userserver im _production_ Modus gestartet. Man kann parallel alle Enviroments haben, also könnte ich auch auf dem Webspace eine _development_ Datenbank erstellen und einen entsprechenden Server starten.

Ein Befehl wie `rails db:migrate` kann sich also auf verschiedene Datenbanken beziehen. Führt man in einfach so aus, wird immer das _development_ Enviroment verwendet, heißt auf dem Laptop muss ich nie weiter etwas anders machen. Will ich aber explizit ein anderes Enviroment verwenden, z.B. um die _production_ Datenbank zu migrieren kann ich das über enviroment Variablen machen (ich beziehe mich hier auf Linux, Windows I don't know). Also kompakt:

```bash
RAILS_ENV=production rails db:migrate
```

(Zählt dann nur für den einzelnen Befehl.)

```bash
export RAILS_ENV=production
rails db:migrate
```

(Setzt die Variable für die gesamte Session.)
