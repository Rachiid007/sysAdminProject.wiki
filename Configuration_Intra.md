En cours    
# Partie DNS
### Création d'un Dockerfile
Créer un fichier nommé "Dockerfile" et le compléter comme ceci :    
```
FROM ubuntu:latest

RUN apt update && apt full-upgrade -y && apt install bind9 bind9utils dnsutils net-tools nano -y

COPY named.conf /etc/bind/

COPY db.m1-5.ephec-ti.be /etc/bind/zones/db.m1-5.ephec-ti.be

EXPOSE 53/udp
EXPOSE 53/tcp
EXPOSE 953/tcp

CMD ["named", "-c", "/etc/bind/named.conf", "-g"]
```
Dans un invite de commande, au niveau du répertoire contenant le Dockerfile, exécuter ces commandes afin de construire l'image et de la mettre sur Docker Hub. (Il faut au préalable un invite de comande qui reconnait les commandes "docker" et un compte dockerhub) :            
`docker login`         
`docker build -t soa_int .`       
`docker tag soa_int dockermaispaslouvrier/admin:soa_int`                
`docker push dockermaispaslouvrier/admin:soa_int`       

### Sur le VPS
Installer bind9 :         
`(apt-get update)`            
`apt-get install bind9 `              
`apt-get install  bind9utils`          
    
Modifier le fichier "named.conf" qui est dans "/etc/bind" afin qu'il ressemble à ceci :          
```
options {
    directory "/etc/bind";

    version "SECRET";

    dnssec-enable yes;
    dnssec-validation yes;

    listen-on port 53 { any; };

    listen-on-v6 { none; };

    allow-query { any; };

    allow-transfer { none; };

  #  pid-file "/var/run/named/named.pid";

    allow-recursion { none; };
    recursion no;
};

zone "m1-5.ephec2-ti.be" {
    type master;
    file "/etc/bind/zones/db.m1-5.ephec-ti.be";
};
```
Créer le dossier "zones" dans le répertoire "/etc/bind" et dedans, créer le fichier "db.m1-5.ephec-ti.be" et le compléter comme ceci :        
```
$ORIGIN m1-5.ephec-ti.be.
$TTL 604800
@       IN      SO     ns.m1-5.ephec-ti.be. root.m1-5.ephec-ti.be. (
                        2           ; Serial
                        604800      ; Refresh
                        86400       ; Retry
                        2419200     ; Expire
                        604800 )    ; Negative Cache TTL

; name server => RR de type NS
@       IN      NS      ns.m1-5.ephec-ti.be.

; name servers => RR de type A
@       IN      A       176.96.231.208
ns      IN      A       176.96.231.208

; service WEB
www     IN      A       176.96.231.209
b2b     IN      A       176.96.231.209
erp     IN      A       176.96.231.208

; Mail
mail    IN      A       176.96.231.209
smtp    IN      CNAME   mail
imap    IN      CNAME   mail
```
Installer docker avec la commande `apt install docker.io`.        
Aller chercher l'image sur dockerhub avec la commande `docker pull dockermaispaslouvrier/admin:soa_int`.       
Lancer le containeur avec la commande `docker run -d --name=SOA_intern --restart=always soa_int`. `docker stop/start SOA_intern` pour l'arrêter et le démarrer.         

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