# Organisation des fichiers de configuration
Les fichiers de configurations du service mail sont organisé d'une manière simple : les fichiers concernant l'installation de Postfix sont dans le dossier Postfix_Config et ceux de Dovecot dans le dossier Dovecot_Config.

Les fichiers Postfix possèdent deux éléments principaux. Le fichier main.cf reprend l'ensemble de la configuration du service et le master.cf, la configuration des processus utilisés (smtp, stmps).

Les fichiers Dovecot sont répartis dans plus de fichiers différents afin de ne pas se perdre dans l'ensemble. Quatre d'entre eux nous intéresse : 
- 10-master.conf est le fichier de configuration générale
- 10-auth.conf est le fichier de configuration des authentifications faites au service
- 10-mail.conf est le fichier de configuration des boîtes mail
- 10-ssl.conf est le fichier de configuration de la sécurité