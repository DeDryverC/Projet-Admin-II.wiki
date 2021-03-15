# Analyse Web : 
## Détail du client :
Le client dispose de 3 sites web :
### [Interne] Intranet pour la gestion.
1. **Objectif** :	 	        
* Prise en charge des contacts clients
* Prise en charge des commandes
* Prise en charge des stocks
* Et prise en charge de l’organisation

2. **Outil** : 
* ERP Web, site dynamique, PHP / MySQL
3. **Adresse** :		        
* / (interne)

### [Externe] Portail Web public :
1. **Objectif** :		        
* Vitrine pour présenter les produits.
2. **Outils** :		
* Site simple, HTML /CSS, site statistique
3. **Adresse** :		
* www.woodytoys.be

### [Externe] Site pour revendeurs :
1. **Objectif** :		        
* Site de vente réservé aux revendeurs
2. **Outils** : 
* Site dynamique, PHP/ MySQL
3. **Adresse** : 			
* b2b.woodytoys.be

## Solution proposée :
Je pense que la meilleure solution pour cette tâche serait de mettre en place un Hébergement Web via un VPS, grâce à l’outil Apache. Pour les sites externes, ils devront rediriger un visiteur sur le site vitrine et pour un revendeur, l’amener directement sur le site de B2B. Nous utiliserons ici un simple protocole HTTPS, accompagné d'une technologie frontend pour le coté dynamique du B2B, a voir avec l'informaticien M.Cooper. Il sera doté d'un système d’authentification pour le B2B. Pour l’intranet, je pense qu’un Proxy HTTP serait le plus simple pour qu’il puisse bloquer toute connexion externe afin de sécuriser le réseau de l’entreprise.
Note: Le choix d'Apache est renforcé car il est possible de le combiner avec MySQL et PHP.

## Mise en place de la solution : 
Installation d'Apache:
```bash
sudo apt-get install apache2
sudo apt-get install php
```
