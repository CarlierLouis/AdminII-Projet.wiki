Responsable : Louis Carlier
# Modélisation du réseau de WoodyToys
![](https://media.discordapp.net/attachments/675417046888218641/821763629724598283/shema-woodytoysV2.png?width=704&height=676)<br><br>
Voici le schéma de notre réseau WoodyToys, il est réparti en 3 zones distinctes, chaque zone contient plusieurs éléments/services à mettre en place : <br>
* <h3>La zone Interne : </h3>
Cette zone contient le SOA interne, le résolveur, le site Web erp ainsi que la base de données. <br>
* <h3>La zone DMZ : </h3>
Dans cette zone, nous avons le SOA externe, le service Mail, les 2 sites web de l'entreprise "www.woodytoys.be + 
b2b.woodytoys.be" ainsi que le service VoIp.<br>
* <h3>La zone où sont regroupé les différents postes de travail des différentes sections de la société : </h3>
Cette zone se compose de plusieurs sous-réseaux représentant les différentes parties "physiques" de l'entreprise.<br><br><br><br>
# Schéma du prototype
![](https://media.discordapp.net/attachments/675417046888218641/821775711856754718/shema-prototype.png?width=512&height=676)<br><br>
Voici le schéma de notre prototype : <br><br>
Nous avons décider de répartir les différents services à mettre en place sur nos 3 vps afin de séparer ceux qui doivent être accessibles uniquement en interne et ceux qui doivent être accessibles à la fois à l'intérieur et à l'extérieur de l'entreprise :<br>
* Le VPS de Louis regroupe les services internes ainsi que les postes de travail des différentes sections de l'entreprise.
* Le VPS de Nicolas et celui de Lucas regroupent les services de la DMZ.
<br>
Nous avons également pris la décision de travailler avec Docker afin de "stocker" les différents éléments/services dans des conteneurs.<br>