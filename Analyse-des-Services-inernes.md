## Besoins
Le client possède 7 locaux avec différents services. Ils sont : 
- Le hangar
- L'atelier de production
- Les commerciaux
- Deux locaux pour la comptabilité
- Le secrétariat
- La direction

Les services internes reprennent différents services. Dans le cadre de ce projet, nous avons besoin : 
- D'un résolveur interne
- D'un SOA interne
- D'un service web pour accueillir un site web ERP (Enterprise Resource Planning : Progiciel de gestion intégré)
- D'une base de donnée

## Possibilités
<h3>1) DNS</h3>
Pour le service DNS, nous avons besoin d'un résolveur ainsi que d'un SOA interne. Bind9 : "Un serveur qui héberge le service DNS est appelé "serveur de noms". Ubuntu est livré par défaut avec BIND (Berkley Internet Naming Daemon), le serveur DNS le plus utilisé sur Internet.". Les différentes comparaisons avec d'autres possibilités de serveur DNS sont décrites dans la section "Analyse du DNS public".<br>

<h3>2) Serveur Web</h3>
- Apache : "The Apache HTTP Server Project is an effort to develop and maintain an open-source HTTP server for modern operating systems including UNIX and Windows. The goal of this project is to provide a secure, efficient and extensible server that provides HTTP services in sync with the current HTTP standards.". Le serveur Apache est souvent mis en relation avec la base de données MySQL afin de former un XAMP, WAMP ou MAMP(Linux/Windows/MacOS Apache MySQL PHP). D'autres possibilités s'offrent à nous pour l'hébergement web : Nginx, IIS,... <br>
- Nginx est un service d'hébergement web open-source, tout comme Apache. Il est le deuxième serveur Web le plus utilisé juste après Apache. Il augmente dans sa popularité de plus en plus et a déjà dépassé Apache sur certains critères.<br>
- IIS est développé par Microsoft et est incorporé à Windows. Il est le troisième service web le plus utilisé. Il est donc un outil réservé à l'utilisation de Windows. Nous utilisons un système Linux donc, il ne rentre pas dans nos critères d'acceptations. Il est un service qui aurait plusieurs failles de sécurités.
<br>

<h3>3) Base de données</h3>
La base de données MySQL a été demandée dans le cadre de ce projet.<br>

## Justifications
<h3>1) DNS</h3>
Nous avons décidé de fonctionner, pour le résolveur ainsi que le SOA, sous Bind9 ("Un serveur qui héberge le service DNS est appelé "serveur de noms". Ubuntu est livré par défaut avec BIND (Berkley Internet Naming Daemon), le serveur DNS le plus utilisé sur Internet."). Les différentes comparaisons avec d'autres possibilités de serveur DNS sont décrites dans la section "Analyse du DNS public". Le fait d'utiliser Bind en interne et en externe permet une facilité de configuration du DNS grâce au fait que nous utilisons la même technologie. La compréhension n'en sera que plus clair pour les développeurs.<br>

<h3>2) Serveur Web</h3>
Le service web fonctionne sur un serveur Apache ("The Apache HTTP Server Project is an effort to develop and maintain an open-source HTTP server for modern operating systems including UNIX and Windows. The goal of this project is to provide a secure, efficient and extensible server that provides HTTP services in sync with the current HTTP standards."). Le serveur Apache est souvent mis en relation avec la base de données MySQL afin de former un XAMP, WAMP ou MAMP(Linux/Windows/MacOS Apache MySQL PHP). D'autres possibilités s'offrent à nous pour l'hébergement web : Nginx, IIS,... <br>
- Nginx est un service d'hébergement web open-source, tout comme Apache. Il est le deuxième serveur Web le plus utilisé juste après Apache. Il augmente dans sa popularité de plus en plus et a déjà dépassé Apache sur certains critères.<br>
- IIS est développé par Microsoft et est incorporé à Windows. Il est le troisième service web le plus utilisé. Il est donc un outil réservé à l'utilisation de Windows. Nous utilisons un système Linux donc, il ne rentre pas dans nos critères d'acceptations. Il est un service qui aurait plusieurs  failles de sécurités.
<br>

## Eléments à mettre en place
Résolution DNS :<br>
- Un résolveur DNS est installé et configuré<br>
- La résolution DNS n'est pas accessible par des machines externes<br>

Zone DNS interne :<br>
- Un SOA interne est disponible<br>
- Les différents services internes sont référencés dans la zone interne<br>
- Une zone reverse est configurée<br>
- La zone interne n'est pas accessible de l'extérieur<br>

Intranet :<br>
- Le site internet fournis une page HTML simple<br>
- Il est accessible uniquement via le réseau interne<br>
- Le site est dynamique grâce à PHP et une base de donnée (MySQL) (Nous pouvons y ajouter des éléments)<br>

Postes utilisateurs :<br>
- Les postes utilisateurs sont sur des conteneurs docker<br>
- Les différents postes ont accès aux différents services internes et externes<br>

## Sources 
https://doc.ubuntu-fr.org/bind9#:~:text=Le%20service%20DNS%20(Domain%20Name,se%20souvenir%20des%20adresses%20IP, consulté le 14/03/2021

https://www.cegid.com/fr/faq/quest-quun-erp/#:~:text=Un%20ERP%20(Enterprise%20Resource%20Planning,services%20op%C3%A9rationnels%20d'une%20entreprise, consulté le 14/03/2021

https://httpd.apache.org/, consulté le 14/03/2021

https://fr.wikipedia.org/wiki/Docker_(logiciel), consulté le 15/03/2021

https://fr.wikipedia.org/wiki/NGINX, consulté le 17/03/2021

https://fr.wikipedia.org/wiki/Serveur_web#Logiciel_de_serveurs_HTTP, consulté le 17/03/2021