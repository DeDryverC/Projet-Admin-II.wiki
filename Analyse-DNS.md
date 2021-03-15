## Besoins Techniques
Le client a besoin d'un serveur DNS qui fera office de SOA Externe
## Solutions possibles
1. BIND9: 
 + IPv6
 + DNSSEC
 + RRL
2. dnsmasq: 
 + IPv6 
 + Lightweight
 + DNSSEC
3. PowerDNS: 
 + IPv6
 + Low memory
 + DNSSEC

## Solution choisie
### BIND9 :
- Il couvre toutes les fonctionnalités DNS de base
- Gratuit et distribué avec debian
- Nous n'avons pas besoin d'API car pas besoin d'automatisation de la configuration
- Il peut implémenter DNSSEC

## Etapes de configuration
- [ ] Installer bind9 avec apt
- [ ] Configurer la délégation au niveau de la zone parent
- [ ] Configurer le NS sur le port 53
- [ ] Le NS doit répondre aux requêtes DNS sur la zone wtX et pas aux autres zones
- [ ] Configurer les fichiers de zone: SOA, RR NS, RR des sites publics, RR MX, RR SRV pour la VoIP
- [ ] [optionnel] Configurer l'IPv6