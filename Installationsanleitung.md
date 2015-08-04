## Installation mit Vagrent

Vagrant ist ein Tool zur Verwaltung von virtuellen Maschinen. Dembelo nutzt es, um für VirtualBox eine virtuelle Maschine aus dem Internet herunterzuladen und für Dembelo korrekt zu konfigurieren.

Falls man selber bereits einen Webserver mit PHP betreibt, bietet sich die Installation ohne Vagrant an.
Installation mit Vagrant

### Voraussetzungen:

* VirtualBox (Webseite|Installation)
* Vagrant(Webseite|Download)
* git (Webseite|Download)
* NFS-Server
* unter Windows: vagrant plugin install vagrant-winnfsd (mehr Informationen)
* unter Linux: mit Hilfe der üblichen Paketverwaltung

### Installation: 
* Klone das Git-Repository mit: git clone https://github.com/typearea/dembelo.git
* wechsle in das neu angelegte Verzeichnis dembelo : cd dembelo
* installieren dort die Git-Submodule: git submodule update --init
* starte Vagrantbox: vagrant up (kann beim ersten Mal ein Weilchen dauern)
* per ssh in der Vagrantbox einloggen: vagrant ssh
* ins Installationsverzeichnis wechseln: cd /vagrant/www/
* externe PHP-Abhängigkeiten installieren: composer update
* Bilder/JS/CSS kompilieren: php app/console assetic:dump --env=prod
* Dembelo im Browser aufrufen: http://33.33.33.100
* Vagrantbox schließen: vagrant halt

## Installation ohne Vagrant

Mit einem beliebigen Webserver und einem aktuellen PHP (>5.3.9) kann man Dembelo auch ohne Vagrant in Betrieb nehmen.

* Git-Repository klonen: git clone git@github.com:typearea/dembelo.git
* ins Installationsverzeichnis wechseln: cd dembelo/www/
* externe PHP-Abhängigkeiten installieren: composer update
* Document Root des Webservers auf das dembelo/www/web/-Verzeichnis verweisen lassen
* Je nach Konfiguration Dembelo im Browser aufrufen.