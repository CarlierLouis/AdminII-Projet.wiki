# Sécurisation du mail
## Liste des risques des serveurs mail
Les risques compromettant la bonne utilisation ou les accès à certains services sont nombreux. Les services mail n'y échappent pas et c'est pourquoi il existe des moyens permettant la diminution, voir la suppression, des risques.
<br>

Voici une liste de risques existant dans les services mail : 
- <b>Le phishing</b> (ou l’hameçonnage en français) est une technique utilisée par des fraudeurs pour obtenir des renseignements personnels dans le but de perpétrer une usurpation d'identité. La technique consiste à faire croire à la victime qu'elle s'adresse à un tiers de confiance (banque, administration, etc..) afin de lui soutirer des renseignements personnels : mot de passe, numéro de carte de crédit, numéro ou photocopie de la carte d'identité, date de naissance, etc. En effet, le plus souvent, une copie exacte d'un site internet est réalisée dans l'optique de faire croire à la victime qu'elle se trouve sur le site internet officiel où elle pensait se connecter. (<a href="https://fr.wikipedia.org/wiki/Hame%C3%A7onnage">1</a>)
- <b>Le spam</b> électronique, également appelé courrier indésirable ou pourriel, désigne une communication électronique non sollicitée à des fins publicitaires, commerciales ou malveillantes. Il fonctionne en utilisant une grande quantité de mail envoyés afin de bloquer la boîte mail ou simplement se faire remarquer. (<a href="https://www.cybermalveillance.gouv.fr/tous-nos-contenus/fiches-reflexes/spam-electronique">2</a>)
- Le non-chiffrement des mails envoyés ou reçus. Par défaut, les mails sont envoyés et reçus de manière lisible sur le réseau. Cela veut dire que tout le monde peu accéder au contenu sans difficulté et avec les outils adéquats. Cela pose un sérieux problème de sécurité surtout dans le cadre d'une entreprise.

## Solutions pour contrer les risques
Voici une liste des mesures à mettre en place afin de contrer les risques présents dans le service mail : 
- <b>DKIM</b> (DomainKeys Identified Mail) est une norme d'authentification fiable du nom de domaine de l'expéditeur d'un courrier électronique. Elle constitue une protection efficace contre le spam et le phishing. Ce système fonctionne grâce à une signature qui permet de vérifier l'authenticité du domaine expéditeur et garantit l'intégrité du message.(<a href="https://fr.wikipedia.org/wiki/DomainKeys_Identified_Mail">3</a>)

## Contre-mesures mises en place dans la configuration du service mail
Nous avons installé certaines solutions de contre-mesures afin de sécuriser le serveur mail. 