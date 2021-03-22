## Besoins Techniques
Un serveur IPBX, des appareils inclus dans l'adressage ip employant le réseau.
### Le service doit répondre aux objectifs suivants:
ouvriers:
- poste dans le hangar et dans l'atelier pour joindre les départements internes

secrétaire:  
- pc et softphone, elle doit être joignable par tout le monde

service comptable:  
- 2 bureaux 
- un numéro unique pour joindre le premier comptable disponible 
- un numéro spécifique par bureau
- peut joindre tout le monde sauf directeur

commerciaux:
- un seul bureau, peut joindre tout le monde sauf directeur
- ont des smartphones pour communiquer en déplacement

direction:
- un numéro qui peut joindre TOUT le monde mais pour y accéder il faut transiter par la secrétaire
***

Les employés doivent disposer d'une boite vocale, il faut prévoir une fusion future des réseaux téléphoniques :
configurer les 2 serveurs de téléphonie pour se contacter en interne avec nouveau plan d'adressage.

(fonctionnalités supplémentaires à envisager: visio-conférence, téléphonie ou passerelles SIP vers téléphonie classique)

## Solutions possibles:
### Comparatif
| Solution  | Avantages | Inconvenients |
| ---| ---|---|
|Asterisk|||
|Elastix|||
|SIPfoundry|||
|FreePBX||

## Solution choisie
Asterisk:  
Leader depuis sa création en 1999,c'est le service VoIP le plus répandu sur le marché. Il est souple, totalement libre de droits, possède un contenu évoluant chaque année.  
De nombreuses solutions propriétaires ou libres de droits sont basées sur Asterisk.

## Installation
Il existe de nombreuses distributions d'Asterisk pré-fabriquées, notamment avec des GUI pour faciliter l'installation (ex: FreePBX). Cependant, nous désirerions configurer notre réseau personnellement pour éviter les problèmes d'incompatibilité.  
Pour installer Asterisk sur une machine Debian (ainsi que des messages vocaux en français):
```
aptitude install asterisk asterisk-config asterisk-prompt-fr-proformatique
```
désormais Asterisk est prêt à être lancé dans le dossier ```\etc\asterisk```
MAIS configurons-le d'abord, allez dans ce dossier et écrasez le fichier sip.conf avec la configuration suivante :
```
[general]
defaultexpirey=1800
dtmfmode=auto
qualify=yes
```
dans ```[general]``` se trouvent les paramétrages communs à TOUS les éléments connectés au moteur SIP d'Asterisk.  

Pour ajouter des appareils, il faut ajouter à la suite de sections : 
```
[salon]
type=friend
username=salon
qualify=no
secret=salon_password
host=dynamic
context=maison
language=fr

[bureau]
type=friend
username=bureau
qualify=no
secret=bureau_password
host=dynamic
context=maison
language=fr
```
Cet exemple va créer 2 softphones, les noms entre [] sont évidemment modifiables ainsi que la variable "secret" et "context". La variable "host" est dynamic dans notre exemple car on ne connait pas son adresse ip mais en temps normal, indiquez l'ip de l'appareil correspondant.
### Sources
* https://www.idtexpress.com/fr/blog/saving-wholesale-voip-termination/
* https://artisan.karma-lab.net/comment-mettre-place-sa-telephonie-grace-a-asterisk
* [VoIP Asterisk - Installation de base [YouTube]](https://youtu.be/vqqEcDC972c)
* https://websiteforstudents.com/how-to-install-freepbx-on-ubuntu-18-04-16-04/
* https://getvoip.com/blog/2016/09/23/best-open-source-pbx-software/
* https://www.voipreview.org/business-voip/best-open-source-pbx-software
