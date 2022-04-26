## Cahier des charges

Le client (WoodyToys) souhaite remplacer ses serveurs vieillissants et aimerait mettre en place une nouvelle infrastructure d’hébergement de leurs services informatiques.

### Service Web

L’entreprise utilise un outil ERP Web pour la gestion des contacts clients, les commandes, les stocks et l’organisation de la production. Cet outil doit uniquement être accessible sur le réseau interne.

Un portail Web présentant les produits de l’entreprise doit être disponible publiquement et un site de vente en ligne doit être accessible uniquement aux revendeurs b2b.

### Service Mail

L’entreprise doit avoir 3 types d’adresse mail :

1. Une adresse mail à chacun de ses employés
2. Une adresse mail de contact qui est automatiquement redirigée vers l’adresse mail de la secrétaire
3. Une adresse mail commerciale redirigée vers les commerciaux

Les employés doivent pouvoir consulter et envoyer leur courrier électronique à l’aide d’un client mail

classique et ce au sein de l’entreprise, en déplacement ou à domicile.


### Service VoIP

Des clients doivent pouvoir contacter l’entreprise en VoIP depuis Internet. Ces appels entrants doivent aboutir
sur le poste VoIP de la secrétaire.

Les communications inter-employés sont quant à eux identifié comme suit :

● Ouvriers : disposent de 2 postes de téléphone IP (atelier et hangar) afin de joindre les autres
départements interne.

● Secrétaire : dispose d’un softphone afin de joindre n'importe qui (y compris extérieur ?).

● Comptables : disposent de :

● Un numéro unique joignable depuis l’extérieur et redirigé vers le premier comptable
disponible.

● Un numéro par bureau (2) afin de joindre l’extérieur et tout le monde en interne.

● Commerciaux : disposent de :

● Un téléphone IP dans leur bureau afin de joindre tout l’extérieur et l’intérieur.

● Un smartphone par commercial pour téléphoner en déplacement.

● La direction : dispose d’un téléphone IP afin de joindre tout l’extérieur et l’intérieur. La
direction ne peut être joint que via la secrétaire.

● Tous les employés ont une boîte vocale.

### Gestion des fichiers

L’entreprise aimerait avoir un système de fichier partagé afin de centraliser l’ensemble des documents utilisé
par les employés. Ce système de partage de fichier doit prévoir :

● Un répertoire personnel pour chaque employé, la secrétaire ainsi que le directeur.

● Un répertoire commun pour chaque groupe d'employés accessible via l'explorateur natif du système.

● Prévoir un système de back-up facile.

● Une accessibilité en déplacement pour les employés (pc-portable ou smartphone).


## Besoins du client

Après analyse du cahier des charges, voici une liste classée en ordre chronologique de conception des

besoins du client :

1. **Etablissement d’un plan d’adressage IP**
2.  **Mise en place de la résolution DNS interne à l’aide de :**

> a. Un SOA interne.

> b. Un résolveur cache interne.

3. **Mise en place de la résolution DNS externe à l’aide de :**
> a. Un SOA en DMZ.
4. **Mise en place d’un serveur web comprenant :

> a. Un portail web : http://www.m1-5.ephec-ti.be

> b. Un site de vente : b2b.m1-5.ephec-ti.be

> c. Un intranet pour les différents outils web tel que l’ERP : erp.intranet.m1-5.ephec-ti.be

> d. Mise en place d’une base de données pour les sites web dynamique (site de vente et ERP).

5. **Mise en place d’un service Mail IMAP/SMTP comprenant :**

> a. Une adresse mail par employé : nom.prenom@m1-5.ephec-ti.be

> b. Une adresse mail pour la secrétaire : contact@m1-5.ephec-ti.be

> c. Une adresse mail pour les commerciaux : b2b@m1-5.ephec-ti.be

> d. Un moyen d’encoder de nouvelles adresse mails.

> e. Possibilité de supprimer une adresse mail.

> f. Possibilité de se connecter via un client mail tel que « Thunderbird ».


6. Mise en place du service VoIP

1) Accessible pour les clients depuis internet (extérieur)


a) Appel doivent aboutir chez la secrétaire (contact@woodytoys.be)

2) Communication inter-employés :


a) Ouvriers : téléphone IP (atelier + hangar) vers autres départements interne

b) Secrétaire : softphone vers n'importe qui (y compris extérieur ?)

c) Comptables :

i) Numéro unique -> X peut joindre premier comptable disponible

ii) Numéro par bureau (2 bureaux) -> comptable peut joindre l'extérieur et tout l'interne (excepté
directeur)

d) Commerciaux :

i) Peut joindre l'extérieur et tout l'interne (excepté directeur) (numéro fixe? )

ii) Smartphones pour téléphoner en déplacement

e) Direction :

i) Peut joindre l'extérieur et tout l'interne

ii) Peut être joint qui via la secrétaire

f) Boîte vocale pour tous les employés


## Solutions techniques

### Serveur Web

Il existe un grand nombre de serveur web sur le marché, nous en avons comparé 2 parmi les plus connus :



