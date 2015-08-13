Wir nutzen die NoSQL-Datenbank MongoDB mit ungefähr folgenden Collections und Feldern

## User
* Felder:
 * id (Id)
 * email (String)
 * password (String)
 * roles (Collection)
 * created (tbd)
 * active (tbd)

## Textnode
 * Felder: id, Text, Author, Created, Themenfeld, Geschichte, Typ (Einstieg|Vertiefung), Status (aktiv|inaktiv)

## Geschichte
 * Felder: id, Name, Themenfeld, Status (aktiv|inaktiv)

## Themenfeld (topic)
 * Felder: id, Name, Status (aktiv|inaktiv)

## Autor
 * Felder: id, Name

## Lesepfad
 * UserId, TextnodeId, Datum, previous, 