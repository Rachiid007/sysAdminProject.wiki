# Documentation Web Public

Responsable : _Rachiid_

Statut de l'étape : en cours d'évaluation

### C'est quoi un VirtualHost ?
Le principe des Serveurs Virtuels consiste à faire fonctionner un ou plusieurs serveurs Web (comme www.company1.example.com et www.company2.example.com) sur une même machine. Les serveurs virtuels peuvent être soit "par-IP" où une adresse IP est attribuée pour chaque serveur Web, soit "par-nom" où plusieurs noms de domaine se côtoient sur des mêmes adresses IP. L'utilisateur final ne perçoit pas qu'en réalité c'est le même serveur physique.

## Fichier de configuration
Il faut configurer les VirtualHosts, car nous avons 2 sites : le site vitrine et le b2b.
Pour ce faire, nous avons créé 2 fichiers avec une configuration pour chaque site.<br>
* vitrine : www.conf<br>
* b2b : b2b.conf

Le Serveur Virtuel du site vitrine :
```
<VirtualHost *:80>
   ServerAdmin s.kinet@students.ephec.be
   ServerName www.m1-5.ephec-ti.be
   DocumentRoot /var/www/

    <Directory />
        Options FollowSymLinks
        AllowOverride all 
    </Directory>

    <Directory /var/www/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all 
        Order allow,deny
        allow from all
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

<br>
Le Serveur Virtuel du site b2b :

```
<VirtualHost *:80>
	ServerAdmin s.kinet@students.ephec.be
    ServerName b2b.m1-5.ephec-ti.be
	DocumentRoot /var/www/b2b/

    <Directory />
        Options FollowSymLinks
        AllowOverride all 
    </Directory>

    <Directory /var/www/b2b/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all 
        Order allow,deny
        allow from all
    </Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

| Commande | Description |
|----------|-------------|
| ServerAdmin | L'administrateur de ce serveur |
| ServerName | Le nom de domaine |
| DocumentRoot | La racine du site, c'est là où tous les fichier concernant le site pointe. |
| Options FollowSymLinks<br>AllowOverride all | avoir un lien symbolique dans votre racine Web pointant vers un autre fichier/répertoire. |
| AllowOverride all | L'administrateur de ce serveur |
| ErrorLog & CustomLog | Autoriser .htaccessles fichiers à remplacer tous les paramètres de configuration définis dansapache2.conf |
| Order allow,deny | Par défaut, l'accès à un répertoire est interdit. |
| allow from all | Autoriser les connexions depuis n'importe quel réseau. |
| ErrorLog &CustomLog | Affichage des Logs |


# Base de donées
#### dossier "init_db"
Ce dossier contient initialement un fichier db.sql. 
Ce fichier contient toutes les commandes SQL afin d'initialiser la base de données avec : 
* un nouvel utilisateur 
* un schéma (database)
* une table 
* des données 

C'est dans ce fichier que les configurations initiales du schéma de la base de données __doivent__ être faites ! 

### procédure d'installation 
> __prérequis :__ le dossier contenant le fichier docker-compose.yml ainsi que tous les dossier de configuration des différents services devant être installé sur la machine, doit être présent sur la dite machine. 

1. Naviguer en ligne de commande jusqu'au dossier parent du fichier docker-compose.yml .
2. Lancer la commande suivante :
    ```bash
    docker-compose up -d 
    ```
3. Vérifier que tous les services ont été créés et qu'ils tournent :
   ```bash
   docker ps -a 
   ```


## Maintenance

Si vous devez manuellement créer des tables ou ajouter des données dans une table deux possibilités s'offrent a vous : 

#### 1. Importer et exécuter un fichier SQL ( _méthode conseillée_ )

Créer localement un fichier sql contenant toutes les commandes que vous voulez exécuter sur la base de données et placer le dans le dossier "sql" se trouvant de le dossier de configuration de la Db. 
Example: mes_commandes.sql
```sql
use woodytoys_db;

create table XXX (
  id integer not null,
  other char(10)
);

insert into toys (toyName,toyPrice) 
values  ('Black Horse',124.00),
        ('Flute',19.99),
        'Train wagon',80.52);
```

