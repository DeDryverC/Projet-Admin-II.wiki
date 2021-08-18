# Organisations des fichiers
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


### Utilisateur
Pour créer un nouvel utilisateur il suffit de run l'image docker "poste" dans le network woodytoys en précisant l'ip du poste et le dns qu'il doit utiliser:
```
docker run -it -rm -d --network woodytoys --ip [ip du poste] --dns 192.168.1.2 --name poste_exemple poste
```
Quand l'utilisateur est créé, il faut ensuite modifier son fichier /etc/resolv.conf et insérer l'ip du résolveur

## Mises à jour


# Troubleshooting et erreur fréquentes
# Sources