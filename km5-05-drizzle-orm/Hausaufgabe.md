# KM5-05 Drizzle ORM

## 1. Vorhersage

### 1a)

Die Query liest aus der Tabelle `artist` alle Spalten aus, weil bei `select()` keine bestimmten Spalten 
angegeben wurden. Es werden also `id`, `name` und `gruendungsjahr` ausgewählt.

Die WHERE-Bedingung prüft, ob `gruendungsjahr` gleich 1999 ist.

Drizzle schreibt den Wert `1999` nicht direkt in das SQL, sondern verwendet einen Platzhalter `?`. Der 
Wert wird separat als Parameter übergeben.

Vorhersage:

```sql
select "id", "name", "gruendungsjahr"
from "artist"
where "artist"."gruendungsjahr" = ?
```
Parameter:
[1999]

### 1b)

Die Query zählt, wie viele Alben zum Artist mit der `artistId` 1 gehören.

```sql
select count(*) as "n"
from "album"
where "album"."artist_id" = ?
```
Parameter:
[1]


## 2. Erweiterungen in demo.ts

In demo.ts wurden zwei neue Abfragen ergänzt. Zusätzlich wurde die bereits vorhandene Abfrage zur Anzahl der Tracks je Album für die Aufgabenstellung verwendet.

- Das älteste Album wird mit `orderBy(asc(album.jahr))` nach dem Jahr aufsteigend sortiert. Mit `limit(1)` wird nur das älteste Album ausgegeben.
- Mit `and`, `eq` und `like` werden die Tracks eines bestimmten Albums gesucht, deren Titel mit `Echo` beginnt.
- Mit `count()` werden die Tracks gezählt und mit `groupBy(album.id)` nach den einzelnen Alben gruppiert.


## 3. SQL-Vergleich

```sql
SELECT album.titel, COUNT(*)
FROM track
INNER JOIN album
ON track.album_id = album.id
GROUP BY album.id;
```
- Drizzle count() → SQL COUNT(*)
- Drizzle innerJoin(...) → SQL INNER JOIN ... ON ...
- Drizzle groupBy(album.id) → SQL GROUP BY album.id


## 4. Nachweis
Die Konsolenausgaben von `deno task demo` und `deno task test` wurden als zwei Screenshots im Ordner 
`km5-05-drizzle-orm` gespeichert.

image.png zeigt die Ausgabe von deno task demo.

Screenshot 2026-10-19 220105.png zeigt den erfolgreichen Lauf von deno task test mit 9 bestandenen und 
0 fehlgeschlagenen Tests.


## Jetzt du Aufgabe
Bei db.select().from(track) werden die Spalten id, titel, dauer_sek und album_id ausgegeben.

Die Reihenfolge entspricht der Reihenfolge, in der die Spalten im Schema definiert sind. Wenn die 
Reihenfolge im Schema geändert wird, ändert sich auch die Reihenfolge in der erzeugten Spaltenliste.