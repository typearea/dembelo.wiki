Diese Teilspezifikation beschreibt, was geschehen sein muss, um den [Meilenstein 1 - Erste Vorführbarkeit](https://github.com/typearea/dembelo/milestones/MS%201%20-%20Erste%20Vorf%C3%BChrbarkeit) abzuschließen.

Mit dem Abschluss von MS 1 ist auch Version 1 der Software abgeschlossen.

##Funktionsweise des Systems (Konzeption)

1. Es gibt ein Konzept der Datenhaltung
2. Es gibt ein Konzept für Textknoten
3. Es gibt ein Konzept für Metadaten
4. Es gibt ein Konzept für die Kopplung der Textknoten 
5. Es gibt ein Konzept für den Textimport
6. Es gibt ein Konzept für die Nutzerverwaltung
7. Es gibt ein Konzept des Backends

##Darstellung 

1. Die Startseite ist gestaltet und klickbar
2. Reiner Text wird bestmöglich angezeigt
3. Die Zahlungshürde ist gestaltet und getextet
4. Der Kopplungsbereich ist gestaltet
5. Login und Registrierung ist gestaltet
6. Metadatenausgabe ist gestaltet
7. Der Ansichtsdummy des Lesezeichens ist gestaltet

##Funktionalität

1. Ein Leser kann sich registrieren, einloggen und ausloggen
2. Ein Leser kann ein Themenfeld anklicken und wird durch einen Zufallsgenerator zu einem Zugangsknoten geleitet.
3. Über die Kopplung gelangt ein Leser über die Zahlungshürde zu einem weiteren Textknoten
4. Die Zahlungshürde fragt die Zahlungsbereitschaft ab: Ja/Nein und verhält sich entsprechend
5. Der Leser kann zum vorangegangenen Textknoten zurückkehren, oder einen anderen Zufallstextknoten aufrufen
6. Der Lizenznehmer kann twine-Dateien hochladen und aktualisieren
7. Twinedateien werden auf Verlinkungsebene validiert und nicht valide Textknoten werden ausgegeben.

## Konzept und Diskussionen
* [[Datenhaltung]] – Enthält Konzept für Textknoten, Metadaten und Verlinkung
* [[Optimale Lesbarkeit]] – Enthält Gestaltungskonzept für Startseite und Textansich

## Bedingungen

### Fürs Frontend

* Die Startseite ist ansprechend gestaltet und im Browser wie auch auf Mobilgeräten getestet und lauffähig 
* Die Textansicht ist leseoptimiert und ansprechend gestaltet 
* Man kann sich Registrieren, einloggen und ausloggen
* Der Login wird bei erster Zahlung eingefordert
* Die Optionen sind Vorhanden und verlinkt
* Bei Auswahl einer Option wird eine simulierte Bezahlhürde ausgelöst


### Fürs Backend
* Es ist ein TEST_LN mit einem TEST_BENUTZER angelegt
* Es gibt ein Backend in das der TEST_BENUTZER eine TEST_DATEI im Twine-Format hochladen und aktualisieren kann.
* Es gibt eine Validierung der Vernetzung und eine Handhabung nicht valider Knoten
* Es gibt LN-EIGENE, LN-FREMDE und EXTERNE Verlinkungen, die über Twine gepflegt werden können und valide sind.

### Datenhaltung
* Es gibt eine Handhabung für Knoten und Access-Knoten
* Es gibt eine Handhabung für LN-EIGENE, LN-FREMDE und EXTERNE Verlinkungen in den Optionen
* Es gibt eine Handhabung für Metadaten
* Es gibt eine Benutzerverwaltung für Leser und Lizensnehmer

## Begriffsbildung

Um Dembelo von der klassischen Literaturwissenschaft und Inhaltsproduktion abzugrenzen, sind Begriffe wie Text, Geschichte oder gar Buch zu vermeiden. Stattdessen sollen folgende Begriffe geprägt werden.

* **KNOTEN / NODE** – Bei einem Knoten handelt es sich um eine Texteinheit von mindestens 2 und maximal 3500 Wörtern, die mit mindestens 2 maximal 8 anderen Knoten verbunden ist.
* **ZUGANGSKNOTEN / ACCESS-NODE** – Ist ein Knoten, der bei der Anwahl eines Themenfelds bei der Zufälligen Textauswahl berücksichtigt wird und einem Themenfeld zugeordnet ist.
* **KOPPLUNG / HITCH** – Ist die Verbindung zwischen zwei Knoten
* *Wird fortgesetzt*

## Datenhaltung

Zu hinterlegen ist ein Text mit 2 bis 3500 Wörtern Inhalt in geeigneter XML Struktur, vergleiche hierzu [[Semantische Auszeichnung]].

Diesem Text sollen drei Items zugeordnet sein, die aus einem "Namen" und einem "Inhalt" bestehen. 

* **Gattung:** Nur Binär, entweder "Einstieg" oder "Vertiefung"
* **Themenfeld:** Jedem Textknoten der Gattung: Einstieg wird ein Themenfeld zugeordnet. Hier: "Vorführung"
* **Zuordnung:** Jedem Textknoten KANN eine "Geschichte" zugeordnet werden. Hier: "Lorem"

## Darstellung Frontend
Benötigt werden folgende Darstellungselemente, hier verlinkt mit den Mockups aus der Dropbox.

1. [Startseite](https://www.dropbox.com/s/19ggoxq86stg70h/Mockup_RL1_Startseite%20%2812%29.png?dl=0)
2. [Textdarstellung](https://www.dropbox.com/s/9b5pqkg3g4hi1gi/Mockup_RL1_Text%20%2813%29.png?dl=0)
3. [Metadatenausgabe](https://www.dropbox.com/s/x0cvs61jj4ftbzx/Mockup_RL1_Metadaten%20%2814%29.png?dl=0)
4. [Optionsauswahl](https://www.dropbox.com/s/ocjk1cmrwqo1vty/Mockup_RL1_Optionen%20%2815%29.png?dl=0)

### zu 1.

Auf der Startseite befinden sich drei Knöpfe über die selbe Breite wie das Themenfeld. 

* Der linke Knopf hat das Logo "Neuladen" und ist ausgegraut und ohne Funktion
* Der mittlere Knopf hat das Logo "Info" und öffnet ein DIV wie in der Ansicht 5
* Der rechte Knopf hat das Logo "Menü" und öffnet ein Dropdown mit den Optionen Registrieren und Login. Vergleiche hierzu Nutzerverwaltung.

Das Themenfeld ist in 10 Bereiche aufgeteilt.
* Feld 1 ist ein Slider, dem drei Grafiken hinterlegt sind. Die Anzahl der Grafiken wird durch Punkte zentriert am unteren Rand der Fläche angezeigt Beim Anklicken wechselt die Grafik. Keine weitere Funktion.
* Feld 2 ist mit einer farbigen Grafik hinterlegt und enthält den Text "Lorem", beim anklicken wird ein zufälliger Text mit der Zuordnung "Lorem" und "Einstieg" aufgerufen.
* Feld 3 bis 9 mit einer ausgegrauten Grafik hinterlegt und ohne Funktion.
* Feld 10 enthält eine Werbegrafik, die beim Anklicken auf den Dembelo Github führt.

### zu 2.

* Zu realisieren ist reiner Fließtext, explizit ohne Überschriften, Einschübe, Bilder, Tabellen oder ähnliches. 
* Der Text wird einspaltig gescrollt, keine irgendwie gearteten Seitenwechsel oder Umbrüche. 
* Der Text soll barrierefrei codiert sein, um von Hilfsmitteln wie Vorlesesoftware optimal wiedergegeben werden zu können.
* Die Textdarstellung soll auf allen Bildschirmgrößen und -arten möglichst optimal lesegeeignet sein und auf allen HTML-Rendering-Engines laufen. 

Zur Diskussion und Realisierung vergleiche [[Optimale Lesbarkeit]]

### zu 3.

In einem DIV wird die Zuordnung angezeigt. Das CC-by-sa Logo und ein Share-Butten der die [[URL]] des Textes ausgibt

### zu 4. 

Angezeigt werden sollen drei gleichberechtigte Optionen. Der ihnen hinterlegte Link/die hinterlegte URL sollen nicht bei Mousover oder durch Browserfunktionen einsichtig sein. Genauso darf die hinterlegte URL nicht aus dem Quellcode ausgelesen werden können. 

Vor die Optionen wird ein Dummytext als Zahlungspflichthinweis gesetzt.

Nach dem Anklicken einer Option wird ein Popup/DIV angezeigt, mit dem Hinweis, das hier eine Bezahlhürde liegen würde und der Frage ob man bereit wäre 10 ct zu bezahlen mit der "Ja/Nein" Option. Diese Ansicht ist eine Demo-Funktion und soll im Endprodukt nicht erhalten bleiben.

Betätigt man "Ja" springt man in den entsprechenden Text, betätigt man "nein" landet man wieder im Ursprungstext.

WIRD FORTGESETZT ...

## Grundfunktionen Frontend

**Schriftgröße skalieren:** Die Scalierung der Schriftgröße soll die einzige Einstellungsoption des Lesers für den Text sein und sich der dafür vom Gerät vorgegebenen Funktionalität bedienen. Auf Mobilgeräten die Zweifingergeste fürs Zoomen, in Browsern die Strg+ +/- Funktion.

**Skip/Zurück:** Belegt auf dem Knopf oben links. Läd diese Funktion den Elternknoten des Lesepfads, ist kein Elternknoten vorhanden wird ein zufälliger Text mit der Zuordnung "Lorem" und "Einstieg" geladen.