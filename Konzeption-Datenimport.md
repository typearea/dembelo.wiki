## Contents

- [Über Twine](#ber-twine)
- [Notizen](#notizen)
- [offene Punkte](#offene-punkte)

<!-- end toc -->

## Über Twine
Als erstes ist es am einfachste die Textknoten unter Twine anzuordnen und dann zu importieren.

## Notizen
* Der Code ist (natürlich) möglichst simpel zu halten, da im späteren Verlauf sicherlich noch neue/andere Anforderungen kommen werden.
* Erstmal nur einen Import über die Shell implementieren, um sich noch nicht festlegen zu müssen, wir es in der Oberfläche aussehen soll: ``php app/console dembelo:import --file=datei.tw --licensee=Lorem --topic=Ipsum``
* Es sollen keine Textknoten über den Import gelöscht werden können.
* Erstmal wird es keine Möglichkeit geben, vorhandene Textknoten zu aktualisieren
* Die Verknüpfungen zwischen den Textknoten sieht wie folgt aus. Jeder Textknoten hat ein Feld "hitches", welches eine Collection ist: ``[{descr: "foobar", textnodeId: "123h23"}, ...]``
* Repo ist https://bitbucket.org/klembot/twinejs
* Die importierten Texte sollten bereits im Frontend einsehbar sein.

## offene Punkte
* Was kann in einer Twine-Datei stehen? Können Knoten als Optionen markiert werden?
