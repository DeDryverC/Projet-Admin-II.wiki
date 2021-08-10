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

## Ajout d'un nouveau site

# Troubleshooting et erreurs fréquentes

