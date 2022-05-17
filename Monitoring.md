# Monitoring

Nous avons utilisé le script de [@Rachiid007](https://github.com/Rachiid007) qui est disponible sur [son GitHub](https://github.com/Rachiid007/check_IP_connectivity).

1. Faites un clone de celui-ci.

2. Modifiez le fichier `serveurs.txt` et ajoutez les services que vous souhaitez vérifier.
```
ns.m1-5.ephec-ti.be
www.m1-5.ephec-ti.be
b2b.m1-5.ephec-ti.be
```

3. Lancer le script.
```
python serveurs.txt
```