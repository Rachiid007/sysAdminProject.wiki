# Configuration du DNS en IPv6

## Docker
Tout d'abord, vous devez configurer Docker de sorte qu'il puisse comprendre IPv6 car par défaut, il utilise seulement IPv4.

1. Créé un fichier `daemon.json` dans le répertoire `/etc/docker/` en mode privilégié.
```
sudo nano /etc/docker/daemon.json
```

2. Ensuite, définissez la clé `ipv6` sur `true` et la clé `fixed-cidr-v6` sur votre sous-réseau IPv6.
```
{
  "ipv6": true,
  "fixed-cidr-v6": "2001:db8:1::/64"
}
```
Enregistrez le fichier.

Enfin, rechargez le fichier de configuration Docker.
```
systemctl reload docker
```

## Bind
### 1. Ecouter en IPv6

Dans le fichier `named.conf` changer la valeur de la directive `listen-on-v6 { none; };` en `any` pour qu'il puissent écouter à la fois en IPv4 et en IPv6.

### 2. Ajouter le R.R. AAAA

Ajouter l'adresse IPv6 dans le fichier de zone.
Dans le fichier `db.m1-5.ephec-ti.be` ajouter la ligne :

`ns	IN	AAAA		<adressse_IPv6>`

N'oubliez pas d'incrémenter la valeur du sérial pour signaler au service bind qu'il y a eu une modification dans le fichier de zone.

### 3. Redémarrer le service

```
service named relaod
```
 et 
```
service named restart
```