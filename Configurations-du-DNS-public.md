## Installation
Premièrement nous installons une image docker ayant Bind installé dessus. Nous avons pris en premier choix (qui pourrait changer) une image provenant de sameersbn/bind.

Construction de l'image docker :<br>
`docker build -t sameersbn/bind github.com/sameersbn/docker-bind`<br>
Ensuite nous lançons le conteneur lié à cette image : <br>
`docker run --name bind -d --restart=always \ <br>
  --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp \ <br>
  --volume /srv/docker/bind:/data \ <br>
  sameersbn/bind` <br>