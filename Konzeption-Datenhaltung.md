**Status:** Entwurf

**Achtung:** Dieser Artikel muss aktualisiert werden!
***

## Contents

- [Die Konzeption ist abgeschlossen, wenn ...](#die-konzeption-ist-abgeschlossen-wenn-)
- [Grundlegende Vorgaben](#grundlegende-vorgaben)
- [Konzept eines Textknotens (erste Notizen)](#konzept-eines-textknotens-erste-notizen)
- [Evolution eines Textknotens](#evolution-eines-textknotens)
    - [Import einer Twine-Datei](#import-einer-twinedatei)
    - [gescheiterte Finanzierung einer Option](#gescheiterte-finanzierung-einer-option)
    - [erfolgreiche Finanzierung einer Option](#erfolgreiche-finanzierung-einer-option)
    - [Re-Import der Twine-Datei](#reimport-der-twinedatei)

<!-- end toc -->

Vergleiche: [Datenbank](https://github.com/typearea/dembelo/wiki/Entwicklung#datenbank)

## Die Konzeption ist abgeschlossen, wenn ...
* es eine Handhabung für Knoten und Access-Knoten gibt
* es eine Handhabung für LN-EIGENE, LN-FREMDE und EXTERNE Kopplungen gibt
 * das Konzept von EXTERN zu Optinos-Knoten weiterentwickelt wurde
* es eine Logik für Metadaten gibt

## Grundlegende Vorgaben

* Ein einmal ins System eingegebener Textknoten kann nicht mehr gelöscht werden
* Jeder Knoten braucht mindestens ein Elternelement und zwei Kindelemente
* Als Elternelement kann ein Themenfeld oder ein anderer Textknoten dienen
* Als Kindelement kann ein Textkonten des Lizenznehmers (LN-EIGEN), ein Textknoten eines anderen Lizenznehmers (LN-FREMD) oder ein externes Vorfinanzierungsportal (EXTERN) dienen.
 * Als EXTERN werden Optionen auf neue Textknoten gesetzt.
* Eine EXTERNE-Verlinkung muss regelmäßig auf Gültigkeit überprüft werden und nach Frist durch einen Textknoten ersetzt werden.
* ...

## Konzept eines Textknotens (erste Notizen)

* TEXT: 100 bis 3500 Wörter zzg. Semantik, Silbentrennung und Lautschrift.
* ACCESS: objectId (Themenfeld-ID, für das der Text ein Einstiegsknoten ist)
* LICENSEE/LIZENZNEHMER: objectId
* KOPPLUNGEN: Collection (Liste von Kindknoten-Beschreibungstext-Paaren)
* STATUS: integer (freigeschaltet, finanziert, etc.)
* METADATA: Collection
 * ARTDIRECTOR (optional)
 * AUTHOR (optional) – Hauptsächlich für Kurztexte, die Inhaltlich einem Knoten entsprechen.
 * ...

**Zu bedenken**

* Es gibt in der Regel keinen Autor – Die meisten Texte entstehen kooperativ, sie werden eher durch einen Artdirector repräsentiert, als durch die ausführenden Schreiber, die sich gegenseitig mehrmals überarbeiten werden und auf die Zuarbeit von Hilfskräften aus der Recherche zugreifen.

## Evolution eines Textknotens
### Import einer Twine-Datei
Es gibt unterschiedliche Typen von Textknoten:
1. fertige ACCESS-Knoten
2. fertige Textknoten
3. Optionen auf Textknoten

Die Optionen sind noch nicht zugänglich, sondern hinter einer Bezahlhürde. Dazu hängen am Knoten Informationen zum Höhe des zu erbringenden Betrages und des Zeitraumes, in dem dieser Betrag zusammen kommen muss.

### gescheiterte Finanzierung einer Option
Nach Ablauf des Zeitrahmens fällt der Textknoten in einen bestimmten Status, der ihn als beendet kennzeichnet.

### erfolgreiche Finanzierung einer Option
Der Textknoten bekommt einen dementsprechenden Status, der dem Lizenznehmer mitteilt, dass der Textknoten zu schreiben ist.

### Re-Import der Twine-Datei
Wenn der Lizenznehmer weitere Textknoten fertig gestellt hat, kann er die Twine-Datei erneut importieren, damit die neuen Inhalte ins System kommen. Dadurch können Textknoten den Status von "erfolgreiche Finanzierung" auf "fertiger Textknoten" wechseln.

#### Betastatus eines Textknotens
Optional kann der Lizenznehmer einen neuen Textknoten als "beta" markieren, um ihn nur bestimmten Testlesern zur Verfügung zu stellen.
