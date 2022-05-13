# Documentation Prototype

## Guide de maintenance :
Ce guide est là pour vous aidez à vous repérer si c'est la 1er fois.

1. Cloner le repo :
```
git clone https://github.com/Rachiid007/sysAdminProject
```
2. Installer Putty sur votre machine et connecter vous à vôtre VPS.

![image](https://user-images.githubusercontent.com/91373823/168287579-23d0fab8-9031-49e5-9149-b58fbaea4515.png)

Puis, un Terminal s'ouvrira et vous demandera votre identifiant et votre mot de passe.

![image](https://user-images.githubusercontent.com/91373823/168288080-5192917c-e580-479e-8e73-138d3eb765f6.png)

Pour simplifier ce processus, nous utiliserons des clés SSH privées/publiques pour les futures connexions.

3. Connectez-vous à l'aide de SSH pour les prochaines fois.

3.1. Déplacez-vous dans le dossier `.ssh`
```
cd .ssh
```

3.2. Générer une clé :
```
ssh-keygen
```

3.3. ⚠️ Placez la clé publique dans `authorized_keys`, car ce fichier contiendra toutes les clés publiques.
```
cat id_rsa.pub >> authorized_keys
```

3.4. Allez-y sur votre Windows et crée un fichier par exemple `id_rsa` ⚠️ pas d'extension à la fin ! Et inserez dedans votre clé privé.
Ouvrez un Terminal depuis où se trouve le fichier `id_rsa` et tapez la commande `ssh -i id_rsa <USER>@<IP-VPS>`.

4. Installer [Docker et docker-compose sur le VPS](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

### Commandes Docker utile :

### images

1. Créer une image 
```shell
docker build -t NOM_IMAGE .
```

2. Supprimer une image 
```shell
docker rmi NOM_IMAGE
```

### Containers

1. Démarrer un container
```shell
docker start NOM_CONTAINER
```

2. Arrêter un container
```shell
docker stop NOM_CONTAINER
```

3. Supprimer un container
```shell
docker rm NOM_CONTAINER
```

4. Afficher les logs
```shell
docker logs NOM_CONTAINER
```

5. Executer une commande dans un container qui tourne :

```shell
docker exec -ti NOM_ID /bin/bash
```

Donner un tag à l'image avant de l'envoyer sur le repo :

-   `docker tag [image-name] rachiid007/admin_project:[image-name]`
-   `docker push rachiid007/admin_project:[image-name]`

Reset Docker sur Ubuntu: Attention, tous les containers, images, volumes et network seront supprimés !

```shell
sudo docker system prune -a
```

6. Firewall
UFW, ou Uncomplicated Firewall, est une interface de gestion de pare-feu simplifiée qui masque la complexité des technologies de filtrage de paquets de niveau inférieur telles que iptables et nftables.

Uncomplicated Firewall est pré-installé sous Ubuntu (donc sur nos VPS), mais en cas de besoin, vous devrez simplement installer le paquet ufw.
```
sudo apt-get install ufw
```

L'outil UFW n'est pas activé par défaut, il vous faut donc avoir les droits administrateur en ligne de commande.

Vérifier le statut actuel (actif ou inactif) :
```
sudo ufw status
```

Activer UFW : ( c'est à dire appliquer les règles définies)
```
sudo ufw enable
```

Désactiver UFW : (c'est à dire ne plus appliquer les règles définies)
```
sudo ufw disable
```

Gestion des règles par défaut :

Lorsque UFW est activé, par défaut le trafic entrant est refusé et le trafic sortant est autorisé. C'est en général le réglage à privilégier, cependant vous pouvez tout de même modifier ces règles.

En ce qui nous concerne, puisque nous avons des services, nous devons autoriser le trafic entrant mais pas n'importe lequel, c'est à nous de bien réfléchir à ce qu'on doit laisser passer ou non.

Autoriser le trafic entrant suivant les règles par défaut :
```
sudo ufw default allow
```

Refuser le trafic entrant suivant les règles par défaut :
```
sudo ufw default deny
```

Autoriser le trafic sortant suivant les règles par défaut :
```
sudo ufw default allow outgoing
```

Refuser le trafic sortant suivant les règles par défaut :
```
sudo ufw default deny outgoing
```

* Ajouter/supprimer des règles

Autoriser une connexion entrante :
```
sudo ufw allow [règle]
```

Refuser une connexion entrante :
```
sudo ufw deny [règle]
```

<hr>

## Guide de déploiement :
- DNS :
Placez-vous dans le dossier `DMZ/DNS` et executer la commande : `sudo docker run -d --name=SOA_EXT --restart=always -p 53:53/udp -p 53:53/tcp soa_ext`.

- Web :
Placez-vous dans le dossier `DMZ/Web` et executer la commande : `docker-compose up -d`

- Mail : 

- VoIP : Placez-vous dans le dossier `DMZ/VoIP` et executer la commande : `docker-compose up -d`

- Intranet : 

Une fois que le container est créé, il est possible de se rendre à l'intérieur de celui-ci
```
docker exec -ti NOM_CONTAINER /bin/bash
```


## Troubleshooting

- Une fois exécuté, il est possible de voir quel conteneur est créé, ainsi que son état.
```shell
docker ps -a
````

- Vous pouvez également voir les diverses images disponibles.
```shell
docker images
````

- Vous pouvez aussi voir les logs des différents conteneurs.
```shell
docker logs CONTAINER_ID
````


## Erreurs fréquentes
Plusieurs erreurs peuvent apparaitre lors de la création / du lancement des différents services. Voici une liste non-exhaustive :


* Il se peut que le container n'arrive pas à se créer lorsque nous exécutons le ```docker-compose```.

    Cela peut être dû à plusieurs choses ; l'erreur est généralement suffisement détaillée dans l'invite de commande, je vous conseille donc de lire les détails de celle-ci et adapter vos codes en conséquence. Pour se faire, executer simplement la commande sans le `-d`.

* Il se peut que le container ne se lance pas, et affiche ```exited``` lorsque l'on fait ```docker ps -a```.

    Cela signifie que les commandes (se trouvant dans le docker-compose ou dans le Dockerfile) ou que les fichiers copiés à l'intérieur du container ne s'exécutent pas comme prévu - font crash le container. Pour débuguer chaque service, je vous renvoie vers leur documentation au niveau du Troubleshooting ; [[DNS|https://github.com/Rachiid007/sysAdminProject/wiki/Documentation_DNS]], 
 [[Web|https://github.com/Rachiid007/sysAdminProject/wiki/Documentation_Web]], 
[[Intranet|https://github.com/Rachiid007/sysAdminProject/wiki/Documentation_Intra]], 
[[Mail|https://github.com/Rachiid007/sysAdminProject/wiki/Documentation_Mail]], 
[[VoIP|https://github.com/Rachiid007/sysAdminProject/wiki/Documentation_VoIP]].