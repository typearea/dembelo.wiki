# Projektbeschreibung
## Einführung und Zielbestimmung 
### Beschreibung des Unternehmens 
type:area ist ein technischer Hersteller für digitale Textprodukte. Seit fünf Jahren aktiv im Bereich Verlagswesen, eBook Markt und eBook Herstellung, mit Germanistik, Verlagserfahrung und Webentwicklung im Hintergrund.

type:areas Stärke liegt dabei in der Dualität, die sich aus der Kombination eines tiefen, klassischen Verständnisses für Literatur und Publizistik und einem nativen und selbstverständlichen Umgang mit dem Internet und den dahinter stehenden Entwicklungsmethoden.

Aus dieser Stärke heraus soll nun eine neue Plattform entwickelt werden, die es Lesern, Autoren und Medienschaffenden ermöglicht literarischen Text in einer nativ digitalen Form zu publizieren und zu konsumieren. 

### Beschreibung und Hintergründe der geplanten Softwareentwicklung
Es soll eine vernetzte Textdatenbank mit Leseoberfläche und Redaktionssystem erstellt werden, das literarische Texte nach modernen Lesegewohnheiten zugänglich macht. 

Dabei sollen folgende Ziele in den drei Bereichen der Plattform verfolgt werden:

**Datenhaltung**: Die Texte sollen semantisch, barrierefrei, flexibel, versioniert und vernetzt sein. Sie sollen mit einem beliebig erweiterbaren und nicht einheitlichen Satz an Metadaten ausgestattet sein. Sie sollen formal fehlerfrei sein, also in Rechtschreibung, Grammatik, Silbentrennung und Auszeichnung. Sie sollen frei und dauerhaft erreichbar sein und in ihrer Ausgabe leseoptimiert.

**Frontend**: Der Leser soll ohne Suchfunktion, Kategorisierung oder Navigation, sondern durch das Lesen selbst möglichst schnell dazu gebracht werden, etwas zu lesen was ihn ausreichend befriedigt, um weiter zu lesen und dieser Zustand soll dann maximal lange aufrecht erhalten werden. Dabei zahlt der Leser nicht für den bereits existierenden Text, sondern für die Möglichkeit sich zwischen mehreren weiterführenden Texten entscheiden zu können (Also für die Nutzung der Plattform) und für die Erstellung weiterführender Texte.

**Backend**: Die Texte müssen eingegeben und gepflegt werden können und sie sollen algorithmusgestützt und redaktionell vernetzt werden. Die Lesepfade und das Leseverhalten der Nutzer soll anonymisiert werden, gelogt und statistisch erfasst. 

**Die dahinterstehende Theorie** geht davon aus, dass das Lesen von literarischen Text in digitaler Form durch die Unmenge an Angeboten und Gegenangeboten in Textform verhindert wird.

Die Menge an digitalen Texten ist so angestiegen, dass eine Navigation leserseitig und eine Sichtbarmachung verlagsseitig mit den bisherigen Mitteln nicht mehr möglich ist. 

Diese Entwicklung ist für das Internet typisch und hat bereits Lösungsansätze hervorgebracht, die Navigation über den „Flow“ z.B., also die Orientierung in ungeordneten Kontexten durch individuelle vernetzung und ein personalisieren der Quellen. Meistens gehen solche Systeme mit einer strickten Beschränkung der Mittel einher. Vergleiche hierzu Twitter, Instagram oder aktuell beme.

Das digitale Lesen das aktuell auf Blogs, Twitter, Facebook und in Onlinemagazinen stattfindet ist granuliert, scrollbar, vernetzt, flexibel, interaktiv und personalisiert. Dem gedruckten Buch entliehene, literarische Texte sind das alles nicht, daher rekrutieren sich die Leser von gekapselten eBooks auch eher aus den Reihen der klassischen Leser, statt eine neue Leserschaft unter den Internetnutzer zu erschließen.

Mit Dembelo soll eine Plattform geschaffen werden, die demonstriert wie literarische Texte in der Funktionsweise des Internets aufbereitet und gelesen werden können. Um Teilnehmern der klassischen Verlagsbranche die Möglichkeiten der Digitalität zu demonstrieren, Machern aus anderen Medienbereichen wie Serie, Film und Spiel, Text als Form der Inhaltsvermittlung und Ergänzung wieder reizvoll zu machen und um Internetnutzer und Internetleser zu literarischen Texten zu bringen. Aber auch um dem Status „Autor“ zu einer Berufsform mit Grundeinkommen zu verhelfen, weil das Konzept ein anhaltendes und kontinuierliches Schreiben in kleinen Einheiten benötigt.

## Realisierung
### Aktuelle Situation  
Unter https://github.com/typearea/dembelo wurde ein Repository angelegt, das plattformunabhängig (Windows, Linux und Mac) eine über Vagrant installierbare Version der technischen Basis ermöglicht, um die Entwicklung fortzuführen. Beispielhaft sind bereits zwei Ansichten – Hauptseite und Textanzeige – integriert. 

Der Code steht unter GPL und ist öffentlich verfügbar.

Enthalten ist ein Webserver, MVC-Framework, diverse Entwicklertools sowie ein Konfigurationsmanagement. Dadurch hat jeder Entwickler dieselbe Konfiguration und Abhängigkeiten müssen nicht mehr bedacht werden.

Die Installation erfolgt anhand der readme.nd die dem Repositoty beiliegt.

### Erste Veröffentlichung
Im ersten Schritt soll Dembelo als Veröffentlichungsplattform für einen einzigen Entscheidungsroman dienen. Hierfür wird eine Grundfunktionalität in der Datenhaltung, Nutzerverwaltung und Login, sowie eine erste Zahlungshürde benötigt.

Eine Beschreibung der Funktionalität und Nutzungsweise findet sich im folgenden [Video](https://www.dropbox.com/s/rqslzykaq1b26xr/Erstes-Click-Demo.mp4?dl=0) Achtung: Ton sehr leise

Die darin enthaltenen MockUps sind auch als [PDF](https://www.dropbox.com/s/s9u8o4a4wkkpouv/Dembelo.pdf?dl=0) hinterlegt

Wird fortgesetzt ...
