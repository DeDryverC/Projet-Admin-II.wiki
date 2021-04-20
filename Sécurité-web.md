## Menaces de sécurité
* Injections SQL: un formulaire mal protégé dans lequel on rentrerai des chaines de caractère en SQL pourrait compromettre la sécurité du service Web
* Attaques de déni de service (Ddos) : une personne malveillante peut causer un déni de service en envoyant un nombre importe de requêtes, ou en essayant d'exploiter un problème de fonctionnement de l'application due a ce déni de service
* Interception de messages entre le client et le service web : un tiers intercepte les messages entre deux entités qui croient communiquer entre elles, typiquement un client et un serveur
* Injection de scripts cross-site (XSS) : Un type de vulnérabilité que les pirates utilisent pour contourner les sécurités des sites en injectant des scripts malveillants dans les pages web
* Mauvaises configurations : Une mauvaise configuration peu bien entendu engendrer des failles de sécurités qui seraient une porte ouverte aux personnes malveillantes

## Solutions

### Utiliser HTTPS avec un certificat 
Utiliser HTTPS permettra de s'assurer que la connexion entre le client et le serveur sera sécurisée tout le long de celle-ci. Cela empêche donc que les communications soient interceptées entre le client et le serveur, réglant donc une de nos menaces.
De plus OVH fournit un certificat HTTPS gratuit pour les vps : https://www.ovh.com/world/ssl-gateway/

### Fichiers protégés (droits d’utilisateurs, d’accès).
Configurer des permissions et des privilèges adaptées pour les utilisateurs joue un rôle important dans la sécurisation du serveur. Si n'importe quel compte possède toutes les permissions et que quelqu'un arrive a en prendre contrôle à travers le réseau, cette personne malveillante aura accès à toutes les données et libre à lui de faire ce qu'il voudra. C'est pourquoi les permissions d'accès a la base de données et aux fichiers du web doivent être mises au minimum.

### BDD le moins accessible possible
Pour que la base de donnée soit le sécurisée au maximum, il faut qu'il y aie le moins d'accès possible à celle-ci, cela veut dire que les droits d'accès seront donnés au serveur web pour accéder uniquement la ou il a besoin pour récupérer ou modifier des informations.

### Formulaires sécurisés
Les formulaires menant à une requête vers la base de données seront protégés par des paramètres, qui permettront de créer les requêtes sans concaténer de strings, et donc de protéger notre base de donnée de ce genre d'attaques. 
En plus de cela il faudra faire attention aux entrées d'utilisateurs qui pourraient paraitre suspicieuses, cela peut se faire en vérifiant si des caractères spéciaux ne se trouveraient pas là ou ils devraient être ou empêcher l'insertion d'espaces ou de lignes là ou il ne devrait pas y en avoir.



https://www.webgaga.fr/pourquoi-passer-au-https/#:~:text=C%27est%20la%20raison%20pour,en%20place%20du%20protocole%20HTTPS.
https://www.greycampus.com/opencampus/ethical-hacking/web-server-and-its-types-of-attacks
https://www.toptal.com/security/10-most-common-web-security-vulnerabilities#:~:text=The%20top%2010%20internet%20security%20threats%20are%20injection%20and%20authentication,insecure%20components%2C%20and%20unfiltered%20redirects.
https://www.one.com/fr/securite-de-site-web
https://www.hacksplaining.com/prevention/sql-injection
https://blog.avast.com/create-a-secure-web-server-avast
