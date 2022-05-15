# Docker

Dans le cadre du projet, nous avons utilisé Docker car il est imposé, il est moins lourd qu'une machine virtuelle et les différentes configurations sont facilement transportables.
Le container virtualise uniquement l'environnement d'exécution, tel que le processeur, la mémoire vive ou le système de fichiers. Il ne virtualise pas l'ensemble de la machine, notamment un nouvel OS comme pour une VM, c'est ce qui fait son succès.

On utilise des images quand on a juste besoin de lancer un seul service comme `DNS` et `VoIP`. Par conséquent, il faut `build` l'image et la `run`.

Tant dis que pour les services `Web`, `Mail` et `Intranet` nous avons eu recours à des `dockers-compose` car les conteneurs doivent interagir entre eux.


Compose est un outil permettant de définir et d'exécuter des applications Docker multi-conteneurs. Avec Compose, vous utilisez un fichier YAML pour configurer les services de votre application. Ensuite, avec une seule commande, vous créez et démarrez tous les services de votre configuration.


### Dockerfiles
Les Dockerfiles sont des fichiers qui permettent de construire une image Docker adaptée à nos besoins, étape par étape.

Voiçi un example du `Dockerfile DNS Public` :
```
FROM ubuntu:20.04

RUN apt-get update && apt-get full-upgrade -y \
    apt-get install bind9 bind9utils dnsutils net-tools nano -y

ENV TZ=Europe/Brussels
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

COPY named.conf /etc/bind/named.conf
COPY db.m1-5.ephec-ti.be /etc/bind/zones/db.m1-5.ephec-ti.be

EXPOSE 53/udp
EXPOSE 53/tcp
EXPOSE 953/tcp

CMD ["named", "-c", "/etc/bind/named.conf", "-g"]
```

Construire l'image et lui donner un tag :
```
docker build -t <nom de l'image> .
```

lancer l'image
```
docker run <nom de l'image> -p53:53
```

| Instruction | Description | Commentaire |
|:-:|:-:|:-:|
|FROM|Définir l’image de base|Doit apparaître comme la première instruction ; une seule entrée par stade de build|
|ENV|Définit les variables d’environnement pour le build process et le container runtime||—|
|ARG|Déclare les paramètres de ligne de commande pour le build process|Peut apparaître avant l’instruction FROM|
|WORKDIR|Modifie le répertoire actuel|—|
|USER|Modifie le statut de membre de l’utilisateur et de groupe|—|
|COPY|Copie les fichiers et répertoires sur l’image|Crée une nouvelle couche|
|ADD|Copie les fichiers et répertoires sur l’image|Crée une nouvelle couche ; utilisation déconseillée|
|RUN|Exécute la commande dans l’image durant le build process | Crée une nouvelle couche|
|CMD|Définit les arguments par défaut pour le lancement du conteneur | Une seule entrée par stade de build|
|ENTRYPOINT|Définit la commande par défaut pour le lancement du conteneur | Une seule entrée par stade de build|
|EXPOSE|Définit les assignations de port pour le conteneur exécuté | Les ports doivent être exposés lors du lancement du conteneur|
|VOLUME|Inclut le répertoire dans l’image en tant que volume lors du lancement du conteneur dans le système hôte|—|