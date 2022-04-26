# Conventions et bonnes pratiques pour le repository

# Etat de fonctionnement
Toutes les fonctionnalités ont été configurées sur base de l'[Analyse DNS Public](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_DNS#el%C3%A9ments-de-configuration).

### Voici les fonctionnalités qui fonctionnent :

* Création d'un Dockerfile
     + Donner la version d'Ubuntu
     + Installer bind9
     + Copier les fichiers utilisés par bind9 dans le répertoire
     + Lancer le service bind9

* Installation de bind9
     + `RUN apt-get update`
     + `RUN apt-get install -y bind9`
     + `RUN apt-get install -y bind9utils`
* Modification du fichier named.conf
     + `dnssec-validation auto;`
     + `auth-nxdomain no;`
     + `allow-query {any; };`
     + `allow-recursion {none; };`
     + `listen-on {any; };`
     + `listen-on-v6 { any; };`
     + `recursion no;`
* Création du fichier db.m1-5.ephec-ti.be
     + Ajout du NS `ns	IN	A	176.96.231.207`
     + Ajout du serveur mail `mail	IN	A	176.96.231.207`
     + Ajout du serveur web `wwww	IN	A	176.96.231.207`
* Modification du fichier named.conf
     + Ajout de la zone `zone "m1-5.ephec-ti.be`
* Implémentation sur le VPS
     + Sur la machine locale
          - `docker build -t soa_ext .`
          - `docker tag soa_ext rachiid007/admin_project:soa_ext`

          - Push l'image sur DockerHub
          - `docker push rachiid007/admin_project:soa_ext`

     + Sur le VPS
          - `docker pull rachiid007/admin_project:soa_ext`
          - `sudo docker run -d --name=SOA_extern --restart=always --publish 53:53/udp --publish 53:53/tcp soa_ext`

* IPV6
     + Ajout des resources record AAAA dans le fichier db.m1-5.ephec-ti.be

# Organisation des fichiers
 Les fichiers de configurations se trouvent dans le répertoire `/etc/bind`.

- Fichier `named.conf` contient la configuration générale du service bind9 et l'enregistrement de la zone m1-5.ephec-ti.be.
- Fichier `db.m1-5.ephec-ti.be` contient les RR de la zone m1-5.ephec-ti.be.
- Fichier `named.conf` permet d'include les fichiers ci-dessus.


# Checklist de validation

- Ouvrir un terminal sur le VPS responsable du service DNS.
- Tapez `docker container ls -all` afin de voir si le container est `running`.
   + Si le status est `exited`, il faut démarrer le container avec `docker start`. En cas de problèmes tapez `docker logs` et vérifiez les logs. 
- Si le container est `running` tapez `docker ps` et vérifiez que la commande `/usr/bin/named -g` soit en status `up` et écoute sur le port 53 de TCP et UDP.
   + Si ce n'est pas le cas, assurez vous d'avoir correctement configurer le service, le dockerfile et d'avoir tapez la commande `docker run -tdp 53:53/udp -v config:/etc/bind <image>` lors de la création du container.
- Ouvrir un terminal sur une autre machine.
- Installer dig avec `apt-get install dnsutils`.
- Tapez `dig @176.96.231.207 -t SOA m1-5.ephec-ti.be` afin de vérifier le SOA et regardez si le champ `ANSWER` est à 1 dans la réponse.
- Répétez l'opération pour le NS avec  `dig @176.96.231.207 -t NS m1-5.ephec-ti.be`.
- Répétez l'opération pour le serveur web avec `dig @176.96.231.207  www.m1-5.ephec-ti.be`. Pour les serveurs b2b et intranet, le champ `ANSWER` doit être à 2 car il s'agit de CNAME de www lorsque l'on tape `dig @176.96.231.207  intranet.m1-5.ephec-ti.be` et `dig @176.96.231.207  b2b.m1-5.ephec-ti.be`.
- Testez le serveur mail avec `dig @176.96.231.207 -t MX m1-5.ephec-ti.be`.
- Finalement testez le VOIP avec `dig @176.96.231.207  SRV _sip._udp.m1-5.ephec-ti.be`.
- Si l'un des dig ne fonctionne pas, regardez les logs du container docker et corrigez les erreurs.