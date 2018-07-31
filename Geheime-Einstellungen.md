Manche Einstellungen sollen nicht öffentlich verfügbar sein. Dafür gibt es die datei `config/env.yml`.

Einträge in dieser Datei sind in der Rails config als `ENV['whatever-key']` verfügbar.

Momentan sollte diese Datei wie folgt aussehen:

```yaml
SMTP_ADDRESS: '####'
SMTP_DOMAIN: '####'
SMTP_USER_NAME: '####'
SMTP_PASSWORD: '####'
MAPBOX_API_KEY: '####'
DEFAULT_URL_HOST: '####'
```
