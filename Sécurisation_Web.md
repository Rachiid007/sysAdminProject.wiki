# Analyse de sécurité

## Identification des risques 

1. Injections SQL : Si un formulaire avec des données fournies par l'utilisateur est utilisé pour faire une requête à la base de données, des attaquants peuvent potentiellement s'en servir pour faire des requêtes SQL malveillantes. Ces requêtes peuvent être utilisées pour obtenir des informations sur la structure de la base de données et son contenu.

2. Cross Site Scripting : Si un attaquant arrive à faire en sorte que le navigateur de l'utilisateur exécute un script malveillant, celui-ci pourra avoir accès aux cookies de l'utilisateur, modifier les formulaires pour obtenir des identifiants ou exécuter du malware en arrière-plan.

3. Utilisateur root DB : Si un attaquant arrive à avoir accès avec la DB (avec des injections ou en profitant d'une faille), il aura accès aux permissions de l'utilisateur que le site utilise, si c'est le compte root, il pourra tout faire dans la DB.

4. HTTP : Le protocole HTTP envoie les données en clair sur le réseau, et donc n'importe quel dispositif entre l'utilisateur et le serveur web peut voir les requêtes qui y sont envoyées et les modifier.

5. DB exposée : Si la DB est disponible directement depuis le réseau externe, ou via un autre service qui est lui exposé, un attaquant aura une plus grande surface d'attaque, et ce sera donc plus compliqué pour nous d'assurer la sécurité de notre base de données.

6. Cross Site Request Forgery : Dans ce type d'attaque, l'attaquant va faire en sorte que le navigateur de l'utilisateur envoie des requêtes modifiées au site cible avec les cookies ou identifiants que l'utilisateur avait, et donc changer des choses dans le site avec les permissions de l'utilisateur.

7. Stockage des credentials : Si les données de notre base de données venaient à être compromises, l'attaquant aura accès aux mots de passe stockés des utilisateurs.


## Contre-mesures contrant les risques identifiés
[3] Configuration DB : Le site dynamique ne devrait avoir accès que à un compte aux permissions limitées, pour que s'il venait à être compromis les dégâts soient diminués.

[3] DB Micro-services : Au lieu d'avoir une grande DB pour toutes les données à stocker des différents services de l'entreprise, avoir un container DB par service nous permettrait d'isoler les données et donc si une DB est compromise les autres ne seront pas impactées. Mais pour les services qui ont besoin des données d'un autre service une API devra être en place.

[4] HTTPS : Pour ne plus avoir les données envoyées en clair sur le réseau le protocole HTTPS peut être utilisé, il combine l'HTTPS avec une couche TLS ou SSL pour le chiffrement.

[5] Isolation DB : Les network peuvent être utilisés pour que la DB ne soit accessible que pour des services précis. Dans le réseau réel ceci peut être remplacé par un firewall dans le hôte de la DB.

* Choix des contre-mesures et justification. 

* Identification des risques résiduels (non-couverts par des contre-mesures)


# Contre-mesures mises en place

## Solutions mises en place
**UFW(firewall) :**

Voici les commandes permettant l'installation du firewall :

``` sudo apt-get install ufw ```

Ensuite il faut autorisé l'accès au ports 22(accès ssh), 80 (http) et 443 (https) : sudo ufw allow [22, 80, 443]

Ne pas oublier d'activer les nouvelles règles : sudo ufw enable

Quelques commandes utiles :

Désactiver le firewall : ``` sudo ufw disable ```

Voir les règles actives : ``` sudo ufw status ```

### OpenSSL
OpenSSL est utilisé pour créer un certificat https et rediriger le port 80(http) vers le port 443 :

* Génération des clés via la cette commande : openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt

* Modifier le fichier apache2.conf pour faire une redirection vers le https au niveau des Virtualhost en y ajoutant la ligne suivante : Redirect permanent / https://...

* On ajoute deux Virtualhost vers le port 443 dans le fichier default.ssl se trouvant dans /ect/apache2/site-available/

* On modifie les configuration des virtualhost pour le port 445 Virtualhost le ServerName, DocumentRoot, on active le SSL et on spécifie le chemin vers les clés précédemment générées.

On active le SSL via les commandes : ```a2enmod ssl``` et ```a2ensite default-ssl```
On vérifie que dans le fichier ports.conf se trouvant dans /ect/apache2/ on écoute bien sur les ports 80 et 443 !

On redémarre le service apache via la commande suivante : ```sudo service apache2 restart```

### Securité au niveau du serveur
Modifier le fichier "apache2.conf" (/etc/apache2/apache2.conf) et ajouter ces lignes-ci (tout en bas du fichier) :

```
ServerSignature Off
ServerTokens Prod
```
Cela fait en sorte que notre serveur ne partage plus des informations sur sa version d'apache aux utilisateur n'ayant pas accès à la page.

### Sécurisation des formulaires contre les injection XSS et SQLI
Il est important de modifié le fichier index.php pour que lorsque l'ont récupère les valeurs de champ de formulaire, deux vérifications de sécurité supplémentaire sont ajouter via ces deux fonctions.

```$connexion -> real_escape_string( htmlentities($_POST['jouet']) )```

## Preuve
### 
![image](https://user-images.githubusercontent.com/91373823/165212603-e03d521a-92fc-45a1-88a1-561012cc8779.png)

![image](https://user-images.githubusercontent.com/91373823/165213158-9736bf01-f4f2-47df-90ef-bb838f031788.png)

![image](https://user-images.githubusercontent.com/91373823/165212711-b23801e2-6c52-4638-aca9-45a4ca4d417c.png)

