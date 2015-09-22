## Contents

- [Einführung und Zielbestimmung ](#einfhrung-und-zielbestimmung)
    - [Beschreibung des Unternehmens ](#beschreibung-des-unternehmens)
    - [Beschreibung und Hintergründe der geplanten Softwareentwicklung](#beschreibung-und-hintergrnde-der-geplanten-softwareentwicklung)
    - [Begriffsbildung](#begriffsbildung)
    - [Recherchehintergründe](#recherchehintergrnde)
- [Realisierung](#realisierung)
    - [Ausgangssituation  ](#ausgangssituation)
    - [RL1 - Erste Vorführbarkeit](#rl1-erste-vorfhrbarkeit)
    - [RL2 - Erste Veröffentlichung](#rl2-erste-verffentlichung)
    - [RL3 - Statistische Erfassung der Leserbewegungen und Qualitätsmanagement](#rl3-statistische-erfassung-der-leserbewegungen-und-qualittsmanagement)

<!-- end toc -->

# Projektbeschreibung
## Einführung und Zielbestimmung 
### Beschreibung des Unternehmens 
type:area ist ein technischer Hersteller für digitale Textprodukte. Seit fünf Jahren aktiv im Bereich Verlagswesen, eBook Markt und eBook Herstellung, mit Germanistik, Verlagserfahrung und Webentwicklung im Hintergrund.

type:areas Stärke liegt dabei in der Dualität, die sich aus der Kombination eines tiefen, klassischen Verständnisses für Literatur und Publizistik und einem nativen und selbstverständlichen Umgang mit dem Internet und den dahinter stehenden Entwicklungsmethoden, ergibt.

Aus dieser Stärke heraus soll nun eine neue Plattform entwickelt werden, die es Lesern, Autoren und Medienschaffenden ermöglicht literarischen Text in einer nativ digitalen Form zu publizieren, zu konsumieren und für externe Produkte zu nutzen.

Dabei soll die Wertschöpfung so aufgebaut werden, dass die Grundlagen frei Lizenziert werden können und trotzdem möglichst viele Teilnehmer der Medienbranche das System wirtschaftlich nutzen können, ohne sich in Abhängigkeiten zu begeben.

### Beschreibung und Hintergründe der geplanten Softwareentwicklung
Es soll eine vernetzte Textdatenbank mit Leseoberfläche und Redaktionssystem erstellt werden, das literarische Texte nach modernen Lesegewohnheiten zugänglich macht. 

Dabei sollen folgende Ziele in den drei Bereichen der Plattform verfolgt werden:

**Datenhaltung**: Die Texte sollen semantisch, barrierefrei, flexibel, versioniert und vernetzt sein. Sie sollen mit einem beliebig erweiterbaren und nicht einheitlichen Satz an Metadaten ausgestattet sein. Sie sollen nachprüfbar formal fehlerfrei sein, also in Rechtschreibung, Grammatik, Silbentrennung und Auszeichnung. Sie sollen frei und dauerhaft erreichbar sein und in ihrer Ausgabe leseoptimiert.

**Frontend**: Das Lesen muss direkt und granuliert erfolgen. Jegliche Informationen und Gestaltungen die ein Vorurteil über den Text/Inhalt erlauben müssen ausgeschlossen werden. Jegliche Hürden, wie Registrierung, Login und Zahlung, müssen maximal gering gehalten werden. Die Oberfläche muss auf allen Anzeigegeräten und in allen Browsern gleich aussehen. Die Textanzeige soll dabei maximal schlicht und leseoptimiert sein. Die Nutzung erfolgt über maximal drei Schaltflächen und intuitive Gesten auf Mobilgeräten, sowie über Grundfunktionen des Browsers.

**Backend**: Die Texte müssen eingegeben und gepflegt werden können und sie sollen algorithmusgestützt und redaktionell vernetzt werden. Die Lesepfade und das Leseverhalten der Nutzer soll anonymisiert werden, geloggt und statistisch erfasst. 

**Die dahinterstehende Theorie** geht davon aus, dass das Lesen von literarischen Text in digitaler Form durch die Unmenge an Angeboten und Gegenangeboten in Textform, sowie die Textlängen verhindert wird.

Die Menge an digitalen Texten ist so angestiegen, dass eine Navigation leserseitig und eine Sichtbarmachung verlagsseitig mit den bisherigen Mitteln nicht mehr möglich ist. 

Diese Entwicklung ist für das Internet typisch und hat bereits Lösungsansätze hervorgebracht, die darauf basieren, dass man sich nicht mehr in der Gesamtheit der Inhalte zu orientieren versucht, sondern nur innerhalb eines individuell abgesteckten Raums. Realisiert wird dies durch eine individuelle Vernetzung und ein personalisieren der Quellen. Meistens gehen solche Systeme mit einer strickten Beschränkung der Mittel einher. Vergleiche hierzu Twitter, Instagram oder aktuell beme.

Das digitale Lesen das aktuell auf Blogs, Twitter, Facebook und in Onlinemagazinen stattfindet ist granuliert, scrollbar, vernetzt, flexibel, interaktiv und personalisiert. Dem gedruckten Buch entliehene, literarische Texte sind das alles nicht, daher rekrutieren sich die Leser von gekapselten eBooks auch eher aus den Reihen der klassischen Leser, statt eine neue Leserschaft unter den Internetnutzer zu erschließen.

Mit Dembelo soll diese Kapselung aufgebrochen werden und neu zu schaffende, literarische Texte auf das Modell des Internets übertragen werden. 
Dabei sollen die Qualitätsmaßstäbe und Ideale des klassischen Verlagswesens erhalten bleiben aber alle Methoden und Modelle eines solchen verworfen werden. Das bedeutet, dass sich alle Prozesse dem digitalen Leseverhalten beugen müssen und entsprechend neu entwickelt werden.

### Begriffsbildung

Um Dembelo von der klassischen Literaturwissenschaft und Inhaltsproduktion abzugrenzen, sind Begriffe wie Text, Geschichte oder gar Buch zu vermeiden. Stattdessen sollen folgende Begriffe geprägt werden.

* **TEXTKNOTEN / TEXT NODE** – Bei einem Knoten handelt es sich um eine Texteinheit von mindestens 2 und maximal 3500 Wörtern, die mit mindestens 2 maximal 8 anderen Knoten verbunden ist.
* **ZUGANGSKNOTEN / ACCESS NODE** – Ist ein Knoten, der bei der Anwahl eines Themenfelds bei der zufälligen Textauswahl berücksichtigt wird und einem Themenfeld zugeordnet ist. 
* **KOPPLUNG / HITCH** – Ist die Verbindung zwischen zwei Knoten. 
* **THEMENFELD / TOPIC** – Abstrakte Gruppierung von Stories. Beispiel: Krimi, Fantasy.
* **STORY** – Dient der konkreten Gruppierung von Textknoten-Ketten. Die verschiedenen Textknoten-Ketten haben inhaltlich und/oder thematisch etwas gemeinsam und werden deshalb unter der Story gruppiert, Überschneidungen mit anderen Stories oder gar Themenfeldern gibt es jedoch nicht. Beispiel: Eine Story gruppiert sämtliche Fälle (Textknoten-Ketten) eines Krimi-Detektivs oder verschiedene Episoden (Textknoten-Ketten) einer Fantasy-Geschichte, die nicht sämtlich miteinander verbunden sind, sondern sich hinreichend voneinander abgrenzen lassen (durch den zeitlichen Verlauf beispielsweise). 
* **LIZENZNEHMER / LICENSEE** - buchhalterische Einheit mehrerer zusammengehöriger Benutzer
* *Wird fortgesetzt*


### Recherchehintergründe

* Pro Granulierung: http://www.buchreport.de/nachrichten/verlage/verlage_nachricht/datum/2015/06/10/rip-mix-sell.htm
* Contra Granulierung: http://www.deutschlandradiokultur.de/e-book-singles-fuer-99-cent-sind-ein-flop.1270.de.html?dram%3Aarticle_id=322818
* Minimalismus pur: https://medium.com/hundert-eins/beme-hype-luftblase-oder-marketing-geheimwaffe-d5f14ade8ef3
* Vernetztes Lesen: https://www.youtube.com/watch?v=SCoivDX3DFY
* Literatur im Internet: http://www.boersenblatt.net/artikel-start-up__pixelcraftbooks__leipzig.992915.html?nl=newsletter20150722
* eLit als Internet: http://www.xporc.net/2015/02/28/das-e-book-der-zukunft-ist-anders-sie-kennen-es-bereits/

## Realisierung
### Ausgangssituation  
Unter https://github.com/typearea/dembelo wurde ein Repository angelegt, das plattformunabhängig (Windows, Linux und Mac) eine über Vagrant installierbare Version der technischen Basis ermöglicht, um die Entwicklung fortzuführen. Beispielhaft sind bereits zwei Ansichten – Hauptseite und Textanzeige – integriert. 

Der Code steht unter AGPL und ist öffentlich verfügbar.

Enthalten ist ein Webserver, MVC-Framework, diverse Entwicklertools sowie ein Konfigurationsmanagement. Dadurch hat jeder Entwickler dieselbe Konfiguration und Abhängigkeiten müssen nicht mehr bedacht werden.

Die Installation erfolgt anhand der [INSTALL.md](https://github.com/typearea/dembelo/blob/master/INSTALL.md) die dem Repository beiliegt.

### RL1 - Erste Vorführbarkeit
Im ersten Schritt soll Dembelo zukünftigen Mitwirkenden und Investoren vorführbar gemacht werden. Hierfür wird eine Umfassende Konzeption, Grundfunktionalität in der Datenhaltung und Darstellung, Nutzerverwaltung und Login, sowie die Simulation einer Zahlungshürde benötigt.

[[Version 1: Erste Vorführung]]

#### Version 1 ist erreicht, wenn ...

* die technische Funktionsweise des Systems klar ist, 
* die dafür geeigneten technischen Mittel gewählt und implementiert sind
* die Darstellung publikumstauglich umgesetzt ist
* die Nutzerlast getestet ist
* der Import von Inhalten aus [Twine](http://twinery.org/) möglich ist
* die Textknoten in der Datenbank abgelegt und wieder ausgelesen werden können
* der [Leseprozess](https://github.com/typearea/dembelo/wiki/Konzeption-Workflows#leseprozess) realisiert ist.

### RL2 - Erste Veröffentlichung
Im zweiten Schritt soll Dembelo als Veröffentlichungsplattform für einen realen Text dienen. Hierfür wird der endgültige Funktionsumgang in der Darstellung benötigt, eine mit Sozialen Netzwerken Cooperierende Benutzerverwaltung, Zahlungsmodalitäten für Abo, Prepaid und Laterpay, sowie fortgeschrittene Funktionen beim Import und der Inhaltsverwaltung. Es muss ein Konzept und eine rudimentäre Realisierung des Vorfinanzierungsmodells vorliegen.

Vergleiche hierfür [[Version 2: Funktionsausbau]]

#### Version 2 ist erreicht, wenn ...

* man Texte eingeben und editieren kann
* man sich über übliche Wege registrieren und einloggen kann
* man Zahlungsdaten eingeben kann und einen Kauf tätigen
* man angebotene Textknoten durch eine freie Spende unterstützen kann
* der Text leseoptimiert auf allen gängigen Geräten angezeigt wird

### RL3 - Statistische Erfassung der Leserbewegungen und Qualitätsmanagement
Die Lesepfade, wie auch die Bewegungen der Nutzer im System müssen geloggt und aufgearbeitet werden. Die Texte müssen semantisch aufgearbeitet sein und gegen eine DTD validiert werden. Die Texte müssen in ihrer formalen Richtigkeit validiert werden können und potenzielle Verbindungen zwischen Texte müssen automatisch ausgegeben werden können.

Wird fortgesetzt
