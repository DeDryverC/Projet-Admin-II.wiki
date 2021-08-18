# Organisation des fichiers
## Web interne
```
/
├───etc
    └───apache2
        |-local.conf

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
# Etat du service