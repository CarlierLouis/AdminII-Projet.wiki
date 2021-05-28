# Arborescence
### Postfix
```bash
/
|
--etc
    |
    --postfix
        |--main.cf
        |--master.cf
```
Le fichier main.cf est le fichier de configuration principal du service.<br>
Le fichier master.cf définit les démons à lancer, leur nombre et les "actions" possibles.<br><br>

### Dovecot
```bash
/
|
--etc
    |
    --dovecot
            |--conf.d
                    |--10-auth.conf
                    |--10-mail.conf
                    |--10-master.conf
                    |--10-ssl.conf
```
Le fichier 10-auth.conf gère la configuration des utilisateurs mail (Base de donnée, utilisateurs UNIX).<br>
Le fichier 10-mail.conf gère les emplacements et la gestion des mails des utilisateurs.<br>
Le fichier 10-master.conf définit les protocoles à utiliser.<br>
Le fichier 10-ssl.conf reprend les paramètres de la sécurisation SSL du service.<br>

# Ajout et suppression
### Comment ajouter un nouvel utilisateur
Nous utilisons des utilisateurs UNIX donc la configuration de ceux-ci est très simple :
```bash
adduser <nom de l'utilisateur>
```
Une série de question est posé mais aucune n'est importante sauf la configuration du mot de passe de cet utilisateur.<br><br>

Ensuite il faut ajouter l'utilisateur au fichier reprenant les utilisateurs : 
```bash
<nom>@l1-1.ephec-ti.be    <nom>
```
Enfin, il faut exécuter les commandes suivantes afin de mettre à jour le serveur :
```bash
postmap /etc/postfix/virtual
service postfix restart
```

### Suppression d'un utilisateur
Pour supprimer un compte, il faut exécuter la commande suivante:
```bash
userdel -f <nom d'utilisateur>
```

# Mise à jour 
Pour mettre à jour Postfix il faut exécuter les commandes suivantes:
```bash
sudo apt-get update && sudo apt-get upgrade
sudo apt install postfix
```
Pour mettre à jour Dovecot, en fonction de la version ou nous nous trouvons, l'amélioration vers une version ultérieur dépend. Les différentes possibilités sont accessibles dans la documentation du <a href="https://doc.dovecot.org/installation_guide/upgrading/">site officiel</a>.

# Informations nécessaires pour le Troubleshooting
Le troubleshooting est très important surtout dans un service comme le mail où la configuration est conséquente.

Pour vérifier les mails : 
```bash
mailq |tail -1
```
Pour véifier l'authentification SASL :
```bash
tail -f /var/log/messages|grep sasl
```
Pour vérifier les logs de Postfix
```bash
tail -f /var/log/maillog|grep postfix
```
Pour vérifier si les services tournent : 
```bash
service postfix status
service dovecot status
```
Et vérifier la bonne configuration de Dovecot : 
```bash
tail /var/log/upstart/dovecot.log
```
 
# Problème principal
La configuration de ce serveur est complexe et le fait qu'une action ne se produit pas est difficile à comprendre malgré les possibilités de troubleshooting. Les seuls manières de régler les problèmes apparents est d'utiliser les outils de débogage ainsi que le web. Il faut avancer un peu à l'aveugle si aucune information nous permet de comprendre le problème et sa résolution.