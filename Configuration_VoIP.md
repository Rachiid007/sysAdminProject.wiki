# Configuration VoIP

La configuration d'Asterisk s'articule sur les fichiers de configuration suivants :

* /etc/asterisk/sip.conf : Configuration globale d'Asterisk <br>
* /etc/asterisk/users.conf : Configuration des utilisateurs <br>
* /etc/asterisk/extensions.conf : Configuration du Dialplan <br>
* /etc/asterisk/voicemail.conf : Configuration des messageries <br>

⚠️ Chaque modification dans la configuration devra être suivie par la commande :

```
reload
```

saisie dans la console d'Asterisk

Paramétrer les sons en français
Modifier le fichier /etc/asterisk/sip.conf :

```
; Configuration globale d'Asterisk

[general]

language=fr             ; Language par défaut pour tous les utilisateurs

context=default         ; Context utilisé par défaut si le endpoint n'en spécifie pas (voir extensions.conf)
allowguest=yes          ; autorise les appels depuis un autre demaine

udpbindaddr=0.0.0.0     ; Ecoute UDP sur toutes les interfaces sur le port par déf: 5060
tcpenable=yes           ; Activer l'écoute des connexions TCP
tcpbindaddr=0.0.0.0     ; Ecoute TCP sur toutes les interfaces sur le port par déf: 5060

srvlookup=yes           ; Activer la recherche DNS pour les appels sortants

localnet=172.16.1.0/255.255.255.0    ; Réseau local du serveur de VOIP
externip=176.96.231.207  ; Adresse IP publique du serveur VOIP (Naté via docker)
```


asterisk -rvvvv # Ouvrir CLI asterisk

# dans le CLI :
sip show peers 
sip show users
 
sip reload
dialplan reload
