# Vidéo de démo du service
La vidéo de démonstration de ce service est disponible [ici](https://ephec-my.sharepoint.com/:v:/g/personal/he201872_students_ephec_be/EUZKw7G0AmdBvsDYOZdkZggB9wuvRTZjvW_ABezlD8mNWA?e=wN2HRa)
# Organisation des fichiers
## Web interne
```
Partie configuration:
/
├───etc
    └───apache2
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

## Résolveur
```
/
├───etc
    └───bind
        |-named.conf
        |-named.conf.local
        |-named.conf.options
```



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

Les fichiers des différents services sont organisés comme indiqué ci-dessus, selon les pratiques courantes de chaque logiciel utilisé: apache et bind.
# Etat du service

### Web interne
- [x] Le site est accessible depuis l'intérieur du réseau
- [x] Le site est inaccessible depuis internet
- [x] Le site est dynamique et permet l'ajout et l'affichage de données dans une base de données avec php/mysql
### Résolveur
- [x] Le résolveur est déployé et configuré sur les postes des utilisateurs
### SOA interne
- [x] Le serveur DNS interne est disponible
- [x] Les services internes sont renseignés dans la zone interne
- [x] La zone reverse est configurée
- [x] La zone interne n'est pas accessible de l'intérieur
### Postes des utilisateurs
- [x] Les postes ont un adressage ip correspondant au schéma réseau
- [x] Les postes possèdent les logiciels adéquats pour tester les service: lynx, mutt et dig
- [x] Chaque poste à accès aux services internes et externe