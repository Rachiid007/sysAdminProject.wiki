# Sécurisation du service Web Public


## Identification des risques
Les services Web font l'objet d'un nombre infini d'attaques dangereuses. Vous trouverez ci-dessus certaines d'entre elles.

1. **HTTPS**

      HyperText Transfer protocole secure est la version sécurisée du protocole HTTP. En l'utilisant, les données échangées deviennent cryptées, ce qui pose un grand problème au hacker qui veut les intercepter. Grâce à celui-ci, votre site est plus sûr pour les visiteurs. C'est son intérêt le plus important. Son utilisation permet de réduire le risque qu'une personne malveillante intercepte les informations transmises entre le navigateur et le serveur de votre site. Il est aussi garanti contre le piratage de données à caractère personnel tout en garantissant leur intégrité.

2. **Faille XSS**

      Une faille Cross-Site Scripting consiste à injecter du code directement interprétable par le navigateur, tel que Javascript. Cette attaque ne vise pas directement le site comme une injection de SQL, mais plutôt la partie client, à savoir vous (ou plutôt votre navigateur). Celui-ci ne différenciera pas entre le code du site et celui injecté par le hacker, il l'exécutera donc sans hésitation. Le pirate pourrait faire tout ce que ces langages de script vous autorisent à faire.

3. **L'injection SQL**

      L'injection SQL, permet à un attaquant d'insérer des requêtes SQL malveillantes sur notre site ou d'accéder ou de détruire des données confidentielles de notre base de données.

4. **Chiffrement de données sensibles**

      Si un attaquant réussit à accéder à notre base de données, nous devons réduire ce qu'il peut faire avec celle-ci. Imaginez que vous disposez d'un site e-commerce, des informations telles que des mots de passe ou des cartes de crédit devront être chiffrés afin que l'attaquant ne puisse pas s'en servir.

5. **DDOS**

      Une attaque par déni de service distribué, est un type de cyber attaque qui tente de rendre un site Web ou une ressource réseau indisponible en le saturant de trafic malveillant afin de l'empêcher de fonctionner. l'attaquant submerge sa cible avec du trafic Internet indésirable, si bien que le trafic normal ne peut pas atteindre sa destination.

6. **Certains éléments de configurations**

Il existe de nombreuses bonnes pratiques pour configurer correctement notre serveur web Apache afin de réduire les risques éventuels.

<details>
<summary><b>Ne pas afficher la version d'Apache, le système d'exploitation et les erreurs possibles.</b></summary>
Lors de l'installation d'Apache, il affiche sa version, le nom du système d'exploitation et les erreurs éventuelles. On y trouve aussi des informations sur les modules Apache installés sur votre serveur. Cela peut mettre en danger la sécurité de votre serveur web et de votre machine. Imaginez qu'une vulnérabilité se pose sur la version de votre serveur, celle-ci peut être exploitée par une personne malveillante. Par exemple la vulnérabilité <a href="https://logging.apache.org/log4j/2.x/security.html">Log4j</a> qui a fait son apparition récemment.
</details>

<details>
<summary><b>Désactivation de la liste des répertoires</b></summary>
Par défaut, Apache liste tout le contenu du répertoire racine du document si aucun fichier d'index n'est disponible. Les répertoires non destinés à être affichés pour tout le monde le seront.
</details>

<details>
<summary><b>Mettre à jour Apache régulièrement</b></summary>
Apaches travaille en permanence sur les problèmes de sécurité et diffuse sa version actualisée avec de nouvelles options de sécurité. C'est pourquoi l'utilisation de la dernière version d'Apache est toujours recommandée.
Il est également recommandé de garder votre noyau et votre système d'exploitation à jour avec les versions stables les plus récentes.
</details>

<details>
<summary><b>Lancez Apache en tant que groupe et utilisateur séparément</b></summary>
En cas d'installation par défaut, Apache exécute son processus avec l'utilisateur nobody ou démon. Pour Pour des raisons de sécurité, il est recommandé d'utiliser Apache sur votre propre compte sans privilèges.
</details>

<details>
<summary><b>Activer les log</b></summary>
Il est recommandé d'activer les log Apache, car elle fournit plus d'informations, comme les commandes entrées par les utilisateurs qui ont interagi avec notre serveur.
</details>



## Contre-mesures contrant les risques identifiés

### HTTPS
Mettre en place un certificat TLS pour notre serveur.

