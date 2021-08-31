# Introduction
Docker est un logiciel libre permettant de lancer des applications dans des conteneurs logiciels. (<a href="https://fr.wikipedia.org/wiki/Docker_(logiciel)">1</a>). Il peut être comparé à des machines virtuelles (MV) car les conteneurs simulent l'utilisation d'OS Linux mais a plus faible capacité de mémoire que les MV.

Nous utilisons docker dans ce projet afin de diminuer l'espace qui nous est nécessaire et d'en augmenter nos capacités de rendement (plusieurs serveurs mis en place sur une même machine). Nous utilisons la version classique de docker, c'est-à-dire que nous utilisons un simple fichier "d'installation", le "dockerfile", afin de créer des images et nos conteneurs.

# Utilisation
Comment ça marche ? La première étape dans notre processus est l'utilisation du "Dockerfile". Nous devons le configurer afin de remplir certaines caractéristiques. Nous devons inscrire différents éléments : sur quelle image nous souhaitons nous baser (souvent ubuntu), quelle installation (ou mise à jour) nous souhaitons, si nous copions des fichiers depuis un certains dossier dans le conteneur et la commande nécessaire au démarrage de celui-ci.

Voici un exemple qui nous a été utile afin de créer le service SOA externe : 
```#Initialisation à partir d'une image ubuntu
FROM ubuntu:latest

#Installation de bind9 et d'outils supplémentaires au débugging
RUN apt update && apt upgrade -y && apt install bind9 bind9utils dnsutils net-tools -y

#Copie des fichiers d'installations préparé et configuré
COPY named.conf /etc/bind/

COPY l1-1.ephec-ti.be /etc/bind/zones/

#Exposition des ports de l'image sur le port 53 tcp et udp
EXPOSE 53/udp
EXPOSE 53/tcp

#Commande réalisé au démarage du conteneur
CMD ["named", "-c", "/etc/bind/named.conf", "-g"]
```
Pour quelle raison nous copions des fichiers ? Dans le cas où nous utilisons fréquemment Github afin d'enregistrer nos travaux réalisés, car reproduire un fichier de configuration uniquement en ligne de commande docker serait un peu laborieux.

L'image peut être construite si nous nous trouvons dans le répertoire courant du Dockerfile (ou autre part) et que nous utilisons cette commande : 
```
docker build -t <nom de l'image souhaité> .
```

Après cela, nous pouvons créer le conteneur sur base de l'image créer précédemment : 
```
docker run -tid -p <adresse ip publique>:53:53/tcp -p <adresse ip publique:53:53/udp --name <nom du conteneur souhaité> soa-pub
```

Par la suite lorsque que j'ai besoin de configurer directement le service, je m'introduis dans le conteneur à l'aide de cette commande : 
```
docker exec -ti <nom du conteneur> bash
```
Et voilà comment nous utilisons la technologie Docker.

# Conclusion
Docker est une technologie très intéressante de part ses capacités et caractéristiques dans l'administration de systèmes. Néanmoins il est déconseillé de l'utiliser à des fins professionnels mais plutôt de l'utiliser dans un cas de simulation. L'avantage est de pouvoir créer, supprimer, modifier à tout instant sans avoir une contrainte de machine et d'espace mémoire.