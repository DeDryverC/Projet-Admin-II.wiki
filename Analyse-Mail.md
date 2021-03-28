## Besoins Techniques
L'entreprise veut fournir a chacun des ses employés une adresse mail d'un format donné. Elle veut également disposer d'adresses mail génériques qui redirigeront le courriel vers différents services, a savoir contact@woodytoys.be et b2b@woodytoys.be . Les employés auront accès a leur courriel depuis un client mail classique mais pourront également y avoir accès à l'extérieur de l'entreprise
## Solutions possibles

* Exim : Exim est en ce moment le MTA par défaut sur les systemes Debian/Linux, il est configurable a souhaits et possède des fonctionnalités qui manquent sur certains MTA.
* Postfix : Ce MTA est est une alternative a Sendmail, Postfix essaie d'être rapide, facile à administrer et sécurisé. De l'extérieur il ressemble a Sendmail mais il est intrinsèquement différent.
* Sendmail : Ce service est un MTA classique supportant multiple sortes de transfert de mails, il est portable, flexible et facile a configurer mais son utilisation se fait de plus en plus rare.

### Comparatif
| Solution| Facilité et flexibilité de configuration| Sécurité | Evolutivité | Autres|
|--- |--- | ---| --- | ---|
|Exim | -Configuration flexible <br/> -Déjà installé sur les systèmes debian<br/> | -Antispam comprit<br/> | -Communauté et développement actif <br/>| / |
|Postfix | -Compatible Sendmail<br/> -Beaucoup de paramètres | -Architecture orientée sécurité<br/> -Antispam possible à ajouter<br/> | -Développement actif<br/> -Excellente documentation<br/> | Grande capacité sur les files d'attente chargées| 
|Sendmail |-Portable<br/> -Flexible<br/> -Difficile a customiser<br/>|  -Mécanisme de sécurité inadéquat<br/> |-Presque plus utilisé dans le monde| /|

## Solution choisie
### Postfix : 
Postfix est très complet, il possède une architecture orientée sécurité, ce qui est un de nos besoins. De plus Postfix est entouré d'une communauté très active et d'une excellente documentation (bien que les autres soient aussi bien documenté, celle de postfix nous convient mieux), ce qui fait de lui le candidat idéal comme serveur mail pour notre réseau.

## Etapes de configuration
- [] 
- []
- []
- []
- []


### Sources
https://dade2.net/7-best-linux-mail-servers/
https://www.slant.co/versus/4995/4996/~exim_vs_postfix
https://blog.mailtrap.io/postfix-sendmail-exim/#:~:text=Sendmail%20is%20a%20poor%20competitor,handles%20queuing%20better%20and%20faster.
https://linuxhint.com/postfix_vs_sendmail/