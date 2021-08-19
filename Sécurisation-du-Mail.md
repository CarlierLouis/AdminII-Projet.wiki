## Liste des risques des serveurs mail
Les risques compromettant la bonne utilisation ou les accès à certains services sont nombreux. Les services mail n'y échappent pas et c'est pourquoi il existe des moyens permettant la diminution, voir la suppression, des risques.
<br>

Voici une liste de risques existants dans les services mail : 
- <b>Le phishing</b> (ou l’hameçonnage en français) est une technique utilisée par des fraudeurs pour obtenir des renseignements personnels dans le but de perpétrer une usurpation d'identité. La technique consiste à faire croire à la victime qu'elle s'adresse à un tiers de confiance (banque, administration, etc..) afin de lui soutirer des renseignements personnels : mot de passe, numéro de carte de crédit, numéro ou photocopie de la carte d'identité, date de naissance, etc. En effet, le plus souvent, une copie exacte d'un site internet est réalisée dans l'optique de faire croire à la victime qu'elle se trouve sur le site internet officiel où elle pensait se connecter. (<a href="https://fr.wikipedia.org/wiki/Hame%C3%A7onnage">1</a>)
- <b>Le spam</b> électronique, également appelé courrier indésirable ou pourriel, désigne une communication électronique non sollicitée à des fins publicitaires, commerciales ou malveillantes. Il fonctionne en utilisant une grande quantité de mail envoyés afin de bloquer la boîte mail ou simplement se faire remarquer. (<a href="https://www.cybermalveillance.gouv.fr/tous-nos-contenus/fiches-reflexes/spam-electronique">2</a>)
- Le non-chiffrement des mails envoyés ou reçus. Par défaut, les mails sont envoyés et reçus de manière lisible sur le réseau. Cela veut dire que tout le monde peu accéder au contenu sans difficulté et avec les outils adéquats. Cela pose un sérieux problème de sécurité surtout dans le cadre d'une entreprise.
- Les mots de passe faciles. Souvent nous inscrivons des mots de passes liés à notre quotidien (animal, prénom, age,...) et ceux-ci sont facilement retrouvable si le hacker cherche dans les informations de la victime qu'elle publie en ligne.
- <b>Le spoofing</b> (usurpation d'identité en français) est un type d'attaque via laquelle l'adresse du champ d'un e-mail est falsifiée. Un message de spoofing semble provenir de l'organisation ou du domaine usurpé. (<a href="https://support.google.com/a/answer/2466580?hl=fr">3</a>)

## Solutions pour contrer les risques
Voici une liste des mesures à mettre en place afin de contrer les risques présents dans le service mail : 
- <b>DKIM</b> (DomainKeys Identified Mail) est une norme d'authentification fiable du nom de domaine de l'expéditeur d'un courrier électronique. Elle constitue une protection efficace contre le <b>spam</b> et le <b>phishing</b>. Ce système fonctionne grâce à une signature qui permet de vérifier l'authenticité du domaine expéditeur et garantit l'intégrité du message.(<a href="https://fr.wikipedia.org/wiki/DomainKeys_Identified_Mail">4</a>)
- <b>DMARC</b> (Domain-based Message Authentication, Reporting, and Conformance) est une méthode d'authentification de messagerie standard. DMARC permet aux administrateurs de messagerie d'empêcher les pirates informatiques d'usurper l'identité de leur organisation et de leur domaine (<b>spoofing</b>). (<a href="https://support.google.com/a/answer/2466580?hl=fr">5</a>)
- <b>SPF</b> (Sender Policy Framework) est un système de validation par courrier électronique pour empêcher les spammeurs d’envoyer des messages au nom de votre domaine. Avec le SPF, une organisation peut publier des serveurs de messagerie autorisés. Avec les informations liées au DMARC, il donne au récepteur (ou aux systèmes récepteurs) des informations sur la fiabilité de l’origine d’un email. (<a href="https://www.dmarcanalyzer.com/fr/spf-4/">6</a>)
- Afin de rendre les mots de passe plus difficile à trouver pour les hackers, il faut : 
    - qu'il soit composé de majuscules, minuscules, chiffres et de caractères spéciaux
    - choisir une base de mot de passe la moins logique possible (ex: Ax54fqf4)
    - qu'il soit long (plus de 8 caractères)
- Pour chiffrer les échanges mails, il faut utiliser des protocoles sécurisé d'imap et smtp. Par défaut les ports utilisés sont 25 (stmp) et 143 (imap). Dans une utilisation sécurisée nous devrions utiliser les ports 465 (smtp SSL) et 993 (imap SSL/TLS ou IMAPS). Ce sont les chiffrements SSL et TLS qui permettent les échanges cryptés.
## Contre-mesures mises en place dans la configuration du service mail
Nous avons installé certaines solutions de contre-mesures afin de sécuriser le serveur mail. Nous le sécurisons avec DKIM, SPF, DMARC, Spamassassin (anti-spam), SSL et TLS. Toutes ces solutions nous sont utiles dans le cryptage des informations, les signatures électroniques, la vérification des bonnes informations et la protection contre les spams.

## SPF
![Preuve de fonctionnement SPF](https://cdn.discordapp.com/attachments/806879253579694134/877570928995868723/MX_SPF.PNG)

## DKIM
![Preuve de fonctionnement DKIM](https://cdn.discordapp.com/attachments/806879253579694134/877570926764507226/MX_DKIM.PNG)

## DMARC
![Preuve de fonctionnement DMARC](https://cdn.discordapp.com/attachments/806879253579694134/877572033783955486/MX_DMARC.PNG)