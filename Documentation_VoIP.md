# Documentation VoIP

Responsable : Simon

Statut de l'étape : en cours d'évaluation

## Organisation des configurations 

### user.conf : 
### sip.conf : 
### extensions.conf : 
### voicemail.conf : 
### features.conf :
### logger.conf :

## Guide de maintenance
### Procédure de mise à jour

On se place dans le dossier /usr/src : 
```
cd /usr/src
```

On télécharge la dernière version : 
```
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-11-current.tar.gz
```

On décompresse : 
```
tar -zxvf asterisk-11-current.tar.gz
```

Les étapes sont les mêmes que pour l'installation d'une nouvelle version d'Asterisk :
```
./configure
make menuselect
make
make install
```

Source : https://www.provya.net/?d=2014/11/22/08/20/09-asterisk-mettre-a-jour-son-serveur-asterisk
### Procédure d'ajout d'un utilisateur

### Procédure de suppression d'un utilisateur 

### Troubleshooting 

### Les erreurs fréquentes 
Une erreur possible est d'oublier de configurer les ports UDP du coup le service n'est pas joignable.  
  
Lors du testing du service via Zoiper, le protocole SIP n'était pas reconnu.  
- Zoiper : (ZoiPer est un logiciel de VoIP qui permet de crypter toutes les communications : téléphoniques, messages et vidéos.)
- SIP : (Session Initiation Protocol, abrégé SIP, est un protocole de communication standard ouvert de gestion de sessions souvent utilisé dans les télécommunications multimédia (son, image, etc.).
- UDP : Le User Datagram Protocol (UDP, en français protocole de datagramme utilisateur) est un des principaux protocoles de télécommunication utilisés par Internet.

Source : 
- https://www.appvizer.fr/communication/voip/zoiper
- https://fr.wikipedia.org/wiki/Session_Initiation_Protocol
- https://www.journaldunet.fr/web-tech/dictionnaire-du-webmastering/1203409-udp-user-datagram-protocol-definition-traduction/#:~:text=D%C3%A9finition%20du%20mot%20UDP,par%20protocole%20de%20datagramme%20utilisateur.