# Analyse du service Web Public

Responsable : _Rachiid_

Statut de l'étape : Validé

Un serveur HTTP permet à un site Web de communiquer avec un navigateur grâce au protocole HTTP(S) et à ses extensions...<br>Apache est probablement le serveur HTTP le plus populaire. C'est donc lui qui met à disposition la plupart des sites Web du WWW.

Il est généralement utilisé avec d'autres logiciels, ce qui permet l'interprétation de code et l'accès à des bases de données. L'exemple le plus fréquent est celui du serveur LAMP (Linux Apache MySQL PHP).

## Mode de fonctionnement
A son lancement, Apache charge les fichiers de configuration et attend les requêtes sur les interfaces réseau. On dit qu'il écoute (listen en anglais) certains ports.

Quand vous utilisez un navigateur web, cliquez sur un lien ou saisissez une URL directement dans la barre d'adresse, vous faites une demande :
1. Le navigateur résout le nom de domaine (il obtient l'adresse IP du serveur).
2. Il envoie une requête HTTP avec la méthode GET à l'IP du serveur sur le port 80 (ou HTTPS sur le port 443) pour lui demander de retourner un contenu particulier.
3. Le serveur HTTP reçoit la requête, et en fonction de divers paramètres (URL appelée, configuration du serveur, etc.), va chercher un contenu dans un fichier ou lance un script qui va générer un contenu.
4. Le serveur renvoie ce contenu à l'IP du navigateur.
5. Le navigateur traite le contenu et le met à la disposition de l'utilisateur (en l'affichant à l'écran, par exemple).<br>

C'est ainsi que fonctionne le serveur web.

## Besoins techniques

L'objectif de ce service est de fournir 3 sites web, chacun avec différents contraintes :

### Site interne (ERP)
* PHP
* MySQL
* Seulement disponible depuis le réseau local

### Site vitrine
* Statique (HTML/CSS)
* Public
* url : www.woodytoys.be

### Site vente (B2B)
* PHP
* MySQL
* url : b2b.woodytoys.be

## Identification et comparaison des solutions possibles


Au minimum 2 services devront être mis en place : un serveur web et une base de données.
Pas de comparatif nécessaire car l’entreprise a déjà une base de données MySQL que nous nous contenterons de transférer sur les nouveaux serveurs.

### Serveur Web

Il existe un grand nombre de serveur web sur le marché, nous en avons comparé 2 parmi les plus connus :




||Points forts|Points faibles|
|---|:-:|:-:|
|Nginx|gratuit et open-source<br>faible utilisation des ressource système (RAM/CPU)<br>facilement configurable<br>rapide et évolutif<br>cache et load-balancing<br>gestion des requêtes sur base d’événements<br>bonne documentation|nécessite des modules supplémentaire pour certaines fonctionnalités plus complexe|
|Apache|gratuit et open-source<br>très puissant<br>facilement configurable même pour des configuration complexe<br>très bonne documentation|gestion des requêtes sur base de processus : 1 thread par requête.<br>grosse utilisation des ressources système|

## Choix et justification d'une solution

**Serveur web => Apache**

* Nous avons opté pour le serveur web apache pour plusieurs raisons,

* Notamment le fait qu’il soit l'un des plus utilisé dans le monde. [source](https://w3techs.com/technologies/overview/web_server)

* Aussi le fait que nous sommes plus “à l’aise” avec celui-ci dû au cours de service réseau Q1, où on avait un labo de type GNS3 avec pour mission de configurer un serveur apache.


## Schéma du réseau WoodyToys

![shema logique](https://raw.githubusercontent.com/Rachiid007/Projet_Admin_2/main/images/logique.png)


## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

Ex : 

* Créer Dockerfile avec l'image de Php et Apache.
* Configurer les fichiers de config.
* Créer un Dockerfile pour la BDD MySQL.
* Configurer la BDD.
* Créer un docker-compose pour orchester les conteneurs.