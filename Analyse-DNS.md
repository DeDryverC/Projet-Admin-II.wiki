## Besoins Techniques
Le client a besoin d'un serveur DNS qui fera office de SOA Externe pour permettre aux postes de l'entreprise d'accéder aux sites web internes et externes
## Solutions possibles
1. BIND9: 
 + OpenSource
 + IPv6
 + DNSSEC
 + RRL
2. dnsmasq: 
 + OpenSource
 + IPv6 
 + Lightweight
 + DNSSEC
3. PowerDNS: 
 + OpenSource
 + IPv6
 + Low memory
 + DNSSEC
4. Unbound
 + OpenSource
 + Peut DNSSEC mais avec un module

### Comparatif
| Solution  | Avantages | Inconvenients |
| ---| ---|---|
|Bind9|-Documentation très complète car le plus utilisé au monde<br/> -prend en charge IpV6<br/> -prend en charge DNSSEC donc avantage de sécurité <br/> -Utilise RRL qui sert de défense contre les DDOS |-Relativement lourd donc ne convient pas pour les petites machines |
| dnsmasq| -Prend en charge Ipv6<br/>-Bien pour des petits réseaux<br/> -Léger<br/> -Implémente DNSSEC |-Ne sert que de résolveur|
|PowerDNS|-Ne demande pas beaucoup de mémoire<br/> -prend en charge DNSSEC<br/> -Peut utiliser plusieurs processeurs<br/> -Supporte Ipv6|- Pas vraiment d'inconvénient|
|Unbound|-DNS léger<br/> -Permet au client de chiffrer ses communications avec le DNS-over-TLS<br/> -multiplateformes|-Peut implémenter DNSSEC mais cela nécessite un module supplémentaire|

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