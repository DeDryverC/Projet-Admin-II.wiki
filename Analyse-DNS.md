## Besoins Techniques
Le client a besoin pour son entreprise WoodyToys d'un serveur DNS qui fera office de SOA externe mais également interne, mais aussi de résolveur.
Pour cela nous allons donc devoir mettre en place un DNS externe.

Pour le DNS public nous auront donc besoin d'un DNS externe qui prendra en charge les requêtes venant du réseau extérieur.

Il nous faudra également configurer la délégation pour connecter la zone dns à l'ensemble de la hiérarchie.
### Solutions possibles 

**BIND9**: Bind9 est le serveur dns standard. Il est gratuit et distribué avec la plupart des distributions Linux, c'est le serveur DNS le plus déployé. Il prend en charge DNSSEC, IpV6 et RRL.

**dnsmasq**: Dnsmasq est un forwarder DNS léger, facile a configurer et fait pour offrir des services DNS a des réseaux de petite taille. Il prend en charge l'IpV6 et DNSSEC.

**PowerDNS**: PowerDNS est un serveur DNS gratuit avec plusieurs backend de stockage de données et de fonctionnalités d'équilibrage de charge. Les serveurs autoritaires et récursifs sont implémentés à travers différentes applications.

**Unbound**: Unbound est un serveur DNS récursif et cache conçu pour la haute performance. Il utilise le DNS-Over-TLS et est multiplateformes.

### Comparatif
| Solution  | Sécurité |Utilisation(s)| IpV6 | Autres | Inconvénients
|---|---|---|---|---|---|
|Bind9|-DNSSEC<br/> -RLL pour ladéfense contre les DDOS|-SOA interne<br/> -SOA externe<br/> -Résolveur|Oui|Documentation très complète car c'est le plus utilisé au monde|-Il est relativement lourd|
|dnsmasq|-DNSSEC|-Résolveur|Oui|-léger<br/> -Bien pour les petits réseaux| -Ne sert que de résolveur|
|PowerDNS|-DNSSEC|-SOA interne<br/> -SOA externe|Oui|-Ne demande pas beaucoup de mémoire<br/> -Peut utiliser plusieurs processeurs|/|
|Unbound|-DNSSEC<br/> -DNS-over-TLS|-SOA interne <br/> -SOA externe <br/> -Résolveur|Oui|/|-Nécessite un module supplémentaire pour installer DNSSEC|


## Solution choisie
### BIND9 :
Nous avons choisi bind9 car il couvre toutes les fonctionnalités DNS dont nous avons besoin, à savoir SOA interne et externe ainsi que résolveur, de plus il est gratuit et disponible sous la plupart des distributions linux. Sa sécurité est renforcée et le risque de DDOS amoindri de par ses technologies, ce qui correspond parfaitement a ce que nous recherchons pour le client.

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