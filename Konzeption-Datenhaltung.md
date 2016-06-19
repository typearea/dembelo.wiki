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
* es eine Handhabung für LN-EIGENE, LN-FREMDE und OPTION Kopplungen gibt
* es eine Logik für Metadaten gibt

## Grundlegende Vorgaben

* Ein einmal ins System eingegebener Textknoten kann nicht mehr gelöscht werden
* Textknoten werden zu Textbäumen arrangiert
* Innerhalb eines Textbaums hat ein Textknoten nur ein Elternelement und min. zwei/max. acht Kindelemente
* Jeder Textbaum beginnt mit einem Einstiegsknoten. 
* Ein Einstiegsknoten ist immer einem Themenfeld zugeordnet
* Ein Einstiegsknoten kann mehrere Elternelemente haben.
* Ein Themenfeld setzt sich aus mehreren Textbäumen zusammen, die untereinander verbunden sein können aber nicht müssen.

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
* STATUS (realisiert, oder nicht?)

**Zu bedenken**

* Es gibt in der Regel keinen Autor – Die meisten Texte entstehen kooperativ, sie werden eher durch einen Artdirector repräsentiert, als durch die ausführenden Schreiber, die sich gegenseitig mehrmals überarbeiten werden und auf die Zuarbeit von Hilfskräften aus der Recherche zugreifen.

## Evolution eines Textknotens

1. OPTION: Zuerst wird die Option für einen Textknoten angelegt, sie besteht aus einem Titel der auch als Auswahl im Elternknoten angezeigt wird und einer Kurzinfo, die beschreibt, was bei Finanzierung in diesem Knoten realisiert wird.
 * Jede Option wird mit dem Founding-Konzept ausgestattet, vergleiche hierzu die unterschiedlichen Konzepte je Ausbauphase.
 * ggf. muss der Preis und die Laufzeit nachgerüstet werden.
2. TEXTKNOTEN: Die Finanzierungsphase läuft bis zur Fertigstellung des Textes. Danach wird die Option durch einen validen Textknoten ersetzt.

## Evolution eines Textbaums

### Mindestbedingungen
* Um importiert werden zu können muss die Twine-Datei aus mindestens drei Textknoten bestehen. 
* Der erste Knoten ist der ACCESS-Knoten, er muss Text enthalten und mindestens zwei weiterführende Links.
* Alle Knoten müssen Valide sein, also mindestens zwei Links zu Optionen enthalten.
* Die Optionen müssen mit Titel und Kurzinfo befüllt sein.

