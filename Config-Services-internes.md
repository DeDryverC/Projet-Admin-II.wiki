# Organisation des fichiers
## Web interne
```
Partie configuration:
/
├───etc
    └───apache2
        |-local.conf

Partie php
/
├───var
    └───www
        └───html
            └───woodytoys
                └───local
                    |-local.conf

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