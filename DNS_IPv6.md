# Configuration du DNS en IPv6
1. Ecouter en IPv6

Dans le fichier `named.conf` changer la valeur de la directive `listen-on-v6 { none; };` en `any` pour qu'il puissent écouter à la fois en IPv4 et en IPv6.

2. Ajouter le R.R. AAAA

Ajouter l'adresse IPv6 dans le fichier de zone.
Dans le fichier `db.m1-5.ephec-ti.be` ajouter la ligne :

`ns	IN	AAAA		<adressse_IPv6>`

N'oubliez pas d'incrémenter la valeur du sérial pour signaler au service bind qu'il y a eu une modification dans le fichier de zone.

3. Redémarrer le service

`service named relaod` et `service named restart`