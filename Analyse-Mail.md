## Besoins Techniques
L'entreprise veut fournir a chacun des ses employés une adresse mail d'un format donné. Elle veut également disposer d'adresses mail génériques qui redirigeront le courriel vers différents services, a savoir contact@woodytoys.be et b2b@woodytoys.be . Les employés auront accès a leur courriel depuis un client mail classique mais pourront également y avoir accès à l'extérieur de l'entreprise

Les besoins techniques sont donc:
1. Mettre en place un serveur mail SMTP et un serveur POP/IMAP pour permettre à l'utilisateur d'envoyer, de télécharger et de consulter ses mails.
1. Mettre en place la sécurité et l'intégrité des mails à l'aide de logiciels de filtrage ainsi que la sécurisation du transfert avec chiffrement et traçage des mails
1. Fournir une adresse mail à chaque employé et effectuer les redirections adéquates pour le secrétariat et les commerciaux

## Solutions possibles
### Pour la partie SMTP
1. Exim : Exim est en ce moment le MTA par défaut sur les systèmes Debian/Linux, il est configurable a souhaits et possède des fonctionnalités qui manquent sur certains MTA. Il suit le modèle ou un seul programme contrôle toutes les fonctions de MTA, ce qui est souvent considéré comme non sécurisé à cause du manque de séparation. Sa configuration est flexible.
1. Postfix : Ce MTA est est une alternative a Sendmail, Postfix essaie d'être rapide, facile à administrer et sécurisé. De l'extérieur il ressemble a Sendmail mais il est intrinsèquement différent. Il est le serveur par défaut dans plusieurs systèmes Unix tel que Mac OS X ou d'autres distributions GNU/Linux. Il permet de gérer la majorité des cas d'utilisation professionnelle et permet d'éviter des spams sans devoir vérifier le contenu des messages.
1. Sendmail : Ce service est un MTA classique opensource supportant multiple sortes de transfert de mails, il est portable, flexible et facile a configurer mais son utilisation se fait de plus en plus rare et il est critiqué pour sa lenteur et sa maintenance difficile.

### Pour la partie POP/IMAP
1. Dovecot: Dovecot est un serveur POP/IMAP destiné a la gestion et la réception de mails sur les systèmes Linux et avec comme premier objectif la sécurité. Il utilise les formats de mail suivant: mbox ou Maildir. Il est le leader mondial des serveurs mail POP/IMAP avec 57,16% du marché. Il existe des alternatives mais dans le cas de ce projet dovecot est la solution qui semble la plus adaptée car la plus documentée et très souvent couplée avec notre choix de MTA.

### Comparatif
| Solution| Avantages|Désavantages| Sécurité | Evolutivité |
|--- |--- | ---| --- | ---|
|Exim | -Configuration flexible <br/> -Déjà installé sur les systèmes debian<br/> |-Parfois considéré comme peu sécurisé a cause de sa structure| -Antispam comprit<br/> | -Communauté et développement actif <br/>|
|Postfix | -Compatible Sendmail<br/> -Beaucoup de paramètres<br/> -Grande capacité sur les files d'attente chargées<br/> -Compatible avec Dovecot |-Difficulté de configuration en fonction de la machine client| -Architecture orientée sécurité<br/> -Antispam possible à ajouter<br/> | -Développement actif<br/> -Excellente documentation<br/> |
|Sendmail |-Portable<br/> -Flexible<br/> |-Difficile a customiser<br/> -Sécurité critiquée par les utilisateurs <br/> -Lenteur et maintenance difficile|  -Mécanisme de sécurité inadéquat<br/> |-Presque plus utilisé dans le monde|

## Solution choisie
### Postfix : 
Postfix est très complet, il possède une architecture orientée sécurité, ce qui est un de nos besoins. Il permet également de rajouter un antispam, ce qui est un de nos critères de sélection. De plus Postfix est entouré d'une communauté très active et d'une excellente documentation (bien que les autres soient aussi bien documenté, celle de postfix nous convient mieux), ce qui fait de lui le candidat idéal comme serveur mail pour notre réseau. Nous couplerons Postfix avec Dovecot pour la réception et la gestion des mails avec POP/IMAP car Dovecot est le meilleur serveur de cette catégorie et qu'il est également fort documenté, et que la combinaison Postfix/Dovecot convient parfaitement à nos besoins pour le service mail que notre client souhaite.

## Etapes de configuration
- [ ] Installation du serveur SMTP avec Postfix
- [ ] Installation du serveur POP/IMAP avec Dovecot 
- [ ] Définition du nom de domaine
- [ ] Attribution des adresses mail aux employés
- [ ] Stocker les identifiants des employés dans la base de données
- [ ] Les boites mails sont consultables depuis le serveur, l'entreprise et l'extérieur
- [ ] On peut envoyer un mail depuis l'entreprise vers n'importe ou et inversément<br/>
#### (bonus)
- [ ] Un webmail est configuré et utilisable en plus de pop/imap
- [ ] Les boites mail sont liées à un annuaire
- [ ] Le service mail fonctionne aussi en IPv6


### Sources
https://dade2.net/7-best-linux-mail-servers/
https://www.slant.co/versus/4995/4996/~exim_vs_postfix
https://blog.mailtrap.io/postfix-sendmail-exim/#:~:text=Sendmail%20is%20a%20poor%20competitor,handles%20queuing%20better%20and%20faster.
https://linuxhint.com/postfix_vs_sendmail/
https://fr.wikipedia.org/wiki/Dovecot
https://fr.wikipedia.org/wiki/Postfix