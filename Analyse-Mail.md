## Besoins techniques
Dans le cadre de ce projet, nous avons besoin d'une installation de différents services permettant le lien entre un client externe (ou interne) avec un autre client interne à l'entreprise. Pour ce faire, nous devons installer un DNS, un service SMTP et un service POP3/IMAP. Le service DNS est géré dans les sections "DNS" et "Services internes". Il faut implémenter une adresse contact@l1-1.ephec-ti.be.<br>

Le service mail fournit une adresse mail à chacun des employés sous la forme de nom.prenom@woodytoys.be. Deux adresses sont les références pour l'entreprise :<br>
- contact@woodytoys.be qui est l'adresse du secrétariat<br>
- b2b@woodytoys.be est l'adresse pour les commerciaux<br>

Les employés peuvent avoir accès à leurs mail via un client mail dans l'entreprise ou en-dehors. Nous avons donc besoin d'un MUA (Mail User Agent).<br>

## Possibilités

<h3>1) IMAP et POP3</h3>
D'abord, nous devons savoir quel protocole nous souhaitons utiliser : 

- IMAP permet de récupérer les mails directement sur le serveur. Cela a, comme avantage, de pouvoir gérer les mails depuis plusieurs interfaces différentes.

- POP3 permet de gérer localement (directement sur l'appareil client) les mails. Cela a, comme avantage, de pouvoir gérer ses mails qui sont stockés, gérer son espace de stockage et les changements appliqués (exemple : changements de fournisseur d'hébergement mail). 

Pour les protocoles IMAP et POP3, il existe beaucoup de possibilités différentes mais il certains d'entre eux reprennent les deux protocoles en un. En voici deux : Dovecot et Courier Mail Server.<br>

- Dovecot est un serveur IMAP et POP3 open source. Il est très réputé pour son service IMAP qui est utilisé à plus de 57% dans le monde (plus de 3 millions de machines). Dovecot à été créé pour offrir un système sécurisé. Il offre plusieurs méthodes d'identification comme par exemple NTLM de chez Microsoft (protocole), ce qui le rend plus fiable. Il est simple d'utilisation, peut être vite mis en place et utilise peu de capacité de mémoire. Il intègre un MUA. Son site internet ainsi que sa documentation sont toujours mis à jour et présentent bien (<a href="https://www.dovecot.org/">Dovecot</a>).<br>

- Courier Mail Server est un serveur qui offre les protocoles IMAP, POP3, ESMTP et SMAP (Simple Mail Access Protocol). Il est moins utilisé car son utilisation est plus simple : "It is best known for its IMAP server component.". Son site web n'est plus spécialement attirant, visuellement (<a href="http://www.courier-mta.org/">Courier Mail Server</a>). De plus, le site n'est pas sécurisé.<br>

<h3>2) SMTP</h3>
Pour le protocole SMTP, il existe beaucoup de possibilités comme : Exim, Sendmail, Qmail ou Postfix.<br>

- Exim est un service devenu populaire grâce au système d'ACL (Access Control List) permettant la limitation d'accès à différents points de réseaux définis. Cela permet d'éviter toute sorte d'attaque de piratage à l'intérieur même d'un réseau. Il intègre une bibliothèque PCRE ("Perl Compatible Regular Expression : expressions régulières compatibles avec le langage Perl") qui est devenue populaire dans d'autres systèmes grâce à Perl qui est un language très puissant.<br>

- SendMail est un service qui a été critiqué comme lent, complexe et difficile à maintenir mais il a été très populaire (près de 12%) en 2007. A l'heure actuelle il se place 3ème derrière Exim et Postfix. Ici, nous cherchons à mettre en place un système facile et peu exigeant dans la maintenance.<br>

- Qmail est un service qui est simple d'utilisation et sécurisé. Les versions présentes sont les versions 1.03 (proviendrais de 1998) et 1.06 (2007). Cela rend le choix plus simple de par le fait que l'état actuel du programme n'est peut-être plus sûr. Leur site internet est très simpliste et relate une dernière date de 2005.<br>

