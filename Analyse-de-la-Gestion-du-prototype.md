Responsable : Louis Carlier
# Modélisation du réseau de WoodyToys
![](https://cdn.discordapp.com/attachments/675417046888218641/820706476070010920/shema-woodytoys.png)<br><br>
Voici le shéma de notre réseau WoodyToys, il est réparti en 3 zones distinctes, chaque zone contient plusieurs éléments/services à mettre en place : <br>
* <h3>La zone Interne : </h3>
Cette zone contient le SOA interne, le résolveur, le site Web erp ainsi que la base de données. <br>
* <h3>La zone DMZ : </h3>
Dans cette zone, nous avons le SOA externe, le service Mail, les 2 sites web de l'entreprise "www.woodytoys.be + 
b2b.woodytoys.be" ainsi que le service VoIp.<br>
* <h3>La zone où sont regroupé les différents postes de travail des différentes sections de la société : </h3>
Cette zone se compose de plusieurs sous réseaux représentant les différentes parties "physiques" de l'entreprise.
# Shéma du prototype