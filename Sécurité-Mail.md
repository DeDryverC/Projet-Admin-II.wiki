# Menaces pour le serveur Mail

## Spam et Phishing
Le spam peut se référer a des e-mails commerciaux non désirés, ceux-ci pouvant entrainer des problèmes d'utilisation excessive des ressources ou de distribution de malwares. Le Phishing est également lié au spam car énormément de spams sont envoyés dans le but d'obtenir des informations sensibles en se faisant passer pour des entreprises ou des gens connus. Si notre système mail est compromis il se peut également qu'il soit utilisé pour lui-même envoyer des spams et continuer une campagne de phishing.

## Attaque DoS
Une attaque DoS consiste à noyer un serveur en créant un trafic important, dans le but de faire stopper la machine ou le réseau et le rendre inaccessible pour les utilisateurs. Cette attaque peut mener entre autre à une mauvaise réputation pour l'entreprise, mais surtout elle peut permettre à un pirate d'ouvrir de nouvelles failles sur des appareils plus vulnérables.

## Logiciels malveillants
Le serveur et le clients sont susceptibles d'être victime de malware, si notre systeme Mail venait à être infecté c'est toute l'intégrité du système qui risque d'être compromise, des données personnelles aux données confidentielles de l'entreprise.

## Mises à jour et mauvaises pratiques
Encore une fois, mettre tous les logiciels à jour pour être sur d'avoir installé les derniers patchs de sécurité est une des étapes les plus importantes pour la sécurité du service.

# Contre mesures possibles et configurations 
## Mise à jour des logiciels
Pour garder les logiciels à jour sur debian il faut régulièrement utiliser la commande ```sudo apt-get update && sudo apt-get upgrade``` afin de garder les package installés a jour.

## Outils de sécurité
### Fail2ban
Fail2ban permet de réduire le rythme des tentatives d'authentifications incorrectes et donc de bannir automatiquement les intrus pendant une durée déterminée.

Pour l'installation sur le VPS
```
sudo apt update
sudo apt install fail2ban
```
Pour la configuration on se déplace dans le dossier /etc/fail2ban et on copie jail.conf dans jail.local avec ```sudo cp /etc/fail2ban/jail.{conf,local}```
et on va configurer le fichier .local avec nano.

