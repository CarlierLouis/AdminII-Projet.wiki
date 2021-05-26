# Arborescence
## Résolveur:
```bash
/
|
--etc
    |
    --bind
         |--named.conf
```
## SOA interne:
```bash
/
|
--etc
    |
    --bind
         |--named.conf
         |--master
                 |--woodytoys.intranet
                 |--0.16.172.in-addr.arpa
```
## Web interne:
Partie avec le code php du site.
```bash
/
|
--var
    |
    --www
        |--index.php
```
Partie de configuration apache et des hôtes virtuels.
```bash
/
|
--etc
    |
    --apache2
            |--apache2.conf
            |--sites-available
                             |--intranet.conf
```
Dans le fichier apahce2.conf se trouve la configuration principale d'apache<br>
Dans le dossier sites-available se trouvent intranet.conf, le fichiers de configurations du "Virtual Host" nécessaires afin d'activer ou de désactiver le site.

# Ajout, modification et suppression
## Web interne:
### Comment ajouter un nouveau site ?
Pour ajouter un site il suffit d'ajouter un fichier .conf dans le dossier sites-availables, et de configurer l'hôte virtuel.<br>
Exemple de configuration d'hôte virtuel:
```bash
<VirtualHost *:80>
        ServerName erp.intranet.l1-1.ephec-ti.be
        ServerAdmin l.carlier.intranet.l1-1.ephec-ti.be
        DocumentRoot /var/www/
	
	Redirect permanent / http://erp.intranet.l1-1.ephec-ti.be/
	
	<Directory />
        Options FollowSymLinks
        AllowOverride all 
    </Directory>

 <Directory "/var/www/">
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Require all denied
        Require ip 172.16.0.0/24
        Require ip 198.168.1.0/24
        Require ip 198.168.2.0/24
        Require ip 198.168.3.0/24
        Require ip 198.168.4.0/24
        Require ip 198.168.5.0/24
        Require ip 198.168.6.0/24
 </Directory>
 
        errorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
	
RewriteEngine on
RewriteCond %{SERVER_NAME} =erp.intranet.l1-1.ephec-ti.be
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]

</VirtualHost>
```
Ensuite lorsque le fichier est configuré et enregistré, il faut exécuter les commandes suivantes:
```bash
cd /etc/apache2/sites-available
a2ensite [nom du fichier de configuration (ici intranet.conf)]
service apache2 reload
```
### Comment désactiver un site ?
Pour désactiver un site, il suffit d'exécuter les commandes suivantes:
```bash
cd /etc/apache2/sites-available
a2dissite [nom du fichier de configuration]
service apache2 reload
```
De cette manière, le site sera désactivé tout en ne supprimant aucun fichier de configuration, ainsi on pourra le réactiver à tout moment rapidement en utilisant les commandes vues au dessus.<br>
Cependant si on désire supprimer définitivement un site, il suffit simplement de supprimer tous les fichiers de configuration lié à celui-ci (code html/php ou autre, fichier .conf ainsi que les déclarations dans le DNS si toute fois on souhaite supprimer le nom de domaine).

### Comment modifier la configuration d'un site ?
Si on souhaite modifier la configuration d'un hôte virtuel ou le code d'un site, il suffit simplement de le modifier, d'enregistrer les changements et de relancer le service afin que les modifications soient bien prises en compte. Si le site en question était déjà activé, les changement apportés ne le désactiveront pas.<br>
Pour relancer le service apache:
```bash
service apache2 reload
```

## Base de donnée:
### Comment ajouter un nouvel utilisateur à la db ?
Avant tout il faut se rendre sur la machine responsable du service mysql et accéder à l'interface de ce service.<br>
Pour se faire, il faut exécuter la commande suivante:
```bash
mysql -u root -p
```
Ensuite afin d'ajouter un nouvel utilisateur, nous allons utiliser les commande qui suivent:
```bash
CREATE USER [nom du nouvel utilisateur] IDENTIFIED WITH mysql_native_password BY '[mot de passe]';
GRANT ALL PRIVILEGES ON [nom de la db].* TO '[nom utilisateur choisi au dessus]';
```
### Voici également quelques commandes mysql de base à connaitre afin de ne pas faire d'erreur lors de la modification de la base de données:
* `SHOW DATABASES;` permet d'avoir une vue d'ensemble de toutes les db présentes sur le service.
* `use wt_db;` sélectionne une db, il est impératif de faire cette commande avant d'effectuer une modification car il faut être certain de se trouver dans la bonne base de données et de ne pas faire de bêtes erreurs.
* `SHOW TABLES;` permet d'avoir une vue d'ensemble de toutes les table présentes sur la db sélectionnée.
* `SELECT * FROM jouets;` permet d'avoir une vue d'ensemble de tous les éléments présents dans une table, ici "jouets".

## Poste utilisateur:
### Comment ajouter un nouveau poste utilisateur au réseau interne?
Pour se faire il suffit simplement de renseigné l'ip du dns interne mis en place pour l'intranet dans le fichier `resolv.conf` qui se trouve dans le `/etc` de la machine que l'on désire ajouter.

