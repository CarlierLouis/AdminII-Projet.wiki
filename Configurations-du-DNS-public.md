## Organisation
J'ai décidé de regrouper tous les fichiers du DNS dans le même dossier afin de pouvoir copier les fichiers de configurations directement dans l'image créé grâce au "Dockerfile". Cela facilite la recherche du fichier.

Pour la configuration du DNS, j'ai l'ai écrit dans le fichier "named.conf" qui regroupe les options ainsi que la zone du DNS faisant référence directement au fichier de zone "l1-1.ephec-ti.be". La raison pour laquelle je n'ai pas séparé dans différents fichiers la configuration est qu'elle se trouve être assez petite et donc j'ai jugé que ce n'était pas nécessaire d'implémenter quatre fichiers au lieu de deux. Le fichier de zone "l1-1.ephec-ti.be" regroupe les liaisons au nom de domaine du groupe.

## Etat du DNS
Le DNS externe est configuré pour être connecté à tous les appareils d'internet.

Si nous testons sur les différentes parties du projet nous avons : 

- [x] Le sous réseau l1-1.ephec-ti.be est accessible
- [x] Les sites publiques (www et b2b) sont accessibles
- [x] Le service mail est accessible
- [x] Le service de VoIP est accessible