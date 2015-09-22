## Contents

- [Leseprozess](#leseprozess)
- [Ungerichteter Leseeinstieg](#ungerichteter-leseeinstieg)
- [Gerichteter Leseeinstieg über einen ACCESS-Knoten](#gerichteter-leseeinstieg-ber-einen-accessknoten)
- [Gerichteter Leseeinstieg über einen Knoten ohne ACCESS](#gerichteter-leseeinstieg-ber-einen-knoten-ohne-access)
- [Vorfinanzierung allgemein](#vorfinanzierung-allgemein)

<!-- end toc -->

**Dies ist ein Konzeptionsartikel, der diskutiert werden kann und soll!**

***

Vergleiche vorerst: [[Workflows (Draft)]]

Die Abläufe sind für die Endversion konzipiert, Funktionen die erst später umgesetzt werden sollen sind *kursiviert*

## Leseprozess

* Textknoten wird angezeigt
* Am Textende wir der Lizenznehmer des Knotens angezeigt, ggf. Titel der Story, Titel des Knotens und Artdirector oder Autor. 
* Über eine [[Share-Funktion]] wird die [[URL]] des Knotens nach Außen gegeben.
* Es werden mindestens zwei maximal acht Optionen angezeigt über die man weiterlesen kann.
* Bei der Auswahl einer internen Option wird eine [[Bezahlhürde]] ausgelöst.
* Ist der Leser nicht eingeloggt wird er aufgefordert sich zu Registrieren oder einzuloggen.
* *Bei einer Registrierung werden Bezahleinstellungen abgefragt.*
* Bei gültigem Login wird die Zahlung verbucht und der Leser direkt zum nächsten Textknoten weitergeleitet.
* *Bei Externen Optionen wird ein Hinweis angezeigt, dass diese Option noch nicht realisiert wurde, man sie aber unterstützen kann. Auswahloptionen "Unterstützen|zurück"*
* *Wählt der Leser "Unterstützen" wird er zur Vorfinanzierung weitergeleitet, sein Leseinteresse wird gespeichert und er wird informiert, sobald diese Option realisiert wurde.*
* *Wählt der Leser "zurück" wird er zur Optionsauswahl des Textknoten zurückversetzt.*
* Der Leseprozess wiederholt sich.


## Ungerichteter Leseeinstieg

* Der Leser kennt Dembelo als Plattform, weiß aber nicht, was er lesen soll
* Es wird www.dembelo.de aufgerufen und die [[Startseite]] angezeigt
* Der Leser wählt ein Themenfeld und bekommt über einen [[Generator]] einen ACCESS-Konten angezeigt
* *Der Leser hat die Möglichkeit diesen Text abzuwählen, indem er im Hauptmenü den Button "Skip" betätigt*
* *Das System merkt sich diese Abwahl und wird dem Nutzer diesen ACCESS-Konten für drei Monate nicht mehr anzeigen*
* *Wählt ein Leser alle zum Themenfeld gehörenden ACCESS-Konten ab, wird er auf die Startseite zurückgeleitet und bekommt den Hinweis: "Du bist einmal durch, wähle ein anderes Themenfeld"* 
* *Die abgewählten ACCESS-Konten des "leeren" Themenfelds werden wieder resetet und stehen sofort wieder zur Verfügung*
* Es folgt ein Leseprozess.

## Gerichteter Leseeinstieg über einen ACCESS-Knoten

* Der Leser folgt einem Link zu einem ACCESS-Konten
* Ihm wird der gewählte Textknoten angezeigt
* *Er hat die Möglichkeit den Textknoten abzuwählen, indem er im Hauptmenü auf den Button "Skip" drückt*
* *Betätigt der Leser den Skip-Button, oder den Home-Button, wird ihm ein Informationsfeld angezeigt, dass er dabei ist den gewählte Inhalt zu verlassen. Auswahloptionen "Bleiben|Wechseln"
* *Wechselt der Leser den ACCESS-Konten, oder kehrt zur Startseite zurück, wird er wie ein Leser mit* Ungerichtetem Leseeinstieg *behandelt. Der abgewählte Textknoten wird jedoch nicht gesperrt*
* Wählt er "Bleiben" folgt ein Leseprozess.

## Gerichteter Leseeinstieg über einen Knoten ohne ACCESS

* Der Leser folgt einem Link zu einem Konten ohne ACCESS
* Ihm wird der gewählte Textknoten angezeigt
* Gehört der Knoten zu keiner Story, ist die Skip-Funktion ausgegraut, es folgt ein Leseprozess. Der Leser hat die Möglichkeit über den Home-Button zur Startseite zurück zu kehren
* Betätigt der Leser den Home-Button, wird ihm ein Hinweis angezeigt, dass er dabei ist den gewählten Inhalt zu verlassen. Auswahloptionen "Bleiben|Wechseln"
* *Wechselt der Leser zur Startseite, wird er wie ein Leser mit* Ungerichtetem Leseeinstieg *behandelt*
* Gehört der Textknoten zu einer Story, wird über dem Text ein Hinweis angezeigt, dass der gewählte Text kein Einstiegsknoten ist und wahrscheinlich Vorwissen erfordert. Über die Skip-Funktion kann der Leser zum ACCESS-Knoten der der Story wechseln und wird dort wie ein Leser mit Gerichtetem Leseeinstieg behandelt.

## Vorfinanzierung allgemein

* Die Option auf einen Textknoten wird als Textknoten mit dem Item OPTION angelegt.
* Sie enthält den Optionstext, einen Teaser und einen Erfolgsbetrag
