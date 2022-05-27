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
* DB :   
    Voir [Analyse web](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_Web)
# Solution choisie :   
* DNS :   
    La solution choisie est, comme indiqué dans la partie [Analyse DNS](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_DNS), **Bind9**.   
* Web serveur :    
    Comme indiqué dans la partie [Analyse web](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_Web), on utilisera **Apache** comme serveur web.    
* DB :  
    Afin de rester cohérent avec le choix fait dans la partie [Analyse web](https://github.com/Rachiid007/sysAdminProject/wiki/Analyse_Web), on utilisera **MySQL** comme base de données.    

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