# Organisations des fichiers et des services 
## Web interne
```
Partie configuration:
/
├───etc
    └───apache2
        |-apache2.conf
        └───sites-available
            |-local.conf

Partie php
/
├───var
    └───www
        └───html
            └───woodytoys
                └───local
                    |-index.php
```
Le fichier de configuration par défaut de apache se trouve dans le dossier /etc/apache2
Les fichiers de configuration du virtual host apache se trouvent dans le répertoire /etc/apache2/sites-available
Le fichier du site se trouve quand a lui dans le répertoire /var/www/html/woodytoys/local

## Résolveur
```
/
├───etc
    └───bind
        |-named.conf
        |-named.conf.local
        |-named.conf.options
```
Les fichiers de configuration se trouvent dans le dossier /etc/bind , named.conf renvoie bind vers le fichier contenant les zones et le fichier contenant les paramètres du résolveur.

## SOA interne
```
/
├───etc
    └───bind
        |-named.conf
        |-named.conf.local
        |-named.conf.options
        └───master
            |-1.168.192.in-addr.arpa
            |-local.woodytoys
```
Les fichiers de configuration se trouvent dans le dossier /etc/bind , named.conf renvoie bind vers le fichier contenant les zones et le fichier contenant les paramètres du soa.
Les records sont quant a eux se trouvent dans le dossier master situé également dans le dossier bind.

Les services sont organisés comme sur le schéma du réseau, les containers sont en effet regroupés dans un docker network afin de simuler au mieux un réseau physique. 
# Maintenance
## Ajout / retrait / modification
### Web interne
#### Pour ajouter un site
Il faut ajouter un fichier .conf pour configurer l'hôte virtuel du nouveau site dans le dossier /etc/apache2/sites-available de apache, ainsi que les fichiers du site même dans le dossier /var/www/html/woodytoys/local/[nom du site] .
Il faut également rajouter un Ressource Record dans le SOA interne.
Quand les fichiers sont au bon endroit il faut ensuite aller dans le dossier ou se trouve les fichiers et entrer les commandes suivantes:
```
a2ensite [fichier de configuration du nouveau site].conf
service apache2 reload 
```
#### Retirer un site
Pour désactiver un site il faut aller dans le dossier ou se trouve les fichiers de configuration et effectuer les commandes suivantes:
```
a2dissite [fichier de configuration du site à retirer].conf
service apache2 reload
```
Le site sera alors désactivé jusqu'au moment ou on le réactivera, et si l'on veut supprimer définitivement le site on peut également supprimer les fichiers de configuration, les fichiers du site et les records DNS liés au site.

#### Modification d'un site
Pour modifier un site il suffit de modifier le fichier de configuration .conf ou encore de modifier les fichiers du site même, et de relancer le service avec ```service apache2 reload```

### Base de donnée
Si l'on veut créer un nouvel utilisateur pour avoir différentes permissions sur un nouvel utilisateur, il faut entrer les commandes suivantes dans le service mysql de la base de données:
```
CREATE USER '[nom d'utilisateur]'@'[addresse ip de l'utilisateur]' IDENTIFIED WITH mysql_native_password BY '[mot de passe désiré]';
GRANT ALL PRIVILEGES ON woodytoys.* TO '[nom d'utilisateur]';
```


### Poste utilisateur
Pour créer un nouvel utilisateur il suffit de run l'image docker "poste" dans le network woodytoys en précisant l'ip du poste et le dns qu'il doit utiliser:
```
docker run -it -rm -d --network woodytoys --ip [ip du poste] --dns 192.168.1.2 --name poste_exemple poste
```
Quand l'utilisateur est créé, il faut ensuite modifier son fichier /etc/resolv.conf et insérer l'ip du résolveur

