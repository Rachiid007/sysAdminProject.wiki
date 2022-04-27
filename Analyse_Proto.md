Responsable : Simon Kinet

Statut de l'étape : Validé

## Répartitions en “Zones” :
Afin de rendre le schéma plus logique et visible, nous avons décidé de répartir en “zone”.

![repartion en zone](https://github.com/Rachiid007/sysAdminProject/blob/main/images/CdC_image-avec_Zones.png)

### Plan d’adressage :

|Emplacement|Zone|IP|
|:-:|:-:|:-:|
|Secrétariat <br> Direction|Direction|192.168.0.0 /24|
|Comptabilité <br> Commerciaux|Administratif|192.168.1.0 /24|
|Hangar <br> Atelier de production|Atelier|192.168.2.0 /24|
|Serveurs|Intranet & DMZ|172.16.0.0 /24 <br> 172.16.1.0 /24|

## Schéma réseau Woodytoys :
On peut voir ci qu'il y a 3 grandes zones, la zone DMZ qui est exposé à internet. Il y a la zone Intranet qui est réservée aux employés et n'est pas exposé à internet. Pour terminé la zone LAN qui rassemble les différentes sous-zones tel que : 
- Atelier
- Administratif
- Direction 


![repartion en zone](https://github.com/Rachiid007/sysAdminProject/blob/main/images/logique.png)

## Schéma physique :
Pour ce qu'il y est du schéma physique nous avons répartis les différents services sur 3 VPS, 2 sont exposés à internet et le dernier est réservé à la partie interne.
  
![repartion en zone](https://github.com/Rachiid007/sysAdminProject/blob/main/images/physique.png)

## Transportable : 
L'objectif à terme c'est que chaque service pourra être transportable via docker hub ainsi que le projet en général.