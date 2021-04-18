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

L'attribution des adresses IP locales des différents clients présents dans le sous-réseau est géré par un serveur interne DHCP (Dynamic Host Configuration Protocol). Les adresses des serveurs sont statiques donc n'entraîne aucun besoin de configuration dynamique.

## Possibilités
<h3>1) DNS</h3>
Pour le service DNS, nous avons besoin d'un résolveur ainsi que d'un SOA interne. Nous avons besoin de Bind9 qui va nous aider à configurer et mettre en place les serveurs. Qu'est ce que Bind9 ? En voici une rapide description : "Un serveur qui héberge le service DNS est appelé "serveur de noms". Ubuntu est livré par défaut avec BIND (Berkley Internet Naming Daemon), le serveur DNS le plus utilisé sur Internet.". Les différentes comparaisons avec d'autres possibilités de serveur DNS sont décrites dans la section "Analyse du DNS public".<br>

<h3>2) Serveur Web</h3><br>
Plusieurs possibilités s'offrent à nous : Apache, Nginx et IIS.<br>

- Apache est un service d'hébergement web. En voici une description : "The Apache HTTP Server Project is an effort to develop and maintain an open-source HTTP server for modern operating systems including UNIX and Windows. The goal of this project is to provide a secure, efficient and extensible server that provides HTTP services in sync with the current HTTP standards.". Le serveur Apache est souvent mis en relation avec la base de données MySQL afin de former un XAMP, WAMP ou MAMP(Linux/Windows/MacOS Apache MySQL PHP).<br>

- Nginx est un service d'hébergement web open-source, tout comme Apache. Il est le deuxième serveur Web le plus utilisé juste après Apache. Il augmente dans sa popularité de plus en plus et a déjà dépassé Apache sur certains critères.<br>

- IIS est développé par Microsoft et est incorporé à Windows. Il est développé en "ASP"/"ASP.NET". Il est le troisième service web le plus utilisé. Il est donc un outil réservé à l'utilisation de Windows.<br>

<h3>3) Base de données</h3>
La base de données MySQL a été demandée dans le cadre de ce projet. Il est préférable que la base de données soient présentes en interne dans le réseau car l'utilisation la plus fréquente dans le projet sera l'utilisation du site ERP (interne aux services), et donc le temps des différentes réalisations dans le cadre de l'entreprise doit être optimale. En d'autres termes, si la base de données se trouve rapprochée géographiquement du site, tout ira plus vite pour les employés. <br>

<h3>4) Web ERP</h3>
Le site web interne au réseau de l'entreprise doit est dynamique, ce qui veut dire une utilisation en temps réel de la base de données. PHP est un langage utilisé dans le développement web. Il va donc nous aider à interagir avec la base de données. Il est un langage "backend" ce qui permet une lecture et écriture entre le "frontend" et la base de données. PHP est souvent utilisé avec Apache dans la mise en place de serveur "tout en un" comme un WAMP, par exemple, qui regroupe Windows, Apache, MySQL ainsi que PHP.

## Justifications
<h3>1) DNS</h3>
Bind permet la configuration d'un résolveur et d'un SOA, ce qui limite la quantité de service différents à mettre en place. Le fait d'utiliser Bind en interne et en externe permet une facilité de configuration du DNS grâce au fait que nous utilisons la même technologie. La compréhension n'en sera que plus clair pour les développeurs.<br>

<h3>2) Serveur Web</h3>
Apache est un serveur Web qui est fiable et stable. Sa mise en place est peu laborieuse. Sa communauté est grande de par sa longévité ce qui permet, en cas de problèmes, une résolution plus rapide.<br>

## Eléments à mettre en place
Résolution DNS :<br>
- [ ] Un résolveur DNS est installé et configuré<br>
- [ ] La résolution DNS n'est pas accessible par des machines externes<br>

Zone DNS interne :<br>
- [ ] Un SOA interne est disponible<br>
- [ ] Les différents services internes sont référencés dans la zone interne<br>
- [ ] Une zone reverse est configurée<br>
- [ ] La zone interne n'est pas accessible de l'extérieur<br>

Intranet :<br>
- [ ] Le site internet fournis une page HTML simple<br>
- [ ] Il est accessible uniquement via le réseau interne<br>
- [ ] Le site est dynamique grâce à PHP et une base de donnée (MySQL) (Nous pouvons y ajouter des éléments)<br>

Postes utilisateurs :<br>
- [ ] Les postes utilisateurs sont sur des conteneurs docker<br>
- [ ] Les différents postes ont accès aux différents services internes et externes<br>

## Sources 
https://doc.ubuntu-fr.org/bind9#:~:text=Le%20service%20DNS%20(Domain%20Name,se%20souvenir%20des%20adresses%20IP, consulté le 14/03/2021

https://www.cegid.com/fr/faq/quest-quun-erp/#:~:text=Un%20ERP%20(Enterprise%20Resource%20Planning,services%20op%C3%A9rationnels%20d'une%20entreprise, consulté le 14/03/2021

https://httpd.apache.org/, consulté le 14/03/2021

https://fr.wikipedia.org/wiki/Docker_(logiciel), consulté le 15/03/2021

https://fr.wikipedia.org/wiki/NGINX, consulté le 17/03/2021

https://fr.wikipedia.org/wiki/Serveur_web#Logiciel_de_serveurs_HTTP, consulté le 17/03/2021

https://www.informatiweb-pro.net/admin-systeme/win-server/sujets/serveur-web-iis, consulté le 22/03/2021