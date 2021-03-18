## Besoin techniques
Le service mail fournit une adresse mail à chacun des employé sous la forme de nom.prenom@woodytoys.be. Deux adresses sont les références pour l'entreprise :<br>
- contact@woodytoys.be qui est l'adresse du secrétariat<br>
- b2b@woodytoys.be est l'adresse pour les commerciaux<br>

Les employés peuvent avoir accès à leurs mail via un client mail dans l'entreprise comme en-dehors<br>

Il faut implémenter une adresse contact@wt1-1.ephec-ti.be.<br>

Pour le serveur lui-même, il doit intégrer 2 protocoles : IMAP/POP3 et SMTP (IMAP stocke un mail sur le serveur, POP3 récupère les nouveaux mails reçus et SMTP transfère les mails entre les serveurs distants).

## Choix et justifications

Pour les protocoles IMAP et POP3, il existe beaucoup de possibilités différentes mais il existe certains service mail qui reprennent plusieurs des protocoles en un. En voici deux : Dovecot et Courier Mail Server.<br>
- Dovecot est un serveur IMAP et POP3. Il est très réputé pour son service IMAP qui est utilisé à plus de 57% dans le mon (plus de 3 millions de machines). Il offre plusieurs méthodes d'identification comme par exemple NTLM de chez Microsoft, ce qui le rend plus fiable. Il est simple d'utilisation, peut être vite mis en place et utilise peu de capacité de mémoire. <br>
- Courier Mail Server est un serveur qui offre les protocoles IMAP, POP3, ESMTP et SMAP (Simple Mail Access Protocol). Il est moins utilisé car son utilisation est plus simple : "It is best known for its IMAP server component.".<br>

Nous avons donc choisi Dovecot pour les deux protocoles.<br>

Pour le protocole SMTP, nous avons choisi le service Postfix car il est l'outil intégré à Dovecot. Mais il existe d'autres possibilités comme : 

## Sources
https://support.mozilla.org/fr/kb/differences-imap-pop3#:~:text=IMAP%20et%20POP3%20sont%20des,sont%20conserv%C3%A9s%20sur%20le%20serveur.&text=POP3%20%3A%20les%20nouveaux%20messages%20entrants,de%20r%C3%A9ception)%20sur%20le%20serveur, consulté le 17/03/2021

https://fr.wikipedia.org/wiki/Liste_de_serveurs_de_mail, consulté le 17/03/2021

https://fr.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol, consulté le 17/03/2021

https://stackshare.io/stackups/courier-mail-server-vs-dovecot, consulté le 18/03/2021



 