Ensuite vous pouvez l'exécuter sur votre db :
```bash
# Ouvrir un terminal interactif (IT)dans le conteneur docker de la DB
docker exec -it mysql-db bash

# Se connecter a mysql
root@xxx> mysql -u woody_admin -p
root@xxx Enter password:> admin

# Exécuter le script:
mysql> source /data/mes_commandes.sql
```

> note: les fichiers que vous placér dans le dossier "sql" sont automatiquement copier dans le répertoire "/data" du conteneur docker de la db. (et inversément) 

#### 2. Manuellement écrire les commandes SQL dans le CLI (Command Line interface) de la base de données 
Voici un exemple sur base de nos configs actuels :

```bash
# Ouvrir un terminal interactif (IT)dans le conteneur docker de la DB
docker exec -it mysql-db bash

# Se connecter a mysql
root@xxx> mysql -u woody_admin -p
root@xxx Enter password:> admin

## Exécuter vos commandes sql :

# indiquer la db sur laquelle exécuter les futures commandes 
mysql> use woodytoys_db;

# création d'une table :
mysql> create table XXX (
        -> id integer not null,
        -> other char(10)
        -> );

# ajout de données dans une table :
mysql> insert into toys (toyName,toyPrice) values
        -> ('Black Horse',124.00),
        -> ('Flute',19.99),
        -> ('Train wagon',80.52);

## Commandes utiles:
mysql> show databases;
mysql> show tables;
mysql> select * from mysql.user;
```

## Validation

Il existe deux simple manières de vérifier le bon fonctionnement de la base de données :

__1. Depuis une machine faisant partie de l'intranet :__

Connectez vous en ssh sur un des VPS (auth nécessaire!) et exécutez la commande suivante : 
```bash
curl erp.intranet.m1-5.ephec-ti.be
```
Si le code html ne comporte pas d'erreur, la liaison avec la base de données s'est bien passée. (celle-ci fonctionne donc bien) 
   
__2. Depuis l'extérieur en étant revendeurs b2b :__

En tant que revendeur b2b, visitez b2b.m1-5.ephec-ti.be.
Si aucune erreur ne s'affiche, la liaison avec la base de données s'est bien passée. (celle-ci fonctionne donc bien)


:warning: En cas d'erreur référez-vous à la section "troubleshooting"

## Troubleshooting

### A. Le conteneur n'a pas été créé. 
Une erreur s'est probablement produite durant la création de l'image. Relancer l'installation à l'aide de la commande suivante :
```bash
docker-compose up # notez l'absence du paramètre -d !
```
Ceci vous permettra d'obtenir les logs de création des images et du lancement des services.
Il ne reste plus qu'à les analyser afin d'identifier le problème. 

### B. Le conteneur à été créé mais celui-ci ne veut pas démarrer (exit instantanément).
La cause de ce problème est généralement une erreur de configuration du service. Dans le cas présent, il ce peut qu'il y ai une erreur dans le fichier d'initialisation de la db. (Db/db.sql) Vous pouvez essayer d'isoler le problème en lançant la commande suivant qui démarrera le service en foreground. 
```bash
docker-compose up # notez l'absence du paramètre -d !
```

### C. Le site web n'affiche pas les éléments de la base de données. 
Il existe 2 problèmes potentiel :

__1. La base de donné ne fonctionne pas__
```bash
# Connectez-vous en ssh sur le VPS de Simon
ssh vps-simon@176.96.231.207

# Vérifiez que le conteneur mysql_db est up&running:
docker ps -a

# Si ce n'est pas le cas démarrez-le.
docker start mysql_db

# Si celui-ci ne veut pas démarrer, référez vous au point B de cet article. 
```

__2. Les données de connexions dans la page php du site ne sont pas bonne.__

Ouvrez le fichier .php de la page en question et vérifiez que les données de connexion sont cohérentes avec celles utilisées lors de la création de la base de données. 
Voici un exemple de données de connexion :
```php
$db = mysqli_connect('176.96.231.207:5000','woody_admin','admin','woodytoys_db')
                  // ( 
                  //  ip:port du serveur sur lequel tourne la Db,
                  //  utilisateur avec min. droits de lecture,  
                  //  mot de passe lié à l'utilisateur,
                  //  nom du schéma utilisé (base de données)
                  // )
```
### Web externe (zone DMZ)
Rien de plus simple, il suffit d'aller dans son navigateur préféré, et d'entrer les URL.
