![Schéma du réseau](http://image.noelshack.com/fichiers/2021/35/2/1630397727-schema-archi-v5.png)

#### Commentaires

Notre réseau sera composé de 3 parties:
1. La DMZ-192.168.5.0/24 ou se situeront les services accessibles depuis l'extérieur, à savoir le serveur VOIP-192.168.5.1, le SOA externe-192.168.5.2, le serveur mail-192.168.5.3 et le serveur Web-192.168.5.4
2. La deuxième partie (192.168.1.0/24) contiendra les services internes: Résolveur DNS-192.168.1.1, SOA interne-192.168.1.2, Web interne-192.168.1.3 et Base de données-198.168.1.4
3. La troisième partie est composée des trois sous-réseaux qui composeront l'entreprise:
 * Atelier de production et hangar 192.168.4.0/24
 * Commerciaux et comptabilité 192.168.3.0/24
 * Direction et secrétariat 192.168.2.0/24

Nous avons placé les services externes dans une DMZ afin d'assurer la sécurité du réseau interne de l'entreprise.