### Certains éléments de configurations
Bien configuré le serveur.


## Choix des contre-mesures et justification.

### HTTPS
Pour mettre à disposition des sites de manière sécurisée via HTTPS avec des certificats valides, la solution la plus simple consiste à utiliser l'outil Certbot de Let's Encrypt.

Pour que le protocole TLS fonctionne sous Apache2, vous devez activer le module ssl à l'aide de la commande :
```
sudo a2enmod ssl
```

puis recharger la configuration d'Apache 2 :
```
sudo systemctl reload apache2
```

Mise en place de HTTPS avec Certbot, pour celà il faut que votre service web Apache soit déjà configuré, fonctionnel et accessible au public.

Installation de Certbot
```
sudo apt install python3-certbot-apache
```

Certbot permet ensuite de générer tous les certificats et d'adapter les configurations d'Apache pour tous les noms de domaine associés aux hôtes virtuels au moyen d'une seule commande :
```
sudo certbot --apache
```
À l'aide de l'option `–apache`, Certbot crée et active automatiquement les fichiers de configuration pour les serveurs virtuels HTTPS sur le port 443.

Au cours de l'opération, le script nous demande de vérifier les domaines pour lesquels nous voulons obtenir les certificats et de choisir d'utiliser HTTPS ou non. Acceptés tous et forcer le HTTPS.

Après cette opération les sites devraient être accessibles en HTTPS de manière sécurisée.

**Ne pas afficher la version d'Apache, le système d'exploitation et les erreurs possibles.**

Ouvrez le fichier de configuration avec l'éditeur nano et recherchez « ServerSignature », c'est activé par défaut. Nous devons désactiver ces signatures de serveur et la deuxième ligne "ServerTokens Prod" indique à Apache de renvoyer uniquement Apache en tant que produit dans l'en-tête de réponse du serveur sur chaque demande de page. Il supprime les informations sur le système d'exploitation, les versions du serveur.

```
nano /etc/apache2/apache2.conf
```

```
ServerSignature Off
ServerTokens Prod
```

```
service apache2 restart
```


### Désactivation de la liste des répertoires
Il est possible de désactiver la liste des répertoires à l'aide de la directive Options dans le fichier de configuration d'un répertoire spécifique.Pour ce faire, il faut créer une entrée dans `apache2.conf`.

```
<Directory /var/www/html>
    Options -Indexes
</Directory>
```

### Désactivation des modules non utilisés
C'est toujours une bonne idée de minimiser le risque de cyberattaque.Il est par conséquent recommandé de désactiver tous les modules non utilisés actuellement.Vous pouvez lister l'ensemble des modules compilés sur le serveur web en utilisant la commande.

### Activer les logs
Il est recommandé d'activer les log Apache, car elle fournit plus d'informations, comme les commandes entrées par les utilisateurs qui ont interagi avec notre serveur.

Vous devez inclure le module `mod_log_config`, ensuite ajouter ces deux fichiers dans nos Virtual hosts.

```
<Directory /var/www/html>
    Options -Indexes
</Directory>
```

```
ErrorLog /var/log/httpd/example.com_error_log
CustomLog /var/log/httpd/example.com_access_log combined
```

## Limiter la taille de la demande
Par défaut, Apache n'a pas de limite sur la taille totale de la requête HTTP, c'est-à-dire illimitée et lorsque vous autorisez des requêtes volumineuses sur un serveur Web, il est possible que vous soyez victime d'attaques par déni de service . On peut limiter la taille des requêtes d'une directive Apache « LimitRequestBody » avec la balise directory.

La taille est défini en Octet.

```
<Directory "/var/www/b2b"> 
   LimitRequestBody 1024000
</Directory>
```


## Identification des risques résiduels (non-couverts par des contre-mesures)

### Injection SQL, XSS & Chiffrement de données sensibles
De nombreuses fonctions existent en Php pour désinfecter les entrées des utilisateurs et garantir la réception de données cohérentes. 
Tel que : 
mysqli_real_escape_string,
htmlSpecialChars,
etc.

Nous pouvons chiffrés les données avec des algorithmes de chiffrages tel que MD5, sha512, etc.

Mais cela reste la responsabilité du développeur de faire en sorte que la solution soit conçue en tenant compte de la sécurité.


## Sources
https://www.tecmint.com/apache-security-tips <br>
https://doc.ubuntu-fr.org/apache2<br>
