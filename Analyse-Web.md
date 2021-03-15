# Analyse Web :								     Cédric De Dryver

## Détail du client :
Le client dispose de 3 sites web :
1.	[Interne] Intranet pour la gestion.
a.	Objectif :	 	        Prise en charge des contacts clients
 					Prise en charge des commandes
					Prise en charge des stocks
					Et prise en charge de l’organisation

b.	Outil :			        ERP Web, site dynamique, PHP / MySQL
c.	Adresse :		        / (interne)

2.	[Externe] Portail Web public :
a.	Objectif :		        Vitrine pour présenter les produits.
b.	Outils :			Site simple, HTML /CSS, site statistique
c.	Adresse :			www.woodytoys.be

3.	 [Externe] Site pour revendeurs :
a.	Objectif :		        Site de vente réservé aux revendeurs
b.	Outils :			Site dynamique, PHP/ MySQL
c.	Adresse : 			b2b.woodytoys.be

## Solution proposée :
    Je pense que la meilleure solution pour cette tâche serait de mettre en place un Hébergement Web via un VPS, grâce à l’outil Apache. Pour les sites externes, ils devront rediriger un visiteur sur le site vitrine et pour un revendeur, l’amener directement sur le site de B2B. Nous utiliserons ici un simple protocole HTTPS, avec un système d’authentification pour le B2B, Pour l’intranet, je pense qu’un Proxy HTTP serait le plus simple pour qu’il puisse bloquer toute connexion externe afin de sécuriser le réseau de l’entreprise.

## Mise en place de la solution :
    //Question à poser à la prof.
