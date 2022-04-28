# Sécurisation du service DNS Public

## Identification des risques

De nombreuses attaques existent contre le service DNS :

Le **DNS spoofing** (appelé aussi usurpation DNS) consiste à récupérer le numéro d'identification d'une requête DNS soit à l'écoute du réseau soit à l'aide d'une vulnérabilité sur le serveur permettant la prédiction de ce numéro. Avec ce numéro, l'usurpateur donnera suite à la demande du client DNS en falsifiant la réponse. Par conséquent, le client utilisera l'adresse IP de l'attaquant.

Le **DNS cache poisonning** (ou empoisonnement du cache : consiste à faire croire à un serveur DNS qu'il reçoit une réponse valide à une requête quand elle est frauduleuse. Cette attaque va rediriger l'utilisateur vers un site frauduleux ou malveillant.

Les **attaques par déni de service** (aussi appelé Denial of Service et abrégé en DoS) : consiste à faire en sorte qu'une application informatique ne soit pas en mesure de répondre aux demandes de ses utilisateurs. Ce type d'attaque est extrêmement difficile à bloquer parce qu'il est souvent impossible de différencier une vraie requête d'une requête DDos.Cette attaque utilise très souvent une multitude de PC zombies contaminés par des portes dérobées exploitées à distance par un hacker et attaquant simultanément une seule cible.

Les **attaques par réflexion** :




## Contre-mesures contrant les risques identifiés

## Choix des contre-mesures et justification.

## Identification des risques résiduels (non-couverts par des contre-mesures)

## Sources
https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml <br>
https://www.it-connect.fr/chapitres/dns-et-securite-quels-sont-les-risques/ <br>
https://www.futura-sciences.com/tech/definitions/informatique-cache-poisoning-2103/ <br>
