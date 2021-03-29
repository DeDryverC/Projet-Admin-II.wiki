## Installation
Il existe de nombreuses distributions d'Asterisk pré-fabriquées, notamment avec des GUI pour faciliter l'installation (ex: FreePBX). Cependant, nous désirerions configurer notre réseau personnellement pour éviter les problèmes d'incompatibilité.  
Pour installer Asterisk sur une machine Debian (ainsi que des messages vocaux en français):
```
aptitude install asterisk asterisk-config asterisk-prompt-fr-proformatique
```
Désormais Asterisk est prêt à être lancé dans le dossier ```\etc\asterisk```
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
[comptable]
type=friend
username=salon
qualify=no
secret=compta_password
host=dynamic
context=WoodyToys
language=fr

[bureau]
type=friend
username=bureau
qualify=no
secret=bureau_password
host=dynamic
context=WoodyToys
language=fr
```
Cet exemple va créer 2 softphones, les noms entre [] sont évidemment modifiables ainsi que la variable "secret". La variable "host" est dynamic dans notre exemple car on ne connait pas son adresse ip mais en temps normal, indiquez l'ip de l'appareil correspondant.  

La variable "context" doit être commune car elle servira à programmer les extensions. Qu'est-ce qu'un contexte ? De manière grossière, il s'agit de l'association d'un numéro de téléphone à une commande asterisk.  

Pour l'heure nous allons nous contenter de faire correspondre le numéro 11 à comptable et 12 pour bureau. Cela se fait en écrasant le contenu de ```/etc/asterisk/extensions.conf``` par les informations suivantes :
```
[WoodyToys]
exten => 11,1,Dial(SIP/comptable)
exten => 12,1,Dial(SIP/bureau)
```
Chaque extension commence par une série de chiffre à composer sur l'un des cadrants pour déclencher l'extension. Le second paramètre est une priorité car une extension peut être un véritable script composé de plusieurs lignes. Enfin le dernier paramètre est une macro Asterisk, ici Dial, qui va composer le numéro SIP d'un des deux téléphones.  

Nous pouvons effectuer nos premiers tests. Premièrement, arrêter le service asterisk  ```/etc/init.d/asterisk stop``` puis le démarrer en debug mode avec la commande suivante : ```asterisk -cvvv```  


