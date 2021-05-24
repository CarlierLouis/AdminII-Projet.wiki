Responsable : Louis Carlier
# Modélisation du réseau de WoodyToys
![](https://user-images.githubusercontent.com/63374771/115989999-4e8bfb80-a5c1-11eb-8b28-736ece7f6207.png)<br><br>
Voici le schéma de notre réseau WoodyToys, il est réparti en 3 zones distinctes, chaque zone contient plusieurs éléments/services à mettre en place : <br>
* <h3>La zone Interne : </h3>
C'est la zone la plus sécurisée du réseau, dans celle-ci se trouve les services internes ainsi que les données les plus sensibles de l'entreprise.<br><br>
Donc cette zone contient le SOA interne, le résolveur, le site Web erp ainsi que la base de données. <br>
* <h3>La zone DMZ : </h3>
DMZ ou "zone démilitarisée" est la zone dans laquelle se trouve les services qui doivent être accessibles à la fois à l'intérieur et à l'extérieur de l'entreprise.<br><br>
Dans cette zone, nous avons le SOA externe, le service Mail, les 2 sites web de l'entreprise "www.woodytoys.be + 
b2b.woodytoys.be" ainsi que le service VoIp. Comme vu au cours, positionner le service mail dans la zone DMZ permet une sécurité du service plus grande.<br>
* <h3>La zone où sont regroupé les différents postes de travail des différentes sections de la société : </h3>
Cette zone se compose de plusieurs sous-réseaux représentant les différentes parties "physiques" de l'entreprise (atelier, direction ,commerciaux ,compta, secrétariat).<br><br><br><br>
# Schéma du prototype
![](https://user-images.githubusercontent.com/63374771/119326943-bdbd4400-bc82-11eb-9eb4-2488d62935c1.png)<br><br>
Voici le schéma de notre prototype : <br><br>
Nous avons décider de répartir les différents services à mettre en place sur nos 3 vps afin de séparer ceux qui doivent être accessibles uniquement en interne et ceux qui doivent être accessibles à la fois à l'intérieur et à l'extérieur de l'entreprise (quitte à parfois séparer certains services comme le web et la db) :<br>
* Le VPS de Louis regroupe les services internes, le service web ainsi que les postes de travail des différentes sections de l'entreprise.
* Le VPS de Nicolas et celui de Lucas regroupent les services de la DMZ.
<br>
Nous avons également pris la décision de travailler avec Docker afin de "stocker" les différents éléments/services dans des conteneurs.<br><br><br>

# Transposabilité des configurations
Nos différentes configurations réalisées lors de ce prototype seront facilement transposable vers la "réelle" entreprise.<br><br>
En effet, ces différents fichiers de configuration accessibles sur notre github seront triés de manière claire en fonction du service auquel ils se rapportent.<br><br>
Seul petit bémol, nous avons implémenter les différents services dans des containers docker, ce qui ne sera pas le cas pour le client. Ceci n'est pas un gros problèmes, mais il est important de préciser que certaines configurations ne se feront pas exactement de la même manière:<br>
* Premièrement, les différents outils implémentés dans les Dockerfiles (via la syntaxe Docker "RUN") et installés dans les différents containers lors du lancement de ceux-ci devront être installer manuellement un à un ou lancer via un script. 
* Ensuite, lors du lancement d'un container Docker simulant une machine, la mise en place du dns se fait directement au démarrage ("docker run ...") via le paramètre "--dns" suivit de l'adresse du dns utilisé. Lors de l'implémentation pour le client, le dns utilisé par une machine devra être préciser manuellement dans le fichier "/etc/resolv.conf". 
* Pour finir, même si le contenu des fichiers de configuration resteront identiques, la structure des dossiers et fichiers pourrait être à revoir lors de la réelle implémentations des services. En effet, si l'arborescence de la future machine n'est pas exactement la même que celle actuelle adaptée en fonction de nos VPS ainsi que des containers docker, quelques modifications s'imposeront.