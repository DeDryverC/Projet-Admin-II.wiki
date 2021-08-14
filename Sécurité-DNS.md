# Menaces pour le DNS
Il existe deux menaces majeures pour la sécurité d'un DNS: les attaques DDoS et le Cache poisoning. Ces deux concepts peuvent être utilisés de différentes façons mais leur manière de fonctionner sera toujours la même.

### DDoS
Une attaque DDoS arrive lorsqu'un pirate utilise un résolveur DNS ouvert pour surcharger un réseau ou un serveur dans le but de le rendre inutilisable/inaccessible en amplifiant la quantité de trafic sur celui-ci. Ce type d'attaques n'est pas spécifique au DNS mais celui-ci est particulièrement susceptible de subir une attaque DDoS car il est un des points les plus sensibles du réseau.

### Cache poisoning
Aussi appelée "pollution de cache", cette technique consiste à profiter de vulnérabilités ou de mauvaises configurations de serveurs DNS pour injecter des informations d'adressage malveillante afin de renvoyer l'utilisateur vers un mauvais site. Ces utilisateurs se retrouvent alors sur un site qui pourrait ressembler a l'original et donc se faire hameçonner si la réplique du site est fidèle.

# Contre mesures possibles
## Mises à jour
Dans un premier temps la mesure a prendre la plus importante est de garder tous les logiciels à jour afin d'être sur que les derniers patchs de sécurités sont bien présents pour empêcher une personne malveillante de profiter de failles potentielles.
## Outils de protection
Il existe des outils tels que DNSSEC qui permettent de sécuriser l'authenticité de la réponse DNS et donc d'empêcher le cache poisoning. D'autres outils comme fail2ban permettent de protéger des tentatives de DDoS en bloquant les ip's desquelles ces attaques viendraient.
## Configuration du DNS
Il existe des mauvaises pratiques de configuration qui pourraient mener a des failles de sécurité comme par exemple autoriser le transfert de zone, ce qui peut mener a révéler des informations par rapport a la topologie de notre réseau et donc révéler des failles.

# Configuration des contre-mesures
## Mises à jour et configuration
### Mises à jour
Pour garder debian à jour il nous suffira d'utiliser ```sudo apt-get update && sudo apt-get upgrade``` régulièrement afin de tenir le système à jour. Il faudra évidemment le faire sur le VPS mais également sur le container docker. Ces commandes permettront de mettre a jour tous les package installés auparavant via apt-get.

### Configuration
Pour empêcher le transfert de zone il faut aller dans le fichier named.conf du serveur bind9 et rajouter dans la section ```options``` la ligne suivante ```allow-transfer {"none";};```

## DNSSEC et Fail2ban
### Fail2ban : installation et configuration
Pour l'installation sur le VPS
```
sudo apt update
sudo apt install fail2ban
```
Pour la configuration on se déplace dans le dossier /etc/fail2ban et on copie jail.conf dans jail.local avec ```sudo cp /etc/fail2ban/jail.{conf,local}```
et on va configurer le fichier .local avec nano.

Quand on est dans le fichier jail.local on peut configurer fail2ban sur des services en particulier et choisir les paramètres que nous souhaitons. Lorsqu'on a la configuration souhaitée il faut redémarrer le service avec ```sudo systemctl restart fail2ban```
Pour toute information de configuration: [Install fail2ban on debian](https://linuxize.com/post/install-configure-fail2ban-on-debian-10/)

### DNSSEC : installation et configuration
1. Tout d'abord il faut activer l'utilisation de DNSSEC dans named.conf du serveur bind9 en rajoutant ces lignes dans la section ```options``` 
```
dnssec-enable yes;
dnssec-validation auto;
```

2. Après ça il nous faut générer deux paires de clés Key Signing Key (KSK) et Zone Signing Key (ZSK), on peut également les renommer ensuite pour nous faciliter la tâche.

```
dnssec-keygen -a RSASHA256 -b 1024 -f KSK l1-4.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 1024 l1-4.ephec-ti.be
```

3. Une fois les clés générées on référence les clés publiques ZSK et KSK dans le fichier de zone de bind 
```
$INCLUDE "[dossier des clés]/[nom de la clé].key" #zsk 
$INCLUDE "[dossier des clés]/[nom de la clé].key" #ksk
```

4. La prochaine étape est de signer la zone en utilisant les clés secrètes
```
dnssec-signzone -t -k [chemin de la KSK privée] l1-4.ephec-ti.be [chemin de la ZSK privée]
```

5. Pour finir il faut reconfigurer bind9 en chargeant le nouveau fichier de zone crypté (avec une extension .signed) à la place de l'ancien dans named.conf

# Test MXToolbox
Mon DNS n'étant pas configuré il m'est impossible de le tester sur MXToolbox

# Sources
https://www.cloudflare.com/fr-fr/learning/ddos/dns-amplification-ddos-attack/
https://www.securityweek.com/five-dns-threats-you-should-protect-against
https://www.nameshield.com/ressources/lexique/dns-cache-poisoning/
https://www.infoblox.com/wp-content/uploads/2016/04/infoblox-whitepaper-top5-dns-security-attack-risks-how-to-avoid-them_0.pdf
https://www.dnsstuff.com/prevent-ddos-attack
https://buzut.net/installer-et-parametrer-fail2ban/
https://www.howtoforge.com/community/threads/how-do-i-disable-zone-transfers-in-bind.47158/
https://www.debian.org/doc/manuals/debian-faq/uptodate.en.html
https://linuxize.com/post/install-configure-fail2ban-on-debian-10/
https://www.geeksforgeeks.org/dnssec-keygen-command-in-linux-with-examples/
https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/