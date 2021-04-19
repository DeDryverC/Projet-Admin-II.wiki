## Besoins Techniques
Un serveur pouvant installer Asterisk, des appareils inclus dans l'adressage ip employant le réseau.
### Le service doit répondre aux objectifs suivants:
Ouvriers:
- poste dans le hangar et dans l'atelier pour joindre les départements internes

Secrétaire:  
- pc et softphone, elle doit être joignable par tout le monde

Service comptable:  
- 2 bureaux 
- un numéro unique pour joindre le premier comptable disponible 
- un numéro spécifique par bureau
- peut joindre tout le monde sauf directeur

Commerciaux:
- un seul bureau, peut joindre tout le monde sauf directeur
- ont des smartphones pour communiquer en déplacement

Direction:
- un numéro qui peut joindre TOUT le monde mais pour y accéder il faut transiter par la secrétaire
***

Les employés doivent disposer d'une boite vocale, il faut prévoir une fusion future des réseaux téléphoniques :
configurer les 2 serveurs de téléphonie pour se contacter en interne avec nouveau plan d'adressage.

(fonctionnalités supplémentaires à envisager: visio-conférence, téléphonie ou passerelles SIP vers téléphonie classique)

## Solutions possibles:
### Comparatif
| Solution  | Avantages | Inconvenients |
| ---| ---|---|
|Asterisk|- Logiciel très populaire<br/> - Il est open source <br/> - permet de créer des solutions uniques sur mesure <br/> - Il possède une large gamme de contenu|Plus difficile à maintenir sur le long terme avec une entreprise grandissante|
|SIPfoundry|- Propose les mêmes fonctionnalités que Asterisk|Les paquets de support professionnel sont payants|
|FreePBX|- Se base sur Asterisk <br/> - Utilise une interface graphique |- Doit être installé via une image ISO (CD/USB) <br/> - |

## Solution choisie
Asterisk:  
Leader depuis sa création en 1999,c'est le service VoIP le plus répandu sur le marché. Il est souple, totalement libre de droits, possède un contenu évoluant chaque année.  
De nombreuses solutions propriétaires ou libres de droits sont basées sur Asterisk. Il permet de fournir un service entièrement personalisé pour le VoIP.


### Sources
* https://www.idtexpress.com/fr/blog/saving-wholesale-voip-termination/
* https://artisan.karma-lab.net/comment-mettre-place-sa-telephonie-grace-a-asterisk
* [VoIP Asterisk - Installation de base [YouTube]](https://youtu.be/vqqEcDC972c)
* https://websiteforstudents.com/how-to-install-freepbx-on-ubuntu-18-04-16-04/
* https://getvoip.com/blog/2016/09/23/best-open-source-pbx-software/
* https://www.voipreview.org/business-voip/best-open-source-pbx-software
