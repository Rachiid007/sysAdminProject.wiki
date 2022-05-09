# Configuration DNS

## Organisation des fichiers

- `Dockerfile` : l'image Docker.

Les fichiers de configurations se trouvent dans le répertoire `/etc/bind/`.
- `named.conf` : la configuration générale du service bind9 et l'enregistrement de la zone m1-5.ephec-ti.be.
- `db.m1-5.ephec-ti.be` : le fichier de zone _m1-5.ephec-ti.be_.

Tout d'abord, nous devons envoyer le Glue Record à l'un des enseignants responsables du domaine ephec-ti.be afin que nous puissions gérer le sous-domaine m1-5.

```
m1-5          IN       NS          ns.m1-5.ephec-ti.be
ns.m1-5       IN       A           176.96.231.207
```

**Dockerfile**
```
FROM ubuntu:latest

# Mettre à niveaux, installation de bind9 et d'outils supplémentaires au débugging
RUN apt update && apt full-upgrade -y && apt install bind9 bind9utils dnsutils net-tools nano -y

#Copie du fichier de config + fichier de zone
COPY named.conf /etc/bind/
COPY db.m1-5.ephec-ti.be /etc/bind/zones/db.m1-5.ephec-ti.be

# Exposition des ports de l'image sur le port 53 tcp et udp
EXPOSE 53/udp
EXPOSE 53/tcp
EXPOSE 953/tcp

# Commande réalisé au démarage du conteneur
CMD ["named", "-c", "/etc/bind/named.conf", "-g"]
```
<br>

**named.conf**
```
options {
    directory "/etc/bind";

    version "SECRET"; # ne pas avoir de détail sur le Serveur !

    # Active le DNSsec
    dnssec-enable yes;
    dnssec-validation yes;

    # Ecoute sur le port 53 en IPv4
    listen-on port 53 { any; };

    # Refus d'écoute en IPv6
    listen-on-v6 { none; };

    allow-query { any; };

    # Aucun autre serveur ne peut accéder aux fichiers de zone.
    allow-transfer { none; };

    pid-file "/var/run/named/named.pid";

    # N'est pas le résolveur donc refus de la récursion
    allow-recursion { none; };
    recursion no;
};

# zone du SOA publique
zone "m1-5.ephec-ti.be" {
    type master;
    file "/etc/bind/zones/db.m1-5.ephec-ti.be";
};
```
<br>

**db.m1-5.ephec-ti.be**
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

; VoIP
_sip._udp	SRV     0       0       5060        sip
_sip._tcp 	SRV     0       0       5060        sip
sip 		IN	    A	    176.96.231.207
```

* Créer l'image Docker et la lancer :
```shell
docker build -t soa_ext .
sudo docker run -d --name=SOA_EXT --restart=always -p 53:53/udp -p 53:53/tcp soa_ext
```

* Vérifier que le fichier de zone et de configuration respecte la syntaxe :
```
named-checkzone m1-5.ephec-ti.be /var/lib/bind/db.m1-5.ephec-ti.be
named-checkconf /etc/bind/named.conf
```

Configurer la [clé RNDC](https://tecadmin.net/configure-rndc-for-bind9/).

## Checklist de validation

`nslookup m1-5.ephec-ti.be`

`dig @176.96.231.207 -t NS m1-5.ephec-ti.be`