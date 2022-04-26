## Identification des risques

1. **Domain hijacking** : Si le registrar qui gère le nom de domaine, ou notre propre DNS vennaient à être compromis, l'attaquant pourrait rediriger nos utilisateurs et employés vers ses propres serveurs, et, par exemple, faire une copie de notre site pour recevoir les payements ou obtenir leurs identifiants.

2. **DNS Flooding** : Consiste à noyer le DNS avec des requêtes, pour l'empêcher de répondre aux vraies requêtes.

3. **Cache poisoning** : Consiste à fournir des réponses malicieux à une des différentes caches situées entre notre DNS et l'utilisateur, cette cache leur fera confiance et répétera leur contenu pendant le TTL. Et donc tous les utilisateurs faisant confiance à cette cache en seront impactés.

4. **Attaques NXDOMAIN** : Consiste à demander à un DNS récursif des noms de domaine inexistants, ces requêtes vont être mises en cache et donc avoir un impact sur les performances du DNS.

5. **Interception des requêtes** : Les requêtes DNS étant envoyées en clair sur le réseau, une attaque man in the middle peut les lire (et donc connaitre l'historique des requêtes) ou les modifier.
---

1. Le Domain hijacking se déroulant notamment sur le registrar il est nécessaire d'utiliser un registrar de confiance capable de fournir du 2FA et du support 24/7. En plus de ça il est évident d'avoir un mot de passe sûr.

2. Pour s'assurer de la légitimité des réponses DNS, le protocole DNSSEC signe les réponses et donc des requêtes fausses ou modifiées pourront être détectées.

3. Les attaques NXDOMAIN ne sont possibles que sur des resolver DNS récursifs, il ne suffit donc que de configurer le DNS externe comme autoritaire et ne permettre la récursion que aux utilisateurs de confiance (les employés sur le réseau interne).

4. En plus de signer les réponses avec DNSSEC, il serait intéressant de chiffrer le canal de transmission de ces requêtes. Pour cela deux options sont possibles:

DNS over TLS : Encapsule les données DNS via le protocole TLS, il a l'avantage d'être disponible par défaut sur Android 10+
DNS over HTTPS: Encapsule les données DNS via le protocole HTTPS, il a l'avantage d'être disponible sur la plupart des navigateurs.



## Contre-mesures contrant les risques identifiés et justifications

### DNSSEC   
**`DNSSEC`** permet de sécuriser l'authenticité de la réponse DNS. Lorsque le navigateur envoie une requête, celle-ci revient avec une clé d'authentification qui atteste que l'IP renvoyée est la bonne. L'utilisateur est alors assuré d'accéder au bon site lorsqu'il reçoit une IP validée par DNSSEC. Si un hacker tente de modifier la table contenue dans le serveur DNS protégé par DNSSEC, ce dernier refuse ses requêtes, l'information envoyée n'étant pas signée.  

**Configuration : plus d'info : [ref](https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/)**.

La première étape consiste à modifier le fichier de configuration **`named.conf`** afin d'activer le service DNSSEC. Pour ce faire il faut y ajouter les lignes suivantes dans ce même fichier.  
- _Source configuration named.conf : [ref](https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/)._

```
version "SECRET";
allow-transfer { none; };

dnssec-enable yes;
dnssec-validation auto;
```

La deuxième étape consiste à générer des clés **`KSK (Key Signing Key)`** et **`ZSK (Zone Signing Key)`** dans bind.  
 - _Source configuration keys : [ref](https://www.geeksforgeeks.org/dnssec-keygen-command-in-linux-with-examples/#:~:text=dnssec%2Dkeygen%20command%20is%20used,authentication%20for%20the%20DNS%20data.)._
```
dnssec-keygen -a RSASHA256 -b 2048 -f KSK m1-5.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 1024 m1-5.ephec-ti.be
```

Pour plus d'information concernant les clés KSK : [https://csrc.nist.gov/glossary/term/key_signing_key](https://csrc.nist.gov/glossary/term/key_signing_key) et les clés ZSK : [https://csrc.nist.gov/glossary/term/zone_signing_key](https://csrc.nist.gov/glossary/term/zone_signing_key).

La prochaine étape consiste à indiquer au fichier de zone quelles sont les clés publiques qui viennent tout juste d'être créées.  
Pour ce faire nous devons rajouter ces deux lignes de code à la fin de la configuration : 

```
$INCLUDE "m1-5.ephec-ti.be.ksk.key"
$INCLUDE "m1-5.ephec-ti.be.zsk.key"
```

La prochaine étape consiste à signer la zone : pour ce faire nous devons utiliser la commande **`dnssec-signzone`**.
- _Source configuration signature : [ref](https://www.bortzmeyer.org/4033.html)._

```
dnssec-signzone -o m1-5.ephec-ti.be -N INCREMENT -t -k m1-5.ephec-ti.be.ksk.key m1-5.ephec-ti.be m1-5.ephec-ti.be.zsk.key
```

La commande va générer un fichier signé du fichier de zone. Il faut donc le référer à la place de l'ancien dans le fichier de configuration bind :

```
vi named.conf.local
```

```
zone "m1-5.ephec-ti.be" IN {
   type master;
   file "m1-5.ephec-ti.be.signed";
}
```

Lorsque toutes ces modifications ont été effectuées, il suffit de redémarrer le container qui va redémarrer le service DNS. 
```
docker restart container
```

## Sources

- https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-20-fr
- https://www.afnic.fr/wp-media/uploads/2021/01/afnic-dnssec-howto-fr-v2.pdf
- https://www.skyminds.net/serveur-dedie-mettre-en-place-dnssec-pour-securiser-les-dns-du-domaine/
- https://www.it-connect.fr/chapitres/dns-et-securite-quels-sont-les-risques/
- https://ubuntu.com/server/docs/service-domain-name-service-dns