||Points forts|Points faibles|
|---|:-:|:-:|
|Nginx|gratuit et open-source<br>faible utilisation des ressource système (RAM/CPU)<br>facilement configurable<br>rapide et évolutif<br>cache et load-balancing<br>gestion des requêtes sur base d’événements<br>bonne documentation|nécessite des modules supplémentaire pour certaines fonctionnalités plus complexe|
|Apache|gratuit et open-source<br>très puissant<br>facilement configurable même pour des configuration complexe<br>très bonne documentation|gestion des requêtes sur base de processus : 1 thread par requête.<br>grosse utilisation des ressources système|


### Base de données

Pas de comparatif nécessaire car l’entreprise a déjà une base de données MySQL que nous nous
contenterons de transférer sur les nouveaux serveurs.

### Serveur DNS

Tout comme pour le Web, il existe une multitude de serveur DNS. Voici un comparatif des deux avec lesquels

nous avons l’habitude de travailler :



#### Dnsmasq

Points forts :
* Très simple à configurer
* 1 seul fichier de config (/etc/dnsmasq.conf)
* Open source (gratuit)

Points faibles :
* Technologie très ancienne.
* Pas possible de l'utiliser en tant que SOA (Résolveur uniquement).

#### Bind

Points forts :
* Bonne documentation
* Fortement utilisé
* Stable et fiable
* Facile à mettre en place
* Propose à la fois d’être un résolveur DNS OU un SOA
* Open source (gratuit)

Points faibles :
* Très ancien
* Réplication limité: supporte uniquement maître-esclave
* Redémarrage nécessaire après chaque changement de config

#### MaraDns

Points forts :
* Apporte une solution face au problème de sécurité de Bind.
* Open source (gratuit)

Points faibles :
* Il est malheureusement peu connu et donc peu utilisé.


### Serveur Mail

Il existe plusieurs manières de mettre en place un serveur mail, soit nous travaillons avec un serveur SMTP
et un serveur POP/IMAP séparé, soit les deux services sont regroupés sur un même serveur. Voici un

comparatif simplifié entre les différents logiciels utilisé fréquemment pour mettre en place un service mail :


MTA Points

#### Exim

Points forts :
* Bonne documentation
* N°1 des utilisations en production

Points faibles :
* La sécurité est un peu plus complexe à mettre en place.

#### Postfix

Points forts :
* Fortement utilisé en production
* Bonne optimisation des performances

Points faibles :
* Documentation très moyenne.
* Difficile à mettre en place « from scratch ».

#### sendMail

Points forts :
* Par défaut sur les systèmes Unix
* Facile à mettre en place

Points faibles :
* Faiblement utilisé en production
* Performance et sécurité moyenne


MDA Points forts Points faibles

#### Procmail

Points forts :
* Très fiables
* Facile à utiliser
* Très populaire

Points faibles :
* Plus maintenu !!
* Syntaxe archaïque

#### Dovecot

Points forts :
* Très bonne documentation
* Bonne compatibilité avec postfix
* Indexation des emails

Points faibles :
* Pas de support pour STMPUTF8 (mais inutile dans notre cas)

### Serveur VoIP

Nous pensons partir sur Asterisk car il s’avère qu’il existe très peu d’alternative aussi complète et aussi modulables qu’Asterisk mais ont attend le cours théorique pour valider notre choix.


## Choix de la solution

#### Services WEB :

**Serveur web => Apache**

* Nous avons opté pour le serveur web apache pour plusieurs raisons,

* Notamment le fait qu’il soit l'un des plus utilisé dans le monde.

* Aussi le fait que nous sommes plus “à l’aise” avec celui-ci dû au cours de service réseau Q1, où on avait un labo de type GNS3 avec pour mission de configurer un serveur apache.

#### Services DNS :


* Resolver + SOA (Start Of Authority) => Bind
* Même si c’est le plus vieux, c’est quand même le serveur DNS le plus utilisé au monde.
* Encore une fois, nous utilisons le serveur DNS Bind vu que nous l’avons vu et configuré lors d’un labo dans le cadre du cours de Service réseau Q1.

#### Services MAIL :


* SMTP => Postfix.
* IMAP => Dovecot.
> Nous avons opté pour ces deux-là, car on nous les a présenté en classe mais aussi parce qu'ils ont de nombreux avantages.

● Rapide et sécurisé
● contrôle de pourriel
● Support DB
● Souplesse dans l’administration
● Gestion pratique des log
● Défense contre les robots spammeurs
● Filtrage de contenu préemballé
● Notification d’état configurable
● Prise en charge de nombreuses bases de données standard

Dovecot est relativement simple à mettre en place et s'associe très bien avec Postfix.   
Mais également :
● Haute sécurité
● Conçu pour être "user-friendly"
● Hautes performances
● Respect des normes
 
([source](https://www.plesk.com/wiki/dovecot/))


#### Services VoIP :

- pas encore vu au cours mais Asterisk est le plus utilisé et il n'y a pas vraiment de concurrents solides...

## To DO

Firewall -> mis en place sur chaque vps pour des raisons de sécurités.