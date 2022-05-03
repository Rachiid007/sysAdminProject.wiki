# Organisation des configurations

## Arborescence SOA externe
```
/DNS
 ├── named.conf
 ├── db.m1-5.ephec-ti.be   
 └── Dockerfile  
```
### Détails : 
* named.conf
```
options {
    directory "/etc/bind";

    //Ecoute sur le port 53 en IPv4
    listen-on port 53 { any; };
    //Refus d'écoute en IPv6
    listen-on-v6 { none; };

    allow-query { any; };

    allow-transfer {
        none;
    };

    pid-file "/var/run/named/named.pid";

    //N'est pas le résolveur donc refus de la récursion
    allow-recursion { none; };
    recursion no;
};

//zone du SOA publique
zone "m1-5.ephec-ti.be" {
    type master;
    file "/etc/bind/zones/m1-5.ephec-ti.be";
};
```
Le fichier **`named.conf`** contient la configuration du service DNS. Il commence par les options de configuration générales du DNS. Et il termine par les informations de la zone du SOA publique.      
### Explication des options :
`listen-on-v6 { none; }` On ne travaille qu'en ipv4 donc l'ipv6 est désactivé.     
`allow-query { any; }`   Les hôtes ayant la possibilité de réaliser une requête ne sont pas encore précisés donc on utilise l'option "any".         
`allow-transfer { none; }` Désactivé afin qu'aucun autre serveur ne puisse accéder aux fichiers de zone.    
`allow-recursion { none; };     
    recursion no;`        Désactivé car ce n'est pas le résolveur.        
* db.m1-5.ephec-ti.be
```
$ORIGIN m1-5.ephec-ti.be.
$TTL 604800
@       IN      SOA     ns.m1-5.ephec-ti.be. root.m1-5.ephec-ti.be. (
                        2           ; Serial
                        604800      ; Refresh
                        86400       ; Retry
                        2419200     ; Expire
                        604800 )    ; Negative Cache TTL

; name server => RR de type NS
@       IN      NS      ns.m1-5.ephec-ti.be.

; name servers => RR de type A
@       IN      A       176.96.231.207
ns      IN      A       176.96.231.207

; service WEB
www     IN      A       176.96.231.209
b2b     IN      A       176.96.231.209

; Mail
mail    IN      A       176.96.231.209
smtp    IN      CNAME   mail
imap    IN      CNAME   mail
```
**`db.m1-5.ephec-ti.be`** est le fichier de zone qui contient tous les enregistrements pour chaque domaine de la zone. Il permet donc d'indiquer au serveur DNS ce qu'il doit faire.   

# CRUD      

Afin de réaliser une quelconque modification, il suffit d'aller ajouter/éditer/supprimer des lignes de code dans les fichiers démontrés précédemment.   
Exemples :   
-Si on souhaite ajouter une zone, on doit aller dans le fichier **`named.conf`** et ajouter la zone à la fin du fichier. Exemple :     
```
zone "exemple.ephec-ti.be" {
    type master;
    file "/etc/bind/zones/exemple.ephec-ti.be";
};
```            

-Si on souhaite ajouter une "RR", on doit aller dans le fichier **`db.m1-5.ephec-ti.be`** et ajouter la "RR". Par exemple, l'ajout d'un site web "exemple" se ferait en ajoutant une ligne dans la section `web` du fichier `db.m1-5.ephec-ti.be` :       

```
; service WEB
www     IN      A       176.96.231.209
b2b     IN      A       176.96.231.209
exemple IN      A       176.96.231.209
``` 
Si on souhaite appliquer les modifications, on peut le faire en redémarrant le docker avec les commandes suivantes :   
```
docker stop <nom du conteneur>
docker start <nom du conteneur>
```     
Pour mettre à jour "BIND9", il faut aller chercher les mises à jour disponibles en ligne avec la commande `apt-get update && sudo apt-get upgrade` et puis installer les nouveaux packages avec la commande `apt-get install bind9 bind9-doc dnsutils`.
# Troubleshooting      

On peut reconstruire l'image en utilisant la commande `docker build -t soa_ext .`.    
On peut relancer les services avec la commande `sudo docker run -d --name=SOA_extern --restart=always --publish 53:53/udp --publish 53:53/tcp soa_ext`.    

On peut voir les logs avec la commande `docker logs soa_ext`.     
Dans l'invite de commandes du vps, on peut faire des tests avec les commandes `named-checkconf` et `named-checkzone m1-5.ephec-ti.be db.m1-5.ephec-ti.be` en étant dans le répertoire '/etc/bind/zones'. Cela permet de savoir si le fichier de zone est bien écrit.     
Il y a également la commande `dig m1-5.ephec-ti.be` en étant dans le répertoire '/etc/bind'. Cela permet de faire une requête à un résolveur DNS afin de vérifier qu'on obtient bien une réponse.    

On peut également utiliser la commande `dig m1-5.ephec-ti.be` sur un invite de commande distant afin de vérifier que l'accès distant est possible.     
On peut aussi utilisé la commande `nslookup` qui a de nombreuses options intéressantes que je ne vais pas citer car elles sont déjà répertoriées sur un site¹.
# Erreurs fréquentes     
* Lorsqu'on essaye d'utiliser un port déjà utiliser par un container.     
* Une mauvaise configuration des fichiers de zone peuvent provoquer des erreurs. Le problème vient souvent d'erreurs de syntaxe comme par exemple l'oubli d'un ".".     

### Sources :  
https://www.cloudflare.com/fr-fr/learning/dns/dns-records         
¹https://www.tecmint.com/8-linux-nslookup-commands-to-troubleshoot-dns-domain-name-server/#:~:text=nslookup%20is%20a%20command%2Dline,a%20built%2Din%20nslookup%20feature.           
