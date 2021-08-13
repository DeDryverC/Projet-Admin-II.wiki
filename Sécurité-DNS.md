# Menaces pour le DNS
Il existe deux menaces majeures pour la sécurité d'un DNS: les attaques DDoS et le Cache poisoning. Ces deux concepts peuvent être utilisés de différentes façons mais leur manière de fonctionner sera toujours la même.

### DDoS
Une attaque DDoS arrive lorsqu'un pirate utilise un résolveur DNS ouvert pour surcharger un réseau ou un serveur dans le but de le rendre inutilisable/inaccessible en amplifiant la quantité de trafic sur celui-ci. Ce type d'attaques n'est pas spécifique au DNS mais celui-ci est particulièrement susceptible de subir une attaque DDoS car il est un des points les plus sensibles du réseau.

### Cache poisoning
Aussi appelée "pollution de cache", cette technique consiste à profiter de vulnérabilités ou de mauvaises configurations de serveurs DNS pour injecter des informations d'adressage malveillante afin de renvoyer l'utilisateur vers un mauvais site. Ces utilisateurs se retrouvent alors sur un site qui pourrait ressembler a l'original et donc se faire hameçonner si la réplique du site est fidèle.


# Contre mesures possibles

# Configuration des contre-mesures


# Sources
https://www.cloudflare.com/fr-fr/learning/ddos/dns-amplification-ddos-attack/
https://www.securityweek.com/five-dns-threats-you-should-protect-against
https://www.nameshield.com/ressources/lexique/dns-cache-poisoning/
https://www.infoblox.com/wp-content/uploads/2016/04/infoblox-whitepaper-top5-dns-security-attack-risks-how-to-avoid-them_0.pdf