- Postfix est un service qui est donné sous licence libre d'IBM. Il est le système de mail par défaut de plusieurs systèmes d'exploitation comme Mac OS X, Linux ou encore AIX (IBM). C'est un MTA (Mail Transfer Agent : logiciel pour serveur de transmission de courriers électroniques). Il est très sécurisé  grâce à son accès difficile au "root" (administateur) du serveur pour les hackeurs. Il propose un logiciel visuel de "boîte mail", PostixAdmin.

## Justifications
<h3>1) IMAP et POP3</h3>
Nous utiliserons le protocole IMAP dans le cadre de ce projet car nous avons besoin de pouvoir accéder aux mails depuis l'intérieur du réseau et en-dehors. Cela empêche l'utilisation de POP3. Le port d'IMAP est sécurisé sur le port 993.<br>

Ensuite, nous avons avons choisi Dovecot pour sa popularité et sa gratuité. Sa sécurité a été créé pour être sécurisé et comprend plusieurs protocoles dont SSL, ce qui permet une meilleure fiabilité générale. Son site internet donne, aussi, plus envie de travailler avec et dans sa documentation.<br>

<h3>2) SMTP</h3>
Pour le protocole SMTP, nous avons choisi le service Postfix car il est l'outil intégré à Dovecot et est utilisé dans beaucoup de systèmes d'exploitations. Son utilisation dans les systèmes connu, comme Linux, le rend plus fiable pour notre utilisation et permet une plus grande confiance grâce à sa réputation.

<h3>3) MUA (Mail User Agent)</h3>
Postfix possède un MUA : PostfixAdmin. L'utilisation de son MTA permet une facilité d'installation et de configuration sur le serveur.

## Etapes de réalisations
Il y a plusieurs étapes à réaliser pour que le service mail soit accepté :
- [ ] Installer Postfix pour envoyer les mails
- [ ] Installer Dovecot pour recevoir les mails
- [ ] Configurer Postfix
- [ ] Configurer Dovecot
- [ ] Créer les mails de références de l'entreprise (contact et b2b)
- [ ] Créer les mails pour les différents employés
- [ ] Le mail est accessible depuis l'intérieur du réseau
- [ ] Le mail est accessible depuis l'extérieur du réseau

## Sources
https://support.mozilla.org/fr/kb/differences-imap-pop3#:~:text=IMAP%20et%20POP3%20sont%20des,sont%20conserv%C3%A9s%20sur%20le%20serveur.&text=POP3%20%3A%20les%20nouveaux%20messages%20entrants,de%20r%C3%A9ception)%20sur%20le%20serveur, consulté le 17/03/2021

https://fr.wikipedia.org/wiki/Liste_de_serveurs_de_mail, consulté le 17/03/2021

https://fr.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol, consulté le 17/03/2021

https://stackshare.io/stackups/courier-mail-server-vs-dovecot, consulté le 18/03/2021

https://fr.wikipedia.org/wiki/Exim, consulté le 18/03/2021

https://fr.wikipedia.org/wiki/Sendmail, consulté le 18/03/2021

http://www.qmail.org/, consulté le 18/03/2021

https://fr.wikipedia.org/wiki/Qmail, consulté le 18/03/2021

http://www.postfix.org/start.html, consulté le 18/03/2021

https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/, consulté le 22/03/2021

https://www.dovecot.org/, consulté le 28/03/2021

https://www.hostinger.fr/tutoriels/mail-pop3-smtp-imap, consulté le 28/03/2021

http://linuxconsultant.info/tutorials/linux-mail-server-software.html#:~:text=Postfix%20is%20possibly%20the%20fastest,for%20instance%20Sendmail%20or%20Exim; consulté le 29/03/2021

https://mondedie.fr/d/5750-tuto-installer-un-serveur-de-mail-avec-postfix-dovecot-et-rainloop, consulté le 23/04/2021