Quand on est dans le fichier jail.local on peut configurer fail2ban sur des services en particulier et choisir les paramètres que nous souhaitons. Lorsqu'on a la configuration souhaitée il faut redémarrer le service avec ```sudo systemctl restart fail2ban```
Pour toute information de configuration: [Install fail2ban on debian](https://linuxize.com/post/install-configure-fail2ban-on-debian-10/)

### SPF (Sender Policy Framework)
SPF empêchera les spammeurs d'envoyer des messages au nom de notre domaine, avec DMARC il donnera au récepteur des informations sur la fiabilité de l'origine d'un mail

Configuration:
On rajoute un record dans la configuration du DNS, ce record signifie que seul le serveur 135.125.101.210 peut envoyer des mails pour ce domaine 
=> ```@ 10800 IN TXT "v=spf1 ip4:135.125.101.201 ~all"```

### DKIM (DomainKeys Identified Mail)
DKIM permet de prouver que notre serveur SMTP est bien l'émetteur des mails, on cherche encore une fois à se protéger de l'usurpation d'identité
Configuration:
1. On installe opendkim en rajoutant une option car on utilise spamassassin ```apt-get install opendkim opendkim-tools spamass-milter```
2. On édite le fichier ```/etc/opendkim.conf``` et on rajoute les lignes suivantes à la fin:
```
AutoRestart             Yes
AutoRestartRate         10/1h
UMask                   002
Syslog                  yes
SyslogSuccess           Yes
LogWhy                  Yes

Canonicalization        relaxed/simple

ExternalIgnoreList      refile:/etc/opendkim/TrustedHosts
InternalHosts           refile:/etc/opendkim/TrustedHosts
KeyTable                refile:/etc/opendkim/KeyTable
SigningTable            refile:/etc/opendkim/SigningTable

Mode                    sv
PidFile                 /var/run/opendkim/opendkim.pid
SignatureAlgorithm      rsa-sha256

UserID                  opendkim:opendkim

Socket                  inet:12301@localhost
```
3. On édite ```/etc/default/opendkim``` et on ajoute à la fin:
```
smtpd_milters = unix:/spamass/spamass.sock, inet:localhost:12301
non_smtpd_milters = unix:/spamass/spamass.sock, inet:localhost:12301
```
4. On va dans le fichier de configuration de postfix ```/etc/postfix/main.cf```
et on insère ou modifie les lignes pour avoir ceci:
```
myhostname = l1-4.ephec-ti.be
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
myorigin = /etc/mailname
mydestination = l1-4.ephec-ti.be, vps402861.ovh.net, localhost.ovh.net, localho$
relayhost =
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
mailbox_command = procmail -a « $EXTENSION »
mailbox_size_limit = 0
recipient_delimiter = +
inet_interfaces = all
socket= inet:12301@localhost
milter_protocol = 2
milter_default_action = accept
smtpd_milters = inet:localhost:12301
non_smtpd_milters = inet:localhost:12301
```

5. On créé les dossiers:
```
mkdir /etc/opendkim
mkdir /etc/opendkim/keys
```
6. On édite le fichier ```/etc/opendkim/TrustedHosts```
et on déclare les zones de confiance:
```
127.0.0.1
localhost
192.168.0.1/24
*.l1-4.ephec-ti.be
```
7. On édite le fichier ```/etc/opendkim/KeyTable``` et on insère la ligne suivante qui contient la déclaration des clés par domaine
```mail._domainkey.[domaine] [domaine]:mail:/etc/opendkim/keys/[domaine]/mail.private```
8. On édite la table de signature dans le fichier ```etc/opendkim/SigningTable```
et on modifie les domaines en fonction de notre besoin ```*@[nom_de_domaine] mail._domainkey.[nom_de_domaine]```
9. Comme on utilise spamassassin et qu'on a installé spamass-milter on doit modifier le paramètre OPTIONS dans ```/etc/default/spamass-milter```
avec la ligne suivant ```OPTIONS="-u spamass-milter -i 127.0.0.1 -m -I -- --socket=/var/run/spamassassin/spamd.sock"```

10. On va maintenant générer les clés DKIM avec les commandes suivantes:
```
cd /etc/opendkim/keys
mkdir l1-4.ephec-ti.be
cd l1-4.ephec-ti.be
opendkim-genkey -s mail -d l1-4.ephec-ti.be
chown opendkim:opendkim mail.private
cat /etc/opendkim/keys/l1-4.ephec-ti.be/mail.txt
```
et on ajoute la clé créée dans le fichier de zone du DNS.

11. Pour finir on redémarre les services:
```
service postfix restart
service spamass-milter restart
service opendkim restart
```
### DMARC (Domain-based Message Authentication, Reporting and Conformance)
DMARC est une méthode d'authentification qui a pour objectif d'empêcher les pirates d'usurper l'identité d'une organisation ou domaine. DMARC va donc valider ou non un message après plusieurs contrôles.

Configuration:
1. On édite le fichier de zone du DNS et on y rajoute ```_dmarc TXT ( "v=DMARC1;p=quarantine;sp=quarantine;pct=100;adkim=r;aspf=r;fo=1;ri=86400;rua=mailto:dmarc@l1-4.ephec-ti.be;ruf=mailto:dmarc@l1-4.ephec-ti.be;rf=afrf" )``` et on redémarre le service ```service bind9 restart```

2. On installe opendmarc ```apt install opendmarc```
3. On édite le fichier de configuration opendmarc ```/etc/opendmarc.conf```
et ajoute ou modifie ces lignes:
```
AuthservID mail.example.com
    PidFile /var/run/opendmarc.pid #Debian default
    RejectFailures false
    Syslog true
    TrustedAuthservIDs mail.example.com,mail2.example.com
    UMask 0002
    UserID opendmarc:opendmarc
    IgnoreHosts /etc/opendmarc/ignore.hosts
    HistoryFile /var/run/opendmarc/opendmarc.dat
    #for testing:
    SoftwareHeader true
```
4. On créé le fichier d'exclusion:
```
mkdir /etc/opendmarc
nano /etc/opendmarc/ignore.hosts
```
et on y ajoute les réseaux et domaines de confiance
```
localhost
10.0.0.0/24
```

5. On configure le fichier default d'opendmarc ```etc/default/opendmarc```
avec une directive socket ```SOCKET="inet:54321@localhost"``` et on fait en sorte que opendmarc soit lancé au démarrage ```sudo systemctl enable opendmarc```

6. On démarre opendmarc ```service opendmarc start```

### TLS
TLS est un protocole de sécurisation des échanges sur réseau et qui va nous permettre de chiffrer nos mails et donc de sécuriser l'envoi et la réception de ceux-ci

Installation:
On édite la configuration de postfix ```nano /etc/postfix/main.cf``` et on modifie le fichier de manière à obtenir une configuration semblable à cela, tout en n'oubliant pas de modifier les chemins d'accès au certificat à notre certificat TLS
```
# TLS parameters
smtpd_tls_security_level = may
smtpd_tls_auth_only = no
smtpd_tls_key_file = /etc/letsencrypt/live/vps.adminpasbete.fr/privkey.pem
smtpd_tls_cert_file = /etc/letsencrypt/live/vps.adminpasbete.fr/fullchain.pem
smtpd_tls_CAfile = /etc/letsencrypt/live/vps.adminpasbete.fr/cert.pem
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
# on active TLS pour les connexions sortantes
# Sur un postfix anterieur a 2.3, c'est smtp_use_tls = yes
smtp_tls_security_level = may
smtp_tls_key_file = /etc/letsencrypt/live/vps.adminpasbete.fr/privkey.pem
smtp_tls_cert_file = /etc/letsencrypt/live/vps.adminpasbete.fr/fullchain.pem
smtp_tls_CAfile = /etc/letsencrypt/live/vps.adminpasbete.fr/cert.pem
smtp_tls_note_starttls_offer = yes
smtp_tls_enforce_peername = no
```
Ensuite on redémarre postfix ```service postfix restart```

### Spamassassin
SpamAssassin est un filtre anti-spam open source qui permet à l'administrateur du service mail de filtrer et de bloquer les spams

Installation et configuration:
1. On installe spamassassin ```apt-get install spamassassin```
2. On créée le répertoire de spamassassin, on ajoute le user et le group au système, et ensuite on change les droits sur le répertoire
```
sudo mkdir /var/spool/spamassassin
sudo useradd -d /var/spool/spamassassin -s /bin/false spamassassin
sudo chown spamassassin:spamassassin /var/spool/spamassassin -Rc
```
3. On active spamassassin en suivant la configuration suivante
```
$ cat /etc/default/spamassassin | egrep -v '^(#|$)'
ENABLED=1
OPTIONS="--create-prefs --max-children 5 --helper-home-dir -u spamassassin -g spamassassin"
PIDFILE="/var/run/spamd.pid"
CRON=1
```
et on ré-écrit le début de l'objet des mails considérés comme du spam dans le fichier /etc/spamassassin/local.cf en modifiant par ```rewrite_header Subject __SPAM__```

4. On redémarre spamassassin ```service spamassassin restart```
5. On modifie la configuration de postfix en éditant le fichier /etc/postfix/master.cf
==> On remplace la ligne smtp par 
```
smtp      inet  n       -       n       -       -       smtpd   -o content_filter=spamassassin
```
==> On ajoute cette ligne à la fin du fichier
```
spamassassin unix -     n       n       -       -       pipe user=spamassassin argv=/usr/bin/spamc -f -e /usr/sbin/sendmail -oi -f ${sender} ${recipient}
```
Et on redémarre postfix ```service postfix restart```

## Configuration du serveur Mail
### Record PTR
Nous avons besoin d'un record PTR pour nous assurer que le nom de domaine donné est bien connecté l'ip. Le record PTR est d'ailleurs nécessaire dans la mesure ou la plupart des fournisseurs mails rejettent ou cachent les mails provenant de serveurs mail sans reverse DNS correct.
 
On va donc insérer le record suivant dans le fichier de zone du DNS:
```135.125.101.201.in-addr.arpa.    	IN	PTR	mail.l1-4.ephec-ti.be```

### Non open relay

# Analyse MXToolBox
Mon service n'étant pas configuré il m'est impossible de lte

# Sources
https://www.apriorit.com/qa-blog/428-mail-server-security-testing <br/>
https://www.cbtnuggets.com/blog/certifications/microsoft/5-threats-to-your-email-server <br/>
https://www.paloaltonetworks.com/cyberpedia/what-is-a-denial-of-service-attack-dos <br/>
http://library.ahima.org/doc?oid=99319#.YReegFNR3cs <br/>
https://www.quennec.fr/trucs-astuces/systèmes/gnulinux/utilisation/postfix-spamassassin <br/>
https://spamassassin.apache.org <br/>
https://www.adminmalin.fr/chiffrement-des-emails-sortant-postfix/ <br/>
https://www.internetsociety.org/deploy360/tls/basics/#:~:text=Transport%20Layer%20Security%20(TLS)%20encrypts,card%20numbers%2C%20and%20personal%20correspondence. <br/>
https://www.dmarcanalyzer.com/fr/spf-4/ <br/>
https://www.malekal.com/installer-configurer-postfix-spf-dkim-dmarc/ <br/>
https://www.skyminds.net/serveur-dedie-ajouter-lauthentification-dmarc-a-postfix-et-bind/ <br/>
https://fr.wikipedia.org/wiki/DMARC <br/>
https://www.cloudns.net/wiki/article/40/ <br/>
https://www.computerworld.com/article/2833006/how-to-setup-reverse-dns-and-ptr-records.html <br/>
https://maximepiazzola.wordpress.com/2017/05/15/configurer-un-serveur-mail-avec-spf-et-dkim/ <br/>