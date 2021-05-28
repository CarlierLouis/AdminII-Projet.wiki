# Configuration de la sécurisation DNSSEC
Dans le fichier de configuration de bind "named.conf" nous ajoutons les lignes d'options suivantes : 
```bash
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