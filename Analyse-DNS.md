## Besoins Techniques
Le client a besoin d'un service de résolution de noms de domaines, il n'a pas de demandes particulières par rapport à celui ci
## Solutions possibles
- BIND9: IPv6, DNSSEC, RRL
- dnsmasq: IPv6, lightweight, DNSSEC
- PowerDNS: IPv6, low memory, DNSSEC

## Solution choisie
### BIND9 :
- Il couvre toutes les fonctionnalités DNS de base
- Gratuit et distribué avec debian
- Nous n'avons pas besoin d'API car pas besoin d'automatisation de la configuration

## Etapes de configuration