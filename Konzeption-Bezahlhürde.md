**Status:** Diskussion, vgl.: [Forumsdiskussion:Bezahlhürde](http://dembelo.de/t/konzept-der-bezahlhuerde/30)
***

## Contents

- [Grundkonzept (fest)](#grundkonzept-fest)
- [Dummy für Version 1](#dummy-fr-version-1)
- ["endgültige" Version](#endgltige-version)

<!-- end toc -->

## Grundkonzept (fest)
Die Herstellungskosten und der Gewinn von einem Text werden getrennt. Die Herstellung eines Textes, also die Kosten für den Autor, den Lektor und den Produzenten/Artdirector/ähnliches werden von interessierten Lesern mit freiwilligen Spenden vorfinanziert. Und nur realisiert, wenn ein Zielwert erreicht wird.

Nach der Erstellung ist der Text frei und kann kostenlos konsumiert werden, Reingewinne erwirtschaften sich über abgeleitete Produkte und über die Dienstleistung der Vernetzung.

Das bedeutet, dass die Preise innerhalb des Systems nicht für den Text berechnet werden, sondern für eine bequeme und optimierte Navigation zwischen den Texten.

## Dummy für Version 1
Bei jeder Kopplung erscheint die Abfrage: Bezahlen? Ja/Nein. Weiterleitung bei _ja_, verbleib auf Seite bei _nein_

## Betaversion
Diese Version soll bereits zur geschlossenen Beta realisiert sein, ohne dass Geld fließt, später soll sie mit https://www.patreon.com/ verbunden werden.

Alle [[Optionsknoten]] haben eine gemeinsame Laufzeit von 14 Tagen, während dieser Zeit wird von jedem Optionsknoten aus, Geld für den allgemein nächsten Textknoten gesammelt. Das heißt, dass das Geld in einen gemeinsamen Pott geht, die Einzelbeträge aber den einzelnen Optionen gutgeschrieben werden, diese Gutschriften werden als Prioritätspunkte und Realisierungsrang im Optionsknoten angezeigt.

Alle 14 Tage wird der Text mit dem höchsten Rang manuell auf [[Schreibprozessknoten]] gesetzt und die Optionen mit den geringsten Werten manuell durch andere Optionen ersetzt oder gelöscht. 

## Endversion
Jeder Optionsknoten hat eine individuelle Ablaufzeit, während der Spenden für exakt diesen Knoten gesammelt werden, wenn am Ende der Ablaufzeit die Zielsumme erreicht wurde, wird der Optionsknoten automatisch auf "Schreibprozessknoten" gesetzt und das Geld umgebucht. 

Ist die Zielsumme nicht erreicht, wird geprüft ob der Elternknoten zwei oder mehr Optionen hat, wenn ja wird die Option in den Papierkorb verschoben, wenn nein, kommt eine Warnung im Backend, dass der Elternknoten nicht mehr valide ist und der wegfallende Optionsknoten muss mit einer neuen Option ersetzt werden.
