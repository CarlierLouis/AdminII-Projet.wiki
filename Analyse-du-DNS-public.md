Responsable : Louis Carlier<br><br>
Le shéma logique du réseau de l'entreprise se trouve dans la section de gestion du prototype.

# Besoins techniques
* Le client a besoin que différents postes de travail dans l'entreprise aient un accès à l'extérieur du réseau. Nous devons donc mettre en place un service de DNS externe qui répond aux requêtes Internet externes concernant les noms et adresses d’hôtes externes de la société.<br>
* Concevoir et mettre en place un sous-domaine du domaine ephec-ti.be. L'entreprise possède 2 sites Webs (un portail Web public présentant ses produits, et un site de vente en ligne réservé aux revendeurs).

# Identification et comparaison des solutions possibles

<h3>Quel DNS ?</h3>
1) BIND : Il remplit les deux rôles principaux de serveur DNS, agissant en tant que serveur de noms faisant autorité pour les domaines et agissant en tant que résolveur récursif dans le réseau.<br><br>
2) CoreDNS : Il est un serveur / redirecteur DNS, écrit en Go, qui enchaîne les plugins . Chaque plugin exécute une fonction (DNS).<br><br>
3) PowerDNS : est un serveur libre de nom de domaine sous licence GNU GPL. Il permet de gérer des noms de domaines dans une base de données PostgreSQL ou MySQL.<br><br>
4) OpenDNS : est un service gratuit de redirection DNS. Il se consulte via deux serveurs DNS récursifs accessibles sous des IP anycast. Le service permet les corrections automatiques des noms de domaines saisis par l'utilisateur ainsi qu'un service de blocage de certaines catégories de noms de domaines. <br>

<h3>Comparatif  des solutions envisagées: </h3>

| DNS | Serveur autoritaire | Résolveur récursif | Sécurisation | Documentation | OS supportés | Facilité de configuration |
| --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- |
| BIND | Oui | Oui |  | ++ | ++ | |
| CoreDNS | Non | Oui | | | | |
| PowerDNS | Non | Non | ++ | | | ++ |
| OpenDNS | Non | Oui | |  | | |

# Justification du choix effectué
<h3>BIND9 (dernière version de BIND)</h3>
Nous avons choisi d'utiliser ce serveur DNS car il est le plus utilisé sur internet (80% DNS monde), spécialement sur les systèmes de type UNIX.<br>
Il possède  en conséquent une communauté ainsi qu'une documentation importante, ce qui est utile pour notre travail et la configuration de nos services.<br>
De plus BIND est très flexible et peu être installé et utilisé sur de nombreux systèmes d'exploitation.<br>
Ce DNS est également très stable, peut être utilisé à la fois comme serveur faisant autorité et comme résolveur récursif.<br><br>
Malgré que sa configuration ne soit pas des plus simple, BIND permet donc d'effectuer toutes les demandes du client et c'est pour cela que nous l'avons choisi.
 
# Eléments de configuration
- [V] Création/configuration du conteneur Docker.<br>
- [ ] Installation et configuration de BIND9.<br>
- [ ] Configuration du SOA externe (avec BIND9).<br>
- [ ] Configuration du fichier de zone.<br>
- [ ] ("Bonus") Fonctionnement du DNS en IPv6.<br>