Comme vous pouvez le voir sur la [page d'accueil](https://github.com/Rachiid007/sysAdminProject), les services sont séparés et clairement identifiables.     

Les [commits](https://github.com/Rachiid007/sysAdminProject/commits/main) sont identifiés à l'aide de messages.     
Des [branches](https://github.com/Rachiid007/sysAdminProject/network) sont créées si nécessaire.               

La page d'accueil du [wiki](https://github.com/Rachiid007/sysAdminProject/wiki) contient des informations générales, ainsi qu'une table des matières sur la droite qui permet la navigation vers tous les services. Chaque service est bien divisé en quatre parties : "Analyse", "Configuration", "Documentation" et "Sécurisation".        

**Méthode de développement** : 
Chacun travaille sur son vps et déploie lorsque le résultat est correct. A la fin du projet, on répartira les services sur les VPS de la maniére indiqué dans l'analyse.               
L'outil **Docker** a été utilisé pour tous les services. Chacun service est réalisé avec un _Dockerfile_ et lorsqu'il y a plus d'un Dockerfile, on utilise _Docker-compose_ afin de pouvoir démarrer les différents dockerfile du service en une fois.      
### Schéma          
![repartion en zone](https://github.com/Rachiid007/sysAdminProject/blob/main/images/physique.png)                 
      
### Démarrage 
Tous les services se lancent avec les "commandes docker". Lorsqu'on souhaite démarrer un service, il faut aller sur le VPS contenant ce service et exécuter la commande `docker start <nom du conteneur>`. Cela concerne les services qui se lancent avec un 'Dockerfile'. Dans le cas où le service se lance avec un 'docker-compose.yml', il faut aller sur le VPS contenant ce service et dans le dossier contenant le fichier 'docker-compose.yml' et puis exécuter la commande `docker-compose up`.         