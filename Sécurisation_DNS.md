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
Configuration maître DNSSEC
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
for key in `ls Kexample.com*.key`
do
echo "\$INCLUDE $key">> example.com.zone
done
```
Signez la zone avec la dnssec-signzonecommande.

```
dnssec-signzone -3 blabla -A -N INCREMENT -o m1-5.ephec-ti.be -t db.m1-5.ephec-ti.be
```




## Identification des risques résiduels (non-couverts par des contre-mesures)

## Sources
https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml <br>
https://www.it-connect.fr/chapitres/dns-et-securite-quels-sont-les-risques/ <br>
https://www.futura-sciences.com/tech/definitions/informatique-cache-poisoning-2103/ <br>
https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2 <br>

