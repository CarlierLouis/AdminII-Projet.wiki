## Installation
/*Premièrement nous installons une image docker ayant Bind installé dessus.

Le Dockerfile du DNS publique :<br>

```

```

Nous lançons le conteneur lié à l'image de bind9 <br>

```
docker run \
        --name=bind9 \
        --restart=always \
        --publish 3000:3000/udp \
        --publish 3000:3000/tcp \
        --publish 127.0.0.1:953:953/tcp \
        --volume /etc/bind \
        --volume /var/cache/bind \
        --volume /var/lib/bind \
        --volume /var/log \
        internetsystemsconsortium/bind9:9.11
```
<br>

## Configuration


Pour lancer le serveur : `named -c /etc/bind/named.conf -g` */