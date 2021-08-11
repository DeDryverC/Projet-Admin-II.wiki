# Organisation des fichiers
```
Web public
    │---DockerFile
    ├───config
    │   │---apache2.conf
    │   └───sites-available
    │         |-b2b.conf
    │         |-vitrine.conf
    └───www
        ├───b2b
        │     |-index.php
        └───vitrine
              |-vitrine.html
```

Dans le dossier Web public on trouve le DockerFile du service ainsi que 2 dossiers:
1. Le dossier config qui contient le fichier de configuration du serveur apache et les configurations des Virtual hosts des deux sites
1. Le dossier www qui contient les fichiers html et php des deux sites de WoodyToys
# Maintenance

## Ajout/Retrait/Modification d'un site
### Pour ajouter un site
Il faut ajouter un fichier .conf pour configurer l'hôte virtuel du nouveau site dans le dossier /etc/apache2/sites-available de apache, ainsi que les fichiers du site même dans le dossier /var/www/woodytoys/[nom du site] .
Il faut également ajouter le site dans le fichier de zone du DNS externe et lui attribuer un nom de domaine.
Quand les fichiers sont au bon endroit il faut ensuite aller dans le dossier ou se trouve les fichiers et entrer les commandes suivantes:
```
a2ensite [fichier de configuration du nouveau site].conf
service apache2 reload 
```
### Retirer un site
Pour désactiver un site il faut aller dans le dossier ou se trouve les fichiers de configuration et effectuer les commandes suivantes:
```
a2dissite [fichier de configuration du site à retirer].conf
service apache2 reload
```
Le site sera alors désactivé jusqu'au moment ou on le réactivera, et si l'on veut supprimer définitivement le site on peut également supprimer les fichiers de configuration, les fichiers du site et les records DNS liés au site.

### Modification d'un site
Pour modifier un site il suffit de modifier le fichier de configuration .conf ou encore de modifier les fichiers du site même, et de relancer le service avec ```service apache2 reload```

## Mise a jour des différents logiciels
#### Apache
Pour mettre apache a jour il suffit simplement d'effectuer les commandes suivantes: 
```
sudo service apache2 stop 
sudo apt-get update && sudo apt-get upgrade
apt-get install apache2
```
#### MySql
Il faut d'abord stopper le service avec ```service mysqld stop```, ensuite mettre a jour apt avec ```sudo apt-get update && sudo apt-get upgrade```
et pour finir on update mysql avec ```sudo apt-get install mysql-server```
On peut ensuite rallumer le service.
On peut également faire un backup du service avant d'upgrade pour être sur de ne perdre aucune donnée




# Troubleshooting et erreurs fréquentes
## Troubleshooting
* Dans le cas ou le serveur web ne fonctionnerait pas correctement, des informations a propos des erreurs pourraient se trouver dans 2 fichiers logs:
1. /var/log/apache2/error.log
1. /var/log/apache2/access.log

* On peut également vérifier que le service tourne correctement en utilisant la commande ```sudo systemctl restart apache2``` ou avec ```sudo systemctl status apache2```
* On peut tester la configuration du serveur apache avec ```sudo apache2ctl -t``` depuis le dossier /etc/apache2

## Erreurs fréquentes
* Erreur d'accès à cause d'un manque de droit de lecture sur les dossiers d'un site => ```chmod``` ou ```chown```
* Erreur d'accès parce que le chemin précisé dans le paramètre Directory du fichier .conf n'est pas le bon chemin
* Erreur d'accès car le site est en conflit avec la configuration par défaut 000-default.conf => il faut désactiver cette configuration avec ```a2dessite 000-default.conf```
* Erreur car le port précisé dans la configuration est déjà utilisé, dans ce cas on peut utiliser ```sudo netstat -tulpn | grep LISTEN``` pour voir si le port est effectivement utilisé et voir quelle décision prendre si il y a bel et bien un conflit de ports

# Sources
* https://upcloud.com/community/tutorials/fix-common-problems-apache2/
* https://www.a2hosting.com/kb/developer-corner/apache-web-server/viewing-apache-log-files
* https://docs.gandi.net/fr/simple_hosting/erreurs_courantes/apache.html
* https://www.digitalocean.com/community/tutorials/how-to-troubleshoot-common-apache-errors
* https://www.cyberciti.biz/faq/star-stop-restart-apache2-webserver/
* https://doc.ubuntu-fr.org/apache2
* https://httpd.apache.org/docs/2.4/vhosts/examples.html
* https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-18-04
* https://ostechnix.com/configure-apache-virtual-hosts-ubuntu-part-1/
* https://dev.mysql.com/doc/mysql-tutorial-excerpt/8.0/en/apache.html
* https://hub.docker.com/r/oberd/php-8.0-apache