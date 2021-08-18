# Vidéo de démo
La vidéo de démonstration de ce service est disponible [ici](https://ephec-my.sharepoint.com/:v:/g/personal/he201872_students_ephec_be/EUZKw7G0AmdBvsDYOZdkZggBoLx8AF94nbae30ioTW3VZA?e=DgUxKk)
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
- [x] La vitrine est accessible à tous sur le site l1-4.ephec-ti.be
- [x] Le site pour les revendeurs est accessible à tous sur le site b2b.l1-4.ephec-ti.be et il permet bien d'encoder les données sur la base de données avec php/mysql
- [x] La base de données tourne et un utilisateur est créé pour donner l'accès aux revendeurs

