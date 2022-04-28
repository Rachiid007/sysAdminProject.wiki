# Sécurisation du service DNS Public

## Identification des risques

De nombreuses attaques existent contre le service DNS :

Le **DNS spoofing** (appelé aussi usurpation DNS) consiste à récupérer le numéro d'identification d'une requête DNS soit à l'écoute du réseau soit à l'aide d'une vulnérabilité sur le serveur permettant la prédiction de ce numéro. Avec ce numéro, l'usurpateur donnera suite à la demande du client DNS en falsifiant la réponse. Par conséquent, le client utilisera l'adresse IP de l'attaquant.

Le **DNS cache poisonning** (ou empoisonnement du cache : consiste à faire croire à un serveur DNS qu'il reçoit une réponse valide à une requête quand elle est frauduleuse. Cette attaque va rediriger l'utilisateur vers un site frauduleux ou malveillant.

Les **attaques par déni de service** (aussi appelé Denial of Service et abrégé en DoS) : consiste à faire en sorte qu'une application informatique ne soit pas en mesure de répondre aux demandes de ses utilisateurs. Ce type d'attaque est extrêmement difficile à bloquer parce qu'il est souvent impossible de différencier une vraie requête d'une requête DDos.Cette attaque utilise très souvent une multitude de PC zombies contaminés par des portes dérobées exploitées à distance par un hacker et attaquant simultanément une seule cible.

Les **attaques par réflexion** : l'attaquant, au lieu de frapper directement la victime, dirige son trafic vers un hôte intermédiaire (pont ou réflecteur) et ce qui mène à la victime.



## Contre-mesures contrant les risques identifiés

## Choix des contre-mesures et justification.
### DNSSEC
Tout le monde sait  que le protocole DNS résout un nom de domaine en une adresse IP, mais comment connaître l'authenticité de l'adresse IP renvoyée ? Un attaquant pourrait usurper une réponse DNS ou empoisonner le cache DNS pour rediriger un utilisateur vers un site Web malveillant avec un nom de domaine légitime dans la barre d'adresse. Les extensions de sécurité DNS  (DNSSEC) sont des spécifications visant à maintenir l'intégrité des données des réponses DNS. DNSSEC utilise PKI (Public Key Infrastructure) pour signer tous les enregistrements de ressources DNS (A, MX, CNAME, etc.) dans la zone.

**Configuration maître DNSSEC**

Activez DNSSEC en ajoutant les directives de configuration suivantes à l'intérieur d'options{ }

`nano /etc/bind/named.conf`

```
dnssec-enable yes;
dnssec-validation yes;
dnssec-lookaside auto;
```

Accédez à l'emplacement du fichier de zone.

`cd /var/cache/bind/zones`

Créez une clé de signature de zone (ZSK) avec la commande suivante.

```
dnssec-keygen -a NSEC3RSASHA1 -b 2048 -n ZONE m1-5.ephec-ti.be
```

Créez une clé de signature de clé (KSK) avec la commande suivante.

```
dnssec-keygen -f KSK -a NSEC3RSASHA1 -b 4096 -n ZONE m1-5.ephec-ti.be
```

Le répertoire aura maintenant 4 clés - des paires privées/publiques de ZSK et KSK. Nous devons ajouter les clés publiques qui contiennent l' enregistrement DNSKEY au fichier de zone.

La boucle `for` suivante le fera.

```
for key in `ls Km1-5.ephec-ti.be*.key`
do
echo "\$INCLUDE $key">> m1-5.ephec-ti.be
done
```
Signez la zone avec la dnssec-signzonecommande.

```
dnssec-signzone -3 blabla -A -N INCREMENT -o m1-5.ephec-ti.be -t db.m1-5.ephec-ti.be
```


Une chaîne de 16 caractères doit être entrée, ici "blabla".

```
head -c 1000 /dev/random | sha1sum | cut -b 1-16
```

sort une chaîne aléatoire de 16 caractères qui sera utilisée.

Cela crée un nouveau fichier nommé m1-5.ephec-ti.be.zone.signed qui contient les enregistrements RRSIG pour chaque enregistrement DNS. Nous devons dire à BIND de charger cette zone "signée".

`nano /etc/bind/named.conf`

Modifiez l'option à l'intérieur de la section zone.

```
zone "m1-5.ephec-ti.be" IN {
    type master;
    file "/etc/bind/zones/m1-5.ephec-ti.be.zonz.signed";
    allow-update { none; };
};
```

Enregistrez ce fichier et rechargez la liaison

```
service bind9 reload
```

Vérifiez si l'enregistrement DNSKEY est utilisé digsur le même serveur.

```
dig DNSKEY example.com. @localhost +multiline
```

Vérifiez la présence d'enregistrements RRSIG, s'il sont présent BRAVO cela fonctionne.


## Identification des risques résiduels (non-couverts par des contre-mesures)

## Sources
https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml <br>
https://www.it-connect.fr/chapitres/dns-et-securite-quels-sont-les-risques/ <br>
https://www.futura-sciences.com/tech/definitions/informatique-cache-poisoning-2103/ <br>
https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2 <br>

