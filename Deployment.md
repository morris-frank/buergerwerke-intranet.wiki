## Installation

Zur Installation der App auf einem Webspace muss man folgendes ausführen:

Zuerst in das Verzeichnis wechseln, in dem die App gespeichert werden soll. Dann:

```bash
git clone https://github.com/morris-frank/buergerwerke-portal.git .
```

(Klont den gesamten Code in den aktuellen Ordner)

Ganz wichtig: Es muss der Master-Key kopiert werden! (`/config/master.key`) dieser entschlüsselt die Credentials (`/config/credentials.yml.enc`). Sollte der Master Key nicht mehr vorhanden sein, müssen die credentials gelöscht und neu erstellt werden. Der Master Key ist das _wichtigste Geheimnis_ und zu schützen.

---

Danach fortsetzen bei [Install](#install)

Vor dem Migrieren muss natürlich aber noch die _Production_ Datenbank erstellt werden:

```bash
RAILS_ENV=production rails db:create
```

---

Nach einer Neuinstallation muss man von Hand einen Admin Account anlegen, da man sich ja sonst nirgends einloggen kann :wink:

Dazu eine Console öffnen:

```bash
rails c
```

und dann in dieser zum Beispiel:

```ruby
Admin.create!(email: 'admin@example.com', password: 'password', password_confirmation: 'password')
```

die Console schließen und dann kann man sich unter [/admin/]() mit diesen Daten einloggen.

---

Einen User-Server anlegen. Ruby-Version: 2.5.1.

_Hinweis zum User-Server_: Die User-Server auf Artfiles benutzen Phusion Passenger als App-Server. Damit das funktioniert als Verzeichnis nicht das Verzeichnis angeben in dem der Code liegt, sondern das Verzeichnis _public/_ das innerhalb des Verzeichnisses liegt.

## Update

Über SSH auf den Artfiles Server wechseln und dann dort die Kommandos ausführen. 
In das Verzeichnis wechseln in dem die App gespeichert ist. Dann:

```bash
git pull
```

(Holt den neuesten Code.)

---

<a name="pookie"></a>

Wurde seit dem letzen Update ein neues Gem (heißt ein neues Ruby-Paket) hinzugefügt, muss dieses explizit installiert werden.

```bash
bundle install
```

---

Wurde seit dem letzen Update etwas an der Datenbank geändert, muss diese auf den neuesten Stand gebracht werden. (Man beachte, dass wir explizit auf der _production_ Datenbank arbeiten müssen)

```bash
RAILS_ENV=production rails db:migrate
```

---

Wurde seit dem letzen Update etwas an den Assets (also CSS oder JS) geändert müssen diese erneuert/kompiliert werden.

```bash
RAILS_ENV=production rails assets:precompile
```

---

Die Error Seiten sind Teil der Asset pipeline (`app/assets/html/*html.erb`). Beim Ausführen von `precompile` werden diese statischen Seiten auch in den Assets Ordner kompiliert. z.B. `public/assets/404.html`. Damit der Webserver die neuen Versionen auch benutzt, müssen sie noch ein Verzeichnis nach Oben kopiert werden. Momentan passiert das noch von Hand:

```bash
cp public/assets/404.html public/
cp public/assets/422.html public/
cp public/assets/500.html public/
```

---

Im Artfiles Online Interface den User Server neustarten. Wichtig vor allem, wenn Konfigurationsdateien geändert werden.
