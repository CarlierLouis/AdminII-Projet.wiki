# Organisation
Pour la gestion des services relatifs au réseau interne, nous regroupons tous les fichiers dans un dossier "Services internes" qui est lui même diviser en plusieurs sous dossiers (SOA interne, résolveur, etc...).

# Etat d'avancement / de fonctionnement des services internes

Résolution DNS :<br>
- [ ] Un résolveur DNS est installé et configuré<br>
- [ ] La résolution DNS n'est pas accessible par des machines externes<br>

Zone DNS interne :<br>
- [ ] Un SOA interne est disponible<br>
- [ ] Les différents services internes sont référencés dans la zone interne<br>
- [ ] Une zone reverse est configurée<br>
- [ ] La zone interne n'est pas accessible de l'extérieur<br>

Intranet :<br>
- [ ] Le site internet fournis une page HTML simple<br>
- [ ] Il est accessible uniquement via le réseau interne<br>
- [ ] Le site est dynamique grâce à PHP et une base de donnée (MySQL) (Nous pouvons y ajouter des éléments)<br>

Postes utilisateurs :<br>
- [ ] Les postes utilisateurs sont sur des conteneurs docker<br>
- [ ] Les différents postes ont accès aux différents services internes et externes<br>
