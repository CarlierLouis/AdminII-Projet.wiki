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

## Serveur web

### Solutions possibles 

Il existe plusieurs  type de serveurs webs disponibles sur le marché : 
 1. Apache HTTP Server Architecture 
 2. Nginx Architecture
 3. IIS Architecture 

### Comparatif

Nous évaluerons les différentes possibilités selon 6 critères 
1. Sa sécurité
2. Sa gestion du trafique
3. Son support/documentation
4. Performance
5. Sa flexibilité
6. Usage Mémoire

En terme de sécurité les 3 serveurs web ne sont plus à défendre. Ils sont en effet grandement utilisé dans le monde du web ( plus de 70 % selon le site W3Techs) et sont donc fortement sécurisé. 

Quand on parle de gestion de trafic, on parle de combien de connexions simultanées est capable de géré un serveur. Nginx et Apache ont des performances bien plus élevées que le serveur de Windows ISS. Nginx vient remplir les lacunes de Apache dans sa gestion de trafic comme vous montre l'image de gestion de trafic dans les sources plus bas dans l'analyse.

Pour ce qui est de la documentation/communauté, de nouveau IIS étant un software propriétaire (Windows) n'a pas une documentation aussi facile d'accès et une communauté large comme celle de Nginx et Apache.

En terme de performance selon le blog de hackr.io, Nginx serait 2.5 x plus rapides que Apache pour un site statique selon un test sur 1000 connexions simultanées. Par contre pour ce qui est du contenu dynamique, Apache et Nginx ont une performance similaire... Une des raisons probables est que le temmps de gestion se passe surtout sur l'environnement PHP plutôt que le serveur Web. 

Grâce à l'utilisation de modules, Apache peut depuis longtemps être très flexible et s'adapter aux différents besoins du client (Plus de 60 modules sont disponibles et d'autre encore sont disponibles sur le Net). Apache permet également, grâce au .htaccess, aux utilisateurs non-privilégié de modifier/contrôler certains aspects du site sans en devoir modifier la configuration principal. Il est plus facile à installer et à configurer qu'un serveur Nginx. Nginx quant à lui ne permets pas l'ajout de modules officiellement même s'il est possible d'en rajouter via des tiers non officiels.

Nginx et Apache ont l'avantage d'être multiplateformes là ou IIS ne fonctionne que sous Windows.

# Conclusion

Nous avons décidé d'utiliser Apache comme serveur Web . En effet, il correspond parfaitement aux besoins de notre client, Woodytoys. Etant donné que les sites de l'entreprise sont codés en HTML/CSS (statique) ainsi que en PHP/MySQL (dynamique), Apache n'a aucun problème à gérer ces derniers. 

# Sources utilisés 

#### Gestion de traffic

![Performance Impact Ngix vs Apache](https://kinsta.com/wp-content/uploads/2019/06/performance-impact-nginx-vs-apache.png) 

[hackr.io ](https://hackr.io/blog/nginx-vs-apache#:~:text=NGINX%20performs%202.5%20times%20faster,fast%20and%20consumed%20less%20memory.)

[W3Tech ](https://w3techs.com/technologies/comparison/ws-apache,ws-microsoftiis,ws-nginx)

[Nginx vs Apache](https://kinsta.com/blog/nginx-vs-apache/#apache)