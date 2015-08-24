**Dies ist ein Konzeptionsartikel, der diskutiert werden kann und soll!**

***

Vergleiche: [Datenbank](https://github.com/typearea/dembelo/wiki/Entwicklung#datenbank)

## Die Konzeption ist abgeschlossen wenn ...
* es eine Handhabung für Knoten und Access-Knoten gibt
* es eine Handhabung für LN-EIGENE, LN-FREMDE und EXTERNE Verlinkungen in den Optionen gibt
* es eine Logik für Metadaten gibt

## Grundlegende Vorgaben

* Ein einmal ins System eingegebener Textknoten kann nicht mehr gelöscht werden
* Jeder Knoten braucht mindestens ein Elternelement und zwei Kindelemente
* Als Elternelement kann ein Themenfeld oder ein anderer Textknoten dienen
* Als Kindelement kann ein Textkonten des Lizenznehmers (LN-EIGEN), ein Textknoten eines anderen Lizenznehmers (LN-FREMD) oder ein externes Vorfinanzierungsportal (EXTERN) dienen.
* Eine EXTERNE-Verlinkung muss regelmäßig auf Gültigkeit überprüft werden und nach Frist durch einen Textknoten ersetzt werden.
* ...

## Konzept eines Textknotens (erste Notizen)

* TEXT: 100 bis 3500 Wörter zzg. Semantik, Silbentrennung und Lautschrift.
* ACCESS: Yes –> THEMENFELD eingeben | No -> Es kann kein THEMENFELD zugeordnet werden
* LIZENSNEHMER
* ARTDIRECTOR (Optional)
* AUTOR (Optional) – Hauptsächlich für Kurztexte, die Inhaltlich einem Knoten entsprechen.

**Zu bedenken**

* Es gibt in der Regel keinen Autor – Die meisten Texte entstehen kooperativ, sie werden eher durch einen Artdirector repräsentiert, als durch die ausführenden Schreiber, die sich gegenseitig mehrmals überarbeiten werden und auf die Zuarbeit von Hilfskräften aus der Recherche zugreifen.

##Metadaten (erste Notizen)

Einem Textknoten sollen Items zugeordnet sein, die aus einem "Namen" und einem "Inhalt" bestehen. 

**Items**
* **ACCESS** Nur Binär, Ja|Nein Vergleiche Issue #66
* **Themenfeld:** Jedem Einstiegsknoten wird ein Themenfeld zugeordnet.
* **Zuordnung:** Jedem Textknoten KANN eine "Geschichte" zugeordnet werden. 