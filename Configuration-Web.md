# Organisation des fichiers
```
Web public
    │---DockerFile
    ├───config
    │   │   apache2.conf
    │   └───sites-available
    │         |-b2b.conf
    │         |-vitrine.conf
    └───www
        ├───b2b
        │     |-index.php
        └───vitrine
              |-vitrine.html
```
Les fichiers du service web sont agencés comme ci-dessus. Les fichiers du site vitrine ainsi que celui du site pour les revendeurs sont situés dans le dossier www. Les fichiers de configuration des deux sites sont dans le dossier sites-available. Cette organisation des fichiers à été faite en suivant le fonctionnement d'apache.
# Etat du service
N'ayant actuellement pas de DNS configuré il m'est impossible de tester le bon fonctionnement du site