## Mises à jour
### Web interne
Pour mettre apache a jour il suffit simplement d'effectuer les commandes suivantes:
```
sudo service apache2 stop 
sudo apt-get update && sudo apt-get upgrade
apt-get install apache2
```
### Poste utilisateur
Pour mettre à jour les package installés sur le poste, il suffit d'entrer ```sudo apt-get update && sudo apt-get upgrade -y```
### Base de données
Pour mettre à jour mysql l faut d'abord stopper le service avec ```service mysqld stop```, ensuite mettre a jour apt avec ```sudo apt-get update && sudo apt-get upgrade``` et pour finir on update mysql avec ```sudo apt-get install mysql-server``` On peut ensuite rallumer le service. On peut également faire un backup du service avant d'upgrade pour être sur de ne perdre aucune donnée
### Résolveur et SOA interne
Pour mettre à jour bind9:
```
service bind9 stop
apt-get update
apt-get install --only-upgrade bind9
service bind9 start
```
Quand on met à jour le fichier de zone, il faut absolument que le numéro de série du nouveau fichier soit plus haut que l'ancien, on doit donc l'augmenter dans ce fichier à la variable Serial.

# Troubleshooting et erreur fréquentes
## Troubleshooting
### Web interne
1. Vérifier les fichiers de config dans /etc/apache2/sites-available
1. Vérifier le status du serveur apache : ```service apache2 status```
1. Vérifier les logs
1. Vérifier depuis les postes si on y à accès via lynx ```lynx www.local.woodytoys```
### Base de données
1. Vérifier l'état du service ```systemctl status mysql```
1. Vérifier les utilisateurs et leurs persmissions ```show user, host from mysql.user;``` et ```show grants for '[utilisateur]'@'[host]' ```
1. Vérifier si les sites web externe et interne ont bien accès à celle-ci
### Résolveur et SOA interne
1. Vérifier la configuration des fichiers dans /etc/bind
1. Vérifier le status de bind : ```service bind9 status```
1. Utiliser ```named-checkconf```ou ```named-checkzone [zone] [chemin vers le fichier]```
1. Vérifier les logs
1. Utiliser dig, ping de manière à voir si il y a un soucis au niveau d'un des deux services

### Docker et réseau interne
1. ```docker ps``` pour voir si les containers tournent bien et quels ports sont utilisés
1. ```docker network inspect woodytoys ``` pour voir si les containers sont bien dans le réseau docker
1. ```sudo netstat -plnt``` pour voir si les ports sont bien en cours d'utilisation sur le VPS

## Erreurs fréquentes
### Apache
1. Erreur d'accès à cause d'un manque de droit de lecture sur les dossiers d'un site => ```chmod``` ou ```chown```
1. Erreur d'accès parce que le chemin précisé dans le paramètre Directory du fichier .conf n'est pas le bon chemin
1. Erreur d'accès car le site est en conflit avec la configuration par défaut 000-default.conf => il faut désactiver cette configuration avec ```a2dissite 000-default.conf```
1. Erreur car le port précisé dans la configuration est déjà utilisé, dans ce cas on peut utiliser ```sudo netstat -tulpn | grep LISTEN``` pour voir si le port est effectivement utilisé et voir quelle décision prendre si il y a bel et bien un conflit de ports

### Bind
1. Oubli de l'ouverture des ports 53 tcp/udp sur le container docker
1. Fautes de frappes dans les fichiers de configuration
1. Problème d'accès car on oublie de rendre le service accessible en ligne dans le fichier named.conf.options avec ```listen-on port 53 {any; };```

# Sources
https://www.linuxbabe.com/debian/dns-resolver-debian-10-buster-bind9
https://wiki.debian.org/Bind9#File_.2Fetc.2Fbind.2Fnamed.conf
https://github.com/wklaebe/bind9/blob/master/debian/named.conf.default-zones
https://www.installerunserveur.com/configuration-bind9
https://www.digitalocean.com/community/tutorials/how-to-configure-bind-as-a-caching-or-forwarding-dns-server-on-ubuntu-14-04
https://opensource.com/article/17/4/build-your-own-name-server
https://manpages.debian.org/jessie/bind9/named.8.en.html#SYNOPSIS