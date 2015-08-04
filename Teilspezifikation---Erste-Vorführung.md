## Konzeption

* [[Optimale Lesbarkeit]]
* [[Semantische Auszeichnung]]

## Datenhaltung

Zu hinterlegen ist ein Text mit zwei bis 3500 Wörtern Inhalt in geeigneter XML Struktur, vergleiche hierzu [[Semantische Auszeichnung]].

Diesem Text sollen zwei Items zugeordnet sein, die aus einem "Namen" und einem "Inhalt" bestehen. 

* **Zuordnung:** Das Themenfeld zu dem der Text gehört. Hier: "Lorem"
* **Gattung:** Nur Binär, entweder "Einstieg" oder "Vertiefung"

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