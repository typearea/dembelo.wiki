Diese Teilspezifikation beschreibt, was geschehen sein muss, um den [Meilenstein 1 - Erste Vorführbarkeit](https://github.com/typearea/dembelo/milestones/MS%201%20-%20Erste%20Vorf%C3%BChrbarkeit) abzuschließen.

Mit dem Abschluss von MS 1 ist auch Version 1 der Software abgeschlossen.

##Bedingungen
###Funktionsweise des Systems (Konzeption)

1. Es gibt ein Konzept der Datenhaltung
2. Es gibt ein Konzept für Textknoten
3. Es gibt ein Konzept für Metadaten
4. Es gibt ein Konzept für die Kopplung der Textknoten 
5. Es gibt ein Konzept für den Textimport
6. Es gibt ein Konzept für die Nutzerverwaltung
7. Es gibt ein Konzept des Backends
8. Die Workflows sind definiert

###Darstellung 

1. Die Startseite ist gestaltet und klickbar
2. Reiner Text wird bestmöglich angezeigt
3. Die Zahlungshürde ist gestaltet und getextet
4. Der Kopplungsbereich ist gestaltet
5. Login und Registrierung ist gestaltet
6. Metadatenausgabe ist gestaltet
7. Der Ansichtsdummy des Lesezeichens ist gestaltet

###Funktionalität

1. Ein Leser kann sich registrieren, einloggen und ausloggen
2. Ein Leser kann ein Themenfeld anklicken und wird durch einen Zufallsgenerator zu einem Zugangsknoten geleitet.
3. Über die Kopplung gelangt ein Leser mittels der Zahlungshürde zu einem weiteren Textknoten
4. Die Zahlungshürde fragt die Zahlungsbereitschaft ab: Ja/Nein und verhält sich entsprechend
5. Der Leser kann zum vorangegangenen Textknoten zurückkehren und einen anderen Zugangsknoten aufrufen
6. Der Lizenznehmer kann twine-Dateien hochladen und aktualisieren
7. Twinedateien werden auf Verlinkungsebene validiert und nicht valide Textknoten werden ausgegeben.
8. Textknoten können erste Metadaten angefügt werden

###Vorführaufbau

1. Es gibt einen Lizenznehmer TEST_LN, mit einem Testnutzer TEST_USER
2. TEST_USER kann bis zu acht twine-Dateien mit bis zu acht Zugangsknoten hochladen
3. Die Testdateien haben beliebig viele Textknoten die jeweils zwei bis acht Kopplungen aufweisen
4. Die Textknoten enthalten reinen Text, ohne semantische Auszeichnung 
5. Kopplungen sind nur innerhalb der twine-Datei möglich, Endknoten werden als nicht valide angezeigt

## Konzepte und Diskussionen
* [[Konzeption Datenhaltung]] – Enthält Konzept für Textknoten, Metadaten und Verlinkung
* [[Konzeption Lesbarkeit]] – Enthält Gestaltungskonzept für Startseite und Textansicht
* [[Konzeption Nutzerverwaltung]]
* [[Konzeption Workflows]]
* [[Konzeption Datenimport]]

## Design

Benötigt wird ein Designkonzept mit:
* Einem modernen Farbschema. Gedeckt, zurückhaltend, kontrastreich, bevorzugt S/W oder Grau
* Einheitliche Gestaltung für Buttens und Formularelemente
* Hintergrundkonzept und "Rahmen" für die Themenfelder auf der Startseite
* Logo (Bevorzugt Oktopus wegen der 8 Optionen)

Das Design muss in CSS umgesetzt werden, Responsive und für alle Ausgabegeräte angepasst sein.

## Typographie

Folgende Aspekte müssen diskutiert und beschlossen werden:
* Textart (Zu Diskutieren: Serifen? Ja/Nein)
* Nutzungsbedingungen und/oder Lizenz der Schriftart
* Farbkontrast Hintergrund Schrift (Der Hintergrund sollte nicht strahlend weiß sein, weil das schon ziemlich hell ist, Invers-Funktion)
* Schriftgröße in Abhängigkeit zur Auflösung/Bildschirmgröße

## Darstellung und Verhalten Frontend
Benötigt werden folgende Darstellungselemente, hier verlinkt mit den Mockups aus der Dropbox.

1. [Startseite](https://www.dropbox.com/s/19ggoxq86stg70h/Mockup_RL1_Startseite%20%2812%29.png?dl=0)
2. [Textdarstellung](https://www.dropbox.com/s/9b5pqkg3g4hi1gi/Mockup_RL1_Text%20%2813%29.png?dl=0)
3. [Metadatenausgabe](https://www.dropbox.com/s/x0cvs61jj4ftbzx/Mockup_RL1_Metadaten%20%2814%29.png?dl=0)
4. [Optionsauswahl](https://www.dropbox.com/s/ocjk1cmrwqo1vty/Mockup_RL1_Optionen%20%2815%29.png?dl=0)

### Startseite

![Mockup Startseite](http://www.typearea.de/wp-content/gallery/dembelo/Mockup_RL1_Startseite-12.png)

Auf der Startseite befinden sich drei Knöpfe über die selbe Breite wie das Themenfeld. 

* Der linke Knopf hat das Logo "Neuladen" und ist ausgegraut und ohne Funktion
* Der mittlere Knopf hat das Logo "Info" und öffnet ein DIV wie in der Ansicht 5
* Der rechte Knopf hat das Logo "Menü" und öffnet ein Dropdown mit den Optionen Registrieren und Login. Vergleiche hierzu Nutzerverwaltung.

Das **Themenfeld** ist in 10 Bereiche aufgeteilt.
* Feld 1 ist ein Slider, dem drei Grafiken hinterlegt sind. Die Anzahl der Grafiken wird durch Punkte zentriert am unteren Rand der Fläche angezeigt Beim Anklicken wechselt die Grafik. Keine weitere Funktion.
* Feld 2 ist mit einer farbigen Grafik hinterlegt und enthält den Text "Lorem", beim anklicken wird ein zufälliger Text mit der Zuordnung "Lorem" und "Einstieg" aufgerufen.
* Feld 3 bis 9 mit einer ausgegrauten Grafik hinterlegt und ohne Funktion.
* Feld 10 enthält eine Werbegrafik, die beim Anklicken auf den Dembelo Github führt.

Aussehen:
* Auch auf Monitoren, soll die Darstellung eher im "Hochkant"-Format erfolgen, da dies auch der Textdarstellung entspricht.

**Frage:** Design?

**Issues:** #53 - Gestaltung des Hauptmenüs

### Textdarstellung

![Textansicht](http://www.typearea.de/wp-content/gallery/dembelo/Mockup_RL1_Text-13.png)

* Zu realisieren ist reiner Fließtext, explizit ohne Überschriften, Einschübe, Bilder, Tabellen oder ähnliches. 
* Der Text wird einspaltig gescrollt, keine irgendwie gearteten Seitenwechsel oder Umbrüche. 
* Der Text soll barrierefrei codiert sein, um von Hilfsmitteln wie Vorlesesoftware optimal wiedergegeben werden zu können.
* Die Textdarstellung soll auf allen Bildschirmgrößen und -arten möglichst optimal lesegeeignet sein und auf allen HTML-Rendering-Engines laufen. 
* Zu berücksichtigen ist, dass der Text gescrollt wird, daher kann er auch auf breiten Monitoren nur in einer Spalte dargestellt werden. Die Zeilenlänge muss optimiert werden, der Freiraum irgendwie abgedunkelt, damit der Monitor nicht so hell strahlt.

Zur Diskussion und Realisierung vergleiche [[Optimale Lesbarkeit]]

**Issues:** #69 - Lesebereich einschränken

### Metadaten

![Metadaten](http://www.typearea.de/wp-content/gallery/dembelo/Mockup_RL1_Metadaten-14.png)

In einem DIV wird der Lizenznehmer, ggf. Story, Autor, Artdirektor angezeigt. Das CC-by-sa Logo und ein Share-Butten der die [[URL]] des Textes ausgibt.

### Kopplung

![Kopplung](http://www.typearea.de/wp-content/gallery/dembelo/Mockup_RL1_Optionen-15.png)

Angezeigt werden sollen drei gleichberechtigte Optionen. Der ihnen hinterlegte Link/die hinterlegte URL sollen nicht bei Mousover oder durch Browserfunktionen einsichtig sein. Genauso darf die hinterlegte URL nicht aus dem Quellcode ausgelesen werden können. 

Vor die Optionen wird ein Dummytext als Zahlungspflichthinweis gesetzt.

Nach dem Anklicken einer Option wird ein Popup/DIV angezeigt, mit dem Hinweis, das hier eine Bezahlhürde liegen würde und der Frage ob man bereit wäre 10 ct zu bezahlen mit einer "Ja/Nein" Option. Diese Ansicht ist eine Demo-Funktion und soll im Endprodukt nicht erhalten bleiben.

Betätigt man "Ja" springt man in den entsprechenden Text, betätigt man "nein" landet man wieder im Ursprungstext.

##Benötigte Testdaten

Für die Vorführung werden folgende Datensätze benötigt:

* TEST_LIZENZNEHMER: Muster Verlag
* TEST_BENUTZER: Muster Autor
* TEST_DATEI: Lorem, mit TEST_STORY: Lorem (Hierarchische Vernetzung)
* TEST_DATEI: Kurzgeschichten, mit Kurzgeschichtensammlung (Gleichwertige Vernetzung)
* LESER: Können mit der eigenen eMail-Adresse angelegt werden.
* ggf. zu ergänzen
