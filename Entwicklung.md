## verwendete Software
* PHP (5.?)
* Symfony (2.7.3)
* Bootstrap (3.3.5)
* jQuery (1.11.3)
* Twig (1.19.0)
* Entwicklungswerkzeuge
 * PHPUnit (4.4.5)
 * CodeSniffer (2.3.3)
 * xdebug
 * Composer (1.0-dev)
* Composer
* Vagrant
 * Puppet
 * Ubuntu
 * nginx

## Coding Standards
Mittels CodeSniffer kann der Quellcode nach Formatierungsschwächen durchsucht werden. In Vagrant kann man hierzu folgenden Befehl aufrufen:
`phpcs --standard=symfony2 /vagrant/www/src`


## UnitTests
Die vorhandenen Unittests können mit PHPUnit aufgerufen werden:

`vagrant/www $ vendor/phpunit/phpunit/phpunit -c app`

## Datenbank
Wir nutzen die NoSQL-Datenbank MongoDB mit ungefähr folgenden Collections und Felder:
* User
 * Felder: id, Email, Passwort, Rolle, Created
* Textnode
 * Felder: id, Text, Author, Created, Themenfeld, Geschichte, Typ (Einstieg|Vertiefung), Status (aktiv|inaktiv)
* Geschichte
 * Felder: id, Name, Themenfeld, Status (aktiv|inaktiv)
* Themenfeld (topic)
 * Felder: id, Name, Status (aktiv|inaktiv)
* Autor
 * Felder: id, Name
* Lesepfad
 * UserId, TextnodeId, Datum, previous, 

## Zusätzliche Hilfsprogramme
Gibt es bevorzugte Programmiersprachen/Technologien, die bei denjenigen Hilfsprogrammen zum Einsatz kommen sollen, welche den Online-Betrieb unterstützen? C++ + Qt?