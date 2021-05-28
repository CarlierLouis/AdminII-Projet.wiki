# Arborescence
### SOA externe
```bash
/
|
--etc
    |
    --bind
        |--named.conf
        |--l1-1.ephec-ti.be
```

Dans le fichier named.conf se trouve la configuration du serveur.
Le fichier l1-1.ephec-ti.be est le fichier de zone relié directement au fichier de configuration. <br><br>


# Configuration
### Dockerfile et conteneur
Le Dockerfile :
```bash

#Initialisation à partir d'une image ubuntu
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

Afin de créer l'image à partir du conteneur dans le fichier courant, nous utilisons la commande suivante :
```bash
docker build -t soa-pub .

```

Et nous démarrons le conteneur sur base de l'image que nous venons de créer et en ouvrant les ports TCP et UDP :
```bash
docker run -tid -p 135.125.101.197:53:53/tcp -p 135.125.101.197:53:53/udp --name soa-pub soa
```

### Configuration du serveur ainsi que de son nom de zone externe
La configuration du DNS n'est pas la plus complexe et tout peut tenir dans le fichier named.conf car la demande en configuration est petite. Dans le cas inverse nous aurions utilisé plusieurs fichiers.
```bash
options {
	
	directory "/var/bind";
	
	//Ecoute sur le port 53 en IPv4
	listen-on port 53 { any; };
	//Refus d'écoute en IPv6
	listen-on-v6 { none; };
	
	//Tout le monde peut faire des requêtes au service
	allow-query { any; };
	
	//Personne ne peut récupérer d'information depuis de ce DNS
	allow-transfer {
		none;
	};

	//Fichier contenant le numéro pid du service
	pid-file "/var/run/named/named.pid";

	//N'est pas le résolveur donc refus de la récursion
	allow-recursion { none; };
	recursion no;
};

//Définition du nom de zone ainsi que de sa location
zone "l1-1.ephec-ti.be" {
    type master;
    file "/etc/bind/l1-1.ephec-ti.be";
};
```

### Configuration du fichier de zone
Le fichier de zone va reprendre tous les services du réseaux ayant besoin d'un accès distant et les traduire en nom de domaine.
```bash
$ ORIGIN l1-1.ephec-ti.be.
$ $TTL 604800
@       IN      SOA     ns.l1-1.ephec-ti.be. root.l1-1.ephec-ti.be. (
                        1           ; Serial
                        604800      ; Refresh
                        86400       ; Retry
                        2419200     ; Expire
                        604800 )    ; Negative Cache TTL

;Attribution du "name server" (NS)
l1-1.ephec-ti.be.   	IN      NS      ns.l1-1.ephec-ti.be.
ns.l1-1.ephec-ti.be.   	IN      A       135.125.101.197			; VPS de Nicolas

;Attribution des noms de domaine pour les sites web publics
b2b			IN 		A		135.125.101.242		; Web serveur pour revendeur, VPS de Louis
www			IN		A		135.125.101.242		; Web serveur pour client de tous les jours, VPS de Louis

;Attribution du nom de domaine pour le mail
mail			IN		A		135.125.101.197	; Serveur mail, VPS de Nicolas
@			IN		MX		10	mail.l1-3.ephec-ti.be.

voip			IN		A		51.210.7.20		; Serveur de la VoIP, VPS de Lucas

_sip._tcp		86400		IN	SRV		10		100		5060		voip.l1-1.ephec-ti.be.
_sip._udp		86400		IN	SRV		10		100		5060		voip.l1-1.ephec-ti.be.
```

Ici, nous avons configuré le nom de domaine "l1-1.ephec-ti.be" aux différents services du projet : mail, VoIP, Web. La configuration du nom de domaine pour la VoIP n'est pas nécessaire dans notre cas vu que nous ne travaillons pas dessus. Dans le cas professionnel, nous ne l'aurions pas configuré.

### Comment modifier une configuration ?
Si on souhaite modifier la configuration du DNS, il suffit simplement de le modifier, d'enregistrer les changements et de relancer le service afin que les modifications soient bien prises en compte.<br>
Pour relancer le service DNS il existe deux manières :
```bash
named -g
//ou alors il faut relancer le conteneur
docker stop <nom du conteneur>
docker start <nom du conteneur>
```
# Mise à jour
Pour mettre à jour bind, il est conseillé de copier les fichiers de configurations et d'utiliser les commandes suivantes :
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install bind9
```

Après il suffit de remettre les fichiers copiés.


# Informations nécessaires pour le Troubleshooting
Dans le cas ou un problème survient, il faut vérifier les fichiers de logs ou alors exécuter des commandes spécifiques en fonction du cas.<br>
Premièrement si nous changeons la configuration des fichiers nous devons vérifier la bonne configuration de ceux-ci :
```bash
named-checkconf //Vérifie le fichier de configuration named.conf
named-checkzone l1-1.ephec-ti.be l1-1.ephec-ti.be //Vérifie si le fichier de zone l1-1.ephec-ti.be donne comme nom de domaine l1-1.ephec-ti.be
```

Deuxièmement, si nous n'avons rien modifié nous pouvons vérifier les logs du serveur depuis l'extérieur du conteneur :
```bash
docker log <nom du conteneur>
```

Et enfin nous pouvons regarder dans les fichier de logs du conteneur :
```bash
/var/log/bind/
```

# Erreur trouvé lors de la réalisation de ce service
Lorsque nous configurons le fichier de zone, il ne faut pas oublier d'ajouter un "." à la fin d'un nom de domaine afin d'avertir le fichier que nous souhaitons nommer un nouveau nom. Cela entraîne une confusion du serveur et peut doubler le nom de domaine.<br> 
Exemple:
```bash
$ORIGIN l1-1.ephec-ti.be
$ $TTL 604800
@       IN      SOA     ns.l1-1.ephec-ti.be. root...
```

Nous oublions bien le "." et lors du lancement du service, il pense que le nom de domaine doit être "l1-1.ephec-ti.be.ns.l1-1.ephec-ti.be" ce qui est faux.