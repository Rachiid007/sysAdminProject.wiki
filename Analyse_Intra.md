En cours
-----------------------
# Besoins techniques :    
D'après le cahier des charges, on peut déduire qu'il faudra mettre en place les éléments suivants.      
* Serveur SOA interne
* Serveur résolveur
* Adressage IP adéquat
* Gestion des identités des employés au niveau des services internes
* Un cloud
* Si possible, un contrôle de trafic web généré par les employés
* Si possible, un site web interne

# Solutions possibles :    
* DNS :   
    Voir [Analyse DNS](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_DNS)             
Comme dit dans l'analyse DNS, il y a plusieurs choix possible, à savoir Bind, PwerDNS, MicrosoftDNS, Unbound,...
* Web serveur :    
    Voir [Analyse web](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_Web)           
Comme dit dans l'analyse  Web, les 2 plus connus sont Nginx et Apache.
* DB :   
    Il y a plusieurs solutions possibles. On peut notamment citer SQLite, MySQL, PostgreSQL, MariaDB,...
* Cloud :       
   On a le choix entre des technologies telles que ownCloud, Nextcloud, FileCloud,...

# Solution choisie :   
* DNS :   
    La solution choisie est la même que celle citée dans la partie [Analyse DNS](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_DNS), **Bind**.      
Bien que ce qui est nécessaire pour les services internes ne soit pas exactement pareil que la partie DNS citée au-dessus. En effet, Bind répond aussi au besoin propre aux services internes, c'est à dire la possibilité de créer  un résolveur en plus d'un SOA. Cela permet aussi d'être logique avec les choix faits précédemment et de ne pas perdre du temps en choisissant une autre technologie qu'on ne maitrise pas. 
* Web serveur :    
    Comme indiqué dans la partie [Analyse web](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_Web), on utilisera **Apache** comme serveur web.     
Il n'y a pas de besoin propre aux services internes qui nécessiterait de changer de technologie donc on continue d'utiliser Apache pour être logique avec les choix faits précédemment et de ne pas perdre du temps en choisissant une autre technologie qu'on ne maitrise pas.
* DB :  
    Afin de rester cohérent avec le choix fait dans la partie [Analyse web](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_Web), on utilisera **MySQL** comme base de données.    
Mais il y a aussi d'autres raisons, comme le fait que cette DB est assez conséquente pour être utilisée avec un service cloud, est très performant, permet de gérer les droits des utilisateurs, permet de n'autoriser que certaines IP et à une bonne flexibilité.
* Cloud :
On choisit la technologie **Nextcloud** pour le cloud. On choisit celle-ci car elle dispose d'une image docker avec une bonne documentation, est totalement open-source, permet une gestion des utilisateurs et permet la création de filtres d'accès sur les fichiers(c'est à dire que seuls certains utilisateurs ou groupes ou adresses IP peuvent accéder à un fichier).

# Eléments/étapes de configuration à implémenter :       

### DNS Resolveur
 (-Créer un dockerfile)         
 -Configurer le fichier named.conf     
 
### SOA Interne
 (-Créer un dockerfile)         
 -Configurer le fichier named.conf     
 -Créer un fichier de zone     
 -Créer un fichier de zone inverse    

### MySQL
(-Créer un dockerfile)         
 -Installer MySQL     
 -Créer des utilisateurs 
### Web
(-Créer un dockerfile)          
 -Configurer Apache adéquatement 
### Cloud
(-Créer un dockerfile)       
-Configurer les utilisateurs et leurs droits

# Schéma du réseau de l'entreprise :
![image](https://user-images.githubusercontent.com/56149268/163598753-e5bf2cb0-c0cf-48a9-89ac-a6d82104d835.png)

## Résumé du plan d'adressage IP:   

### Zone DMZ {172.16.1.0}
| Zone                   | IP Address  |
|------------------------|-------------|
| Web                    | 172.16.1.3  |
| SOA Externe            | 172.16.1.2  |
| Mail                   | 172.16.1.6  |
| VoIP                   | 172.16.1.5  |

### Zone Interne {172.16.0.0}
| Zone              | IP Address  |
|-------------------|-------------|
| Base de donnée    | 172.16.0.5  |
| SOA Interne       | 172.16.0.3  |
| Résolveur         | 172.16.0.2  |
| WEB               | 172.16.0.4  |

### Entreprise 
| Zone          | IP Address  |
|---------------|-------------|
| Atelier       | 192.168.2.0 |
| Direction     | 192.168.0.0 |
| Administratif | 192.168.1.0 |

# Sources 
https://www.fivetran.com/blog/postgresql-vs-mysql#:~:text=PostgreSQL%20is%20an%20object%2Drelational,%2C%20ACID%2Dcompliant%20storage%20engine.
https://www.guru99.com/mariadb-vs-mysql.html#10
https://www.filecloud.com/owncloud-vs-nextcloud-why-filecloud-is-a-better-alternative/
https://hub.docker.com/_/nextcloud
https://docs.nextcloud.com/server/latest/admin_manual/