# Mise à jour 
## Web interne:
Pour mettre à jour apache il faut exécuter les commandes suivantes:
```bash
sudo apt-get update && sudo apt-get upgrade
sudo apt install apache2
```
## Résolveur:
Pour mettre a jour bind il faut exécuter les commandes suivantes:
```bash
sudo apt-get update && sudo apt-get upgrade
sudo apt install bind9
```
Pour arrêter et relancer le service:
```bash
systemctl stop named
systemctl start named
```

## SOA interne:
Pour mettre a jour bind il faut exécuter les commandes suivantes:
```bash
sudo apt-get update && sudo apt-get upgrade
sudo apt install bind9
```
Pour arrêter et relancer le service:
```bash
systemctl stop named
systemctl start named
```
## Autre:
Pour effectuer une simple mis à jour du système d'une machine:
```bash
sudo apt-get update
sudo apt-get upgrade
```

# Lancement des services et informations nécessaires pour le Troubleshooting
## Démarrage et test
### Résolveur:
* Pour démarrer le service: `named -g`.
* Pour tester la conformité du fichier de configuration `named-checkconf /etc/bind/named.conf`.

### SOA interne
* Pour démarrer le service: `named -g`.
* Pour tester la conformité du fichier de configuration `named-checkconf /etc/bind/named.conf`.
* Pour tester la conformité du fichier de zone `named-checkzone woodytoys.intern /etc/bind/master/woodytoys.intranet`.

### Web interne:
Pour vérifier l'état du service apache: `sudo systemctl status apache2`.

### Autres commandes:
Voici des commandes/outils qui peuvent s'avérer très utiles afin de tester le bon fonctionnement de nos services:
* `dig [serveur] [nom] [type]`: dig est un utilitaire en ligne de commande qui effectue une recherche DNS en interrogeant des serveurs de noms et en vous affichant le résultat.
* `ping [adresse ip]`: cette commande permet de tester l'accessibilité avec une autre machine.
* `elinks [url du site]`: eLinks est un navigateur web en mode texte, très pratique si on veut tester l'accessibilité à un site et voir le rendu de celui-ci depuis le terminal d'une machine.<br><br>
Ces outils n'étant pas forcément implémenter par défaut, il faudra les installer afin d'utiliser ces commandes.
## Fichiers logs
Si une panne survient et qu'un service ne fonctionne plus comme il le devrait, il faut se pencher sur les fichiers .logs qui contiennent probablement la cause de l'erreur.<br>
### Web interne:
Pour se rendre dans le fichier où se trouve les logs, il faut exécuter la commande suivante:
```bash
cd /var/log/apache2
```
Là se trouve nos 2 fichiers:
* access.log: est un fichier texte généré par Apache à chaque requête. Il se compose d'une multitude de lignes , chaque ligne correspondant à une requête.
* error.log: est le journal des erreurs du serveur. C'est dans celui-ci que le démon Apache httpd va envoyer les informations de diagnostic et enregistrer toutes les erreurs qui surviennent lors du traitement des requêtes
 
### Résolveur et SOA interne:
Pour se rendre dans le fichier où se trouve les logs, il faut exécuter la commande suivante:
```bash
cd /var/log/apt
```
Là se trouve le fichier history.log

### Base de données:
Pour se rendre dans le fichier où se trouve les logs, il faut exécuter la commande suivante:
```bash
cd /var/log/mysql/
```

# Erreurs fréquentes
## En général:
Si le service refuse de se lancer correctement, c'est peut être parce que le port qu'il souhaite utiliser est déjà occupé. La commande "Netstat" peut alors être d'une grande utilité afin de détecter quel autre service utilise ce port.<br>
Par exemple, la commande `netstat -a` affiche toutes les connexions TCP actives et les ports TCP et UDP sur lesquels l'ordinateur écoute.<br>
Ou encore la commande `netstat -tlnp |grep :[numéro de port]` permet de déterminer le service qui écoute le port choisi.<br><br>
Ensuite, si on souhaite "tuer" un processus afin de libérer un port et de pouvoir le réallouer, on peut utiliser la commande `kill [numéro de port]`<br>

## Résolveur:
Il faut s'assurer que le service bind9 soit accessible, si ce n'est pas le cas, l'erreur suivante sera retournée `error : connection timed out; no servers could be reached` <br>
Afin de corriger cela il faut se rendre dans le dossier `/etc/bind/` dans le fichier named.conf afin d'ajouter dans la partie options `listen-on port 53 { any; };`.

## Web interne:
* Vérifier que le site est bien activé, il suffit juste de lancer la commande d'activation d'un site et si celui-ci était bien activé, un message l'indiquera. Au contraire, si rien ne s'affiche s'est que le soucis venait bien de là et qu'il est à présent opérationnel.<br>
Exemple:
```bash
/etc/apache2/sites-available# a2ensite intranet.conf
Site www already enabled
```
* Erreur lors de la configuration des hôtes virtuels, ces erreurs sont fréquentes, c'est pourquoi il est important de bien vérifier les points suivant:
1. Le "ServerName" est correct.
2. Le "DocumentRoot" est bien le répertoire dans lequel se trouve le code du site dont on souhaite configurer l'hôte virtuel.
3. Le paramètre du "<Directory [chemin du répertoire]>" correspond au répertoire dans lequel on veut appliquer les directives présentes.