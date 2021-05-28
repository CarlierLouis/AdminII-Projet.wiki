# Introduction
Tout service informatique peut se faire attaquer de différentes manières afin de récolter des données, éteindre les serveurs, ... Ici, le DNS connaît deux grandes familles d'attaques (<a href="https://www.it-connect.fr/chapitres/dns-et-securite-quels-sont-les-risques/">1</a>) : 
* Le DNS spoofing
* Le DNS cache poisonning<br>

Le premier consiste a se faire passer pour quelqu'un d'autre afin de récupérer le numéro d'identification du DNS. Le second consiste a une redirection du client vers le pirate ou des sites de phishing. <br><br>

Ici, nous allons installer le DNSSEC qui est une sécurisation de l'authentification du DNS en créant des clés publiques et des clés privés. Sans les clés privées, les pirates auront plus de difficultés à détourner le DNS (<a href="https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-20-fr#:~:text=Afin%20de%20comprendre%20les%20extensions,noms%20de%20domaine%20(%20DNS%20).">2</a>).

# Configuration de la sécurisation DNSSEC (<a href="https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/">3</a>)
Dans le fichier de configuration de bind "named.conf" nous ajoutons les lignes d'options suivantes : 
```bash
allow-transfer { 
	none; //Refus du transfert de zone
};

dnssec-enable yes;
dnssec-validation auto;
```
Cela permettra l'activation du service.

Ensuite nous générons des clés KSK (Key Signing Key) et ZSK (Zone Signing Key) dans le répertoire de bind : 
```bash
dnssec-keygen -a RSASHA256 -b 2048 -f KSK l1-1.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 1024 l1-1.ephec-ti.be
``` 
Il y a donc 2 clés publics et 2 clés privées.
Pour plus de facilité, nous pouvons renommer les clés afin de les retrouver plus facilement dans la suite de la configuration.<br><br>

Après cette étape, nous pouvons indiquer au fichier de zone quelles sont les clés publics : 
```bash
$INCLUDE "l1-1.ephec-ti.be.ksk.key"
$INCLUDE "l1-1.ephec-ti.be.zsk.key"
```
Ces lignes sont à ajouter à la suite de la configuration.<br><br>

Avant de finir, nous devons signer la zone afin de crypter celle-ci et la rendre sécurisé : 
```bash
dnssec-signzone -o l1-1.ephec-ti.be -N INCREMENT -t -k l1-1.ephec-ti.be.ksk.key l1-1.ephec-ti.be l1-1.ephec-ti.be.zsk.key
```
Cette commande génère un fichier signé du fichier de zone. Nous devons donc le référer à la place de l'ancien dans le fichier de configuration de bind : 
```bash
zone "l1-1.ephec-ti.be" IN {
   type master;
   //file "l1-1.ephec-ti.be";
   file "l1-1.ephec-ti.be.signed";
}
```
La configuration est désormais finie, maintenant nous pouvons redémarrer le conteneur afin de relancer le service dns : 
```bash
docker restart soa-pub
```

# Vérification du fonctionnement à l'aide de MX Toolbox
![MX_Toolbox_DNSSEC](https://user-images.githubusercontent.com/78424029/119988476-73abc980-bfc6-11eb-99de-589d628d3e5a.PNG) 