# Besoins Technique:

Nous allons avoir besoin de mettre en place:

* [Un plan d'adressage IP interne](https://github.com/DeDryverC/Projet-Admin-II/wiki/Schéma-de-l'architecture-du-réseau)
* Mise en place d'un SOA interne 
* Mise en place d'un résolveur interne
* Gestion interne d'identité du personnel
* Mise en place d'un serveur web ERP interne

# Les différentes possibilités:

## SOA et resolveurs: 
Les différents comparatifs se retrouvent sur [cette analyse DNS](https://github.com/DeDryverC/Projet-Admin-II/wiki/Analyse-DNS)

## ERP : 
Les différents comparatifs se retrouvent sur [cette analyse Web](https://github.com/DeDryverC/Projet-Admin-II/wiki/Analyse-Web)

## Gestion d'identité:
Afin de proteger l'entreprise ainsi que les employées, nous allons devoir mettre en place un IAM (Identity Access Manager). C'est un outil qui permettera une gestion efficace des identités et des accès. Les principales fonctionnalités des IAM sont le Provisioning (l'allocation automatique de ressources) en amont et en aval des comptes utilisateur, ma gestion des Workflow, le Self-Service et le RBAC (Gouvernance des accès). Pour ce projet, nous allons nous orienter vers des outils open source et axée IdP (Identity Provider).

Comparatif des différent IAM - IdP Open Source : 

### Keycloak : 

**Fonctionnalités principales :**
1. Authentification unique
> Une authentification permet a l'utilisateur d'accéder a plusieurs services, plus la fonctionnalité Kerberos Bridge qui permet a un utilisateur authentifié sur un poste de travail avec Kerberos pourra être authentifié avec Keycloak.
2. Fédération d'identité
> Il se connecte nativement aux serveur LDAP (Lightweight Directory Access Protocol) ou Active Directory existant.
3. Service d'autorisation
> Offre une granularité fine dans la définition des autorisations
4. Support des protocoles
> Supporte nativement OpenId Connect, OAuth 2.0 et SAML.

De plus, il bénéficie de meilleurs avantages, tels que une communauté et un un service client efficace, dynamique et réactif. Très peu gourmant niveau ressources système, une bonne documentation, des solutions personnalisable, et il est plus intuitif que son compétiteur Gluu.

### Gluu : 

**Fonctionnalités principales :** 

1. SSO et authentification forte

2. Complète avec d'autre composants

3. Solution récente.

Il reste néanmoins moins optimisé que Keycloak et gourmant en ressource (8Gb RAM, 40Go espace disque) car son architecture qui requiert de multiples composant devient assez lourde. La documentation est moins fournit car c'est récent, ainsi que la communauté est moins réactive que Keycloak.

### FusionAuth : 

**Fonctionnalités principales :**
1. SSO et authentification forte

2. Thème personnalisable

Plusieurs problème ici aussi, c'est que il dispose d'une version gratuite et payante, la version gratuite est donc limitée. Mais sa granularité est un bon poitn car elle permet d'inclure l'utilisateur dans des groupes avec différents accès. Mais niveau sécurité la version gratuite reste un mauvais choix car en plus du mot de passe avec notamment un code OTP non chiffré et envoyé par SMS, cela devient donc plus facilement piratable.

# Solution choisie:

Les solutions choisies pour le ERP et le SOA se trouvent dans leurs analyses respectives.

Pour la solution du IAM, nous allons choisir Keycloak car premièrement il est open source, bien documenté et plus facile a prendre en main que ses compétiteurs. De plus il est léger et permet d'avoir un système assez sécurisé pour notre entreprise.


Source :
* [access-manager.net](https://www.access-manager.net/gestion-des-identites-les-cles-pour-comprendre/#:~:text=En%20utilisant%20la%20solution%20IAM,à%20de%20nombreux%20comptes%20utilisateurs.)

* [digitalberry.fr](https://www.digitalberry.fr/iam-comparatif-des-outils-open-source/)

