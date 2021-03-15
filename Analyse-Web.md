# Analyse Web : 
## Besoin technique :
Le client a besoin de stocker 3 services web:
1. Un intranet dynamique que seul les personne au sein de l'entreprise ont accès.
2. Un site web simple pour les visiteurs
3. Un site dynamique réservé aux revendeurs B2B.

Il faut trouver une solution pour stocker et permettre soit aux employé ou aux personnes exterieur d'accéder aux différents sites selon leurs permissions. Il faut choisir un serveur et une technologie adapté a leurs besoin et optimisé.

## Solution possible : 
### Choix du serveur : 
* Utilisation d'un serveur Apache : 
> Apache peut être combiné avec MySQL et PHP, ce qui simplifierait l'implémentation avec le site revendeur et l'intranet, de plus il est pré-installé sur les machines Linux (Red Hat/Centos et Ubuntu) + Open Source. Grande flexibilité sur la configuration. Prend en charge les scripts .aspx . Bonne architecture de serveur Web (par rapport a IIS), dispose d'une meilleure sécurité.
* Utilisation d'un serveur Nginx : 
> Ningx a de meilleurs performances que Apache, meilleure croissance en terme d'utilisation, mais moins configurable qu'Apache, n'est pas parfait dans des environnements partagés.
* Utilisation d'un serveur IIS-Windows:
> Fonctionne mieux sur Windows, Payant (nécessite une licence windows), exclusivité sur ASP(x) : Active Server Page (framework), dispose d'un personnel dédié a la résolution des problème,
### Choix du protocole :
* protocole HTTPS :
> HTTPS est l'un des protocole les plus utilisé et fiable.
* protocole Proxy HTTP : 
> Permet plus  
## Solution proposée :
Je pense que la meilleure solution pour cette tâche serait de mettre en place un Hébergement Web via un VPS, grâce à l’outil Apache. Pour les sites externes, ils devront rediriger un visiteur sur le site vitrine et pour un revendeur, l’amener directement sur le site de B2B. Nous utiliserons ici un simple protocole HTTPS, accompagné d'une technologie frontend pour le coté dynamique du B2B, a voir avec l'informaticien M.Cooper. Il sera doté d'un système d’authentification pour le B2B. Pour l’intranet, je pense qu’un Proxy HTTP serait le plus simple pour qu’il puisse bloquer toute connexion externe afin de sécuriser le réseau de l’entreprise.
Note: Le choix d'Apache est renforcé car il est possible de le combiner avec MySQL et PHP.

## Mise en place de la solution : 
Installation d'Apache:
```bash
sudo apt-get install apache2
sudo apt-get install php
```
