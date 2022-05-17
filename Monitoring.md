# Monitoring

Nous avons utilisé le script [check_connectivity](https://github.com/Rachiid007/check_IP_connectivity) de [@Rachiid007](https://github.com/Rachiid007). Nous le remercions pour l'excellence de son travail. 😝

1. Faites un clone de celui-ci.

2. Modifiez le fichier `serveurs.txt` et ajoutez les services que vous souhaitez vérifier.
```
ns.m1-5.ephec-ti.be
www.m1-5.ephec-ti.be
b2b.m1-5.ephec-ti.be
smtp.m1-5.ephec-ti.be
sip.m1-5.ephec-ti.be
```

3. Lancer le script.
```
python main.py servers.txt
```

## [UptimeRobot](https://uptimerobot.com/)
Ce site permet une surveillance avancée, imaginons que nous voulons exécuter nos tests tous les x temps et avoir un résumé sur elle.
Il y en a beaucoup d'autres, mais celui-ci est reconnu pour son efficacité et c'est gratuit ce qui convient à nos besoins.