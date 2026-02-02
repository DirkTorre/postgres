# logboek

## 2026-01-24

Ik heb de database gemaakt (sudo -u postgres psql -f setup/002-forum-database.sql).
En ik kan verbinden via pgadmin (ik hoefde geen connectie instellingen te doen...vreemd).
Het enige probleem is dat ik geen queries kan uitvoeren via pgadmin.
Beetje raar.
Ik krijg een error: No module named 'concurrent.futures.thread'.
Dit is een python error......
Ben zo in de war.

## 2026-02-02 ma

Database forum is gemaakt, maar er zitten geen tabellen in.....
Blijkbaar was het juiste pad voor postgres niet goed ingesteld.
https://www.pgadmin.org/docs/pgadmin4/latest/preferences.html

Ik had ook hstore nodig.

handig om dit uit te voeren voordat je een database maakt:

```bash
psql template1 -c 'create extension hstore;'
```

anders kan je dit uitvoeren als de database al bestaat:

```bash
psql application_db -c 'create extension hstore;'
```

hoofdstuk 7 recapped en uit.
