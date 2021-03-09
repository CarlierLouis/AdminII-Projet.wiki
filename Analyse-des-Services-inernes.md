## Demande
Le client possède 7 locaux avec différents services. Ils sont : 
- Le hangar
- L'atelier de production
- Les commerciaux
- Deux locaux pour la comptabilité
- Le secrétariat
- La direction

Les services internes du projet sont donc une configuration du DNS, des adresses IP (temporaire pour la configuration des services) des utilisateurs internes au bâtiment afin l'utilisation et la connectivité en interne comme en externe du réseau. Il faut choisir une IP privée aux différents services afin de les reconnaître. Le DNS doit être composé d'un résolveur et d'un soa.

Une VoIP est requise afin de gérer des appels internes aux bâtiment. Différents services ont accès à un téléphone fixe reliant ces autres services. Tous les services, sauf celui des commerciaux, ont accès à ces téléphones.

Un site web (ERP) doit être accessible uniquement en local afin de gérer les demandes des différents services.

## Possibilités
