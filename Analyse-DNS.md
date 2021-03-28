## Besoins Techniques
Le client a besoin d'un serveur DNS qui fera office de SOA Externe pour permettre aux postes de l'entreprise d'accéder aux sites web internes et externes
## Solutions possibles
### 1. BIND9: 
 Bind9 est le serveur dns standard. Il est gratuit et distribué avec la plupart des distributions Linux, c'est le serveur DNS le plus déployé. Il prend en charge DNSSEC, IpV6 et RRL.
### 2. dnsmasq: 
 Dnsmasq est un forwarder DNS léger, facile a configurer et fait pour offrir des services DNS a des réseaux de petite taille. Il prend en charge l'IpV6 et DNSSEC.
### 3. PowerDNS: 
 PowerDNS est un serveur DNS gratuit avec plusieurs backend de stockage de données et de fonctionnalités d'équilibrage de charge. Les serveurs autoritaires et récursifs sont implémentés à travers différentes applications.
### 4. Unbound
 Unbound est un serveur DNS récursif et cache conçu pour la haute performance. Il utilise le DNS-Over-TLS et est multiplaterformes

### Comparatif
| Solution  | Sécurité | Services | IpV6 | Autres |
|---|---|---|---|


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


### Sources
* https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/
* https://tinydns.org/compare-different-dns-servers/
* https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software