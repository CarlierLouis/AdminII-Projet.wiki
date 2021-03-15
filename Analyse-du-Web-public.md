# Besoins techniques

Etant donné que la vente de produits ne s'effectue que en B2B l'entreprise à besoin de différents sites web pour permettre une vente optimisée aux différents revendeurs ainsi que la présentation de leur produits aux restes des utilisateurs.

## Sites externes 

Il y aura 2 sites web destinées aux clients externes :
 * Un site dynamique, en PHP/MySQL pour la vente de jouets aux revendeurs.
 * Un site statique en HTML/CSS pour le site vitrine destinée à la présentation de produits.

### Site revendeurs
L'adresse du site **réservé** aux revendeurs est : b2b.woodytoys.be . 

Il n'est donc pas accessible via le portail Web public "WWW".
Ce site a pour fonction de permettre un contact direct avec les partenaires de l'entreprise et la vente de produits à ces derniers.
Il faudra donc mettre en place un service pour ne permettre l'accès qu'au revendeurs.

Etant donné que le site est dynamique il faudra également inclure un service pour connecter la base de donnée MySQL au site web.

### Site vitrine 

L'adresse du site vitrine est quant à elle destinée au grand public. On peut le retrouver à l'url suivante: www.woodytoys.be

Ce site se veut statique et doit être accessible par tous via le **portail Web public**. Il n'a pour seule utilisation de **montrer** les produits fabriqués par l'entreprise.

## Serveur

Nous utiliserons Apache comme serveur.

# Configuration

* C Créer un conteneur apache pour chacun des sites depuis une image httpd:2.4 de DockerHub. Les reqêtes seront ecouté sur le port 8080 
