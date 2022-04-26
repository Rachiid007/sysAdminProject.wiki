En cours    
# Partie DNS
* Création d'un Dockerfile
     + Donner la version d'Ubuntu
     + Installer bind9
     + Copier les fichiers utilisés par bind9 dans le répertoire
     + Lancer le service bind9

* Installation de bind9
     + `RUN apt-get update`
     + `RUN apt-get install -y bind9`
     + `RUN apt-get install -y bind9utils`
* Modification du fichier named.conf
     + `dnssec-validation auto;`
     + `auth-nxdomain no;`
     + `allow-query {any; };`
     + `(allow-recursion {none; };)`
     + `listen-on {any; };`
     + `listen-on-v6 { any; };`
     + `(recursion no;)`
* Création du fichier db.m1-5.ephec-ti.be
     + Ajout du NS `ns	IN	A	176.96.231.208`
     + Ajout du serveur web `wwww	IN	A	176.96.231.208`
* Modification du fichier named.conf
     + Ajout de la zone `zone "m1-5.ephec-ti.be`
* Implémentation sur le VPS
     + Sur la machine locale
          - `docker build -t file_name .`
            (exp : docker build -t soa_ext . )
          - `docker tag File_name directory`
              (exp : docker tag soa_ext rachiid007/admin_project:soa_ext)
          - Push l'image sur DockerHub
          - `docker push directory`
             (exp :docker push rachiid007/admin_project:soa_ext)
     + Sur le VPS
          - `docker pull directory`
             (exp :docker pull rachiid007/admin_project:soa_ext)
          - `sudo docker run -d --name=xxx --restart=always --publish 53:53/udp --publish 53:53/tcp file_name`
          (exp: sudo docker run -d --name=SOA_extern --restart=always --publish 53:53/udp --publish 53:53/tcp soa_ext )
* IPV6
     + Ajout des ressources record AAAA dans le fichier db.m1-5.ephec-ti.be

## Organisation des fichiers
 Les fichiers de configurations se trouvent dans le répertoire `/etc/bind`.

- Fichier `named.conf` contient la configuration générale du service bind9 et l'enregistrement de la zone m1-5.ephec-ti.be.
- Fichier `db.m1-5.ephec-ti.be` contient les RR de la zone m1-5.ephec-ti.be.
- Fichier `named.conf` permet d'inclure les fichiers ci-dessus.

# Partie Web
Créer un dossier "Web-interne" et dans celui-ci, créer un dossier "Web" et un dossier "Db".       
Dans le dossier "Web-interne", on place également le fichier "docker-compose.yml" :    
```
version: "3.3"

services:
    web:
        build:
            context: ./Web
            dockerfile: Dockerfile
        ports:
            - "80:80"
            - "443:443"
        volumes:
            - ./Web/erp/:/var/erp/
            - ./Web/sites-available/:/etc/apache2/sites-available/
            - ./Web/apache2.conf:/etc/apache2/apache2.conf
        container_name: web

    database:
        build:
            context: ./Db
            dockerfile: Dockerfile
        command: --default-authentication-plugin=mysql_native_password
        ports:
            - "5000:3306"
        volumes:
            - ./Db/sql/:/data/
        environment:
            MYSQL_ROOT_PASSWORD: admin
        container_name: mysql-db
```
### Dockerfile dans le dossier "Web"
### Création de la page web
(`mkdir /var/erp`           
`touch /var/erp/index.html`)         
"**index.html**" :      
### Création des fichiers de configuration pour Apache
`cd /etc/apache2/sites-available`           
`touch erp.conf`            
"**erp.conf**" :      
### Activation  
`cd /etc/apache2/sites-available`             
`a2ensite erp.conf`            
`service apache2 reload`        
## Dans le dossier "Db" 
Il y a un "Dockerfile" et un fichier "db.sql".
"Dockerfile" :     
"db.sql" :          