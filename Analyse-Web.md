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
> Nginx a de meilleurs performances que Apache, meilleure croissance en terme d'utilisation, mais moins configurable qu'Apache, n'est pas parfait dans des environnements partagés.
* Utilisation d'un serveur IIS-Windows:
> Fonctionne mieux sur Windows, Payant (nécessite une licence Windows), exclusivité sur ASP(x) : Active Server Page (framework), dispose d'un personnel dédié a la résolution des problème,
### Choix du protocole :
* protocole HTTPS :
> HTTPS est l'un des protocole les plus utilisé et fiable.

### Choix du Proxy : 
* protocole Proxy HTTP : 
> Se place coté client donc aucune main mise dessus.
* Reverse Proxy : 
> Améliore la sécurité du reseau web, ainsi que les performances et la fiabilité.



## Solution choisie :
### Serveur Apache HTTPS.
Notre client utilise MySQL, PHP donc même si Gninx est plus rapide, il est préférable de choisir un outil avec une meilleure compatibilité avec les technologies déjà en place. Nous allons donc choisir Apache car il est utilisé sur système Linux donc une licence gratuite qui permettrais de ne pas acheter de licence Windows dans le cas ou nous utiliserons IIS, et par rapport a Gninx, Apache a plus d'avantage sur Linux la ou Gninx a un peu de retard.
Pour de meilleurs performances et une meilleure sécurité, il serait préférable de mettre en place un reverse Proxy.

### Mise en place de la solution : 
Installation d'Apache.
Donner les droit a l'utilisateur www-data qui vient d'être crée.
Vérifier le status du serveur
Configurer le serveur.



Sécurité : 
Mise en place d'un reverse Proxy
