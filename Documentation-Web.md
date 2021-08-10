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
**Apache** pour mettre apache a jour il suffit simplement d'effectuer la commande suivante: 
```apt-get install apache2```
## Ajout d'un nouveau site

# Troubleshooting et erreurs fréquentes

