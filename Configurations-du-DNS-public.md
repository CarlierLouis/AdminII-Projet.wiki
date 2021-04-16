## Installation
Premièrement nous installons une image docker ayant Bind installé dessus. Nous avons pris en premier choix (qui pourrait changer) une image provenant de sameersbn/bind.

Construction de l'image docker :<br>
`docker build -t sameersbn/bind github.com/sameersbn/docker-bind`<br>

Ensuite nous lançons le conteneur lié à cette image : <br>

```
docker run \
        --name=bind9 \
        --restart=always \
        --publish 53:53/udp \
        --publish 53:53/tcp \
        --publish 127.0.0.1:953:953/tcp \
        --volume /etc/bind \
        --volume /var/cache/bind \
        --volume /var/lib/bind \
        --volume /var/log \
        internetsystemsconsortium/bind9:9.11
```
<br>

## Configuration
Lancer le serveur : `named -c /etc/bind/named.conf -g`