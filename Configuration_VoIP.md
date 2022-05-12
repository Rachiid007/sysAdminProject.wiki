# Configuration VoIP

La configuration d'Asterisk s'articule sur les fichiers de configuration suivants (situé dans la directory `/etc/asterisk/`) :

* `sip.conf` : Configuration globale d'Asterisk <br>
* `users.conf` : Configuration des utilisateurs <br>
* `extensions.conf` : Configuration du Dialplan <br>
* `voicemail.conf` : Configuration des messageries <br>

⚠️ Chaque modification dans la configuration devra être suivie par la commande `reload` (dans la console d'Asterisk).

<hr>


Le fichier `sip.conf` :

```
; configuration globale d'Asterisk

[general]

language=fr             ; Language par défaut pour tous les utilisateurs

udpbindaddr=0.0.0.0     ; Ecoute UDP sur toutes les interfaces sur le port
tcpenable=yes           ; Activer connexions TCP
tcpbindaddr=0.0.0.0     ; Ecoute TCP sur toutes les interfaces sur le port
context=incoming
allowguest=yes          ; autorise les appels depuis un autre demaine
srvlookup=yes           ; Activer la recherche DNS pour les appels sortants
externip=176.96.231.207  ; Adresse IP du VPS
localnet= 192.168.0.1
localnet= 176.96.231.207
bindport=5060
videosupport = no

tlsenable=no
```
<br>

Le fichier `users.conf` dans lequel nous allons configurer les différents utilisateurs et leurs numéros.

```conf	
[template](!)                      ; Nom du template . Le « ! » indique qu’il s’agit d’un Template
type=friend                        ; Type d'objet SIP (friend = utilisateur)
host=dynamic                       ; L’utilisateur n’est pas associé à une IP fixe
dtmfmode=rfc2833                   ; Mode DTMF
disallow=all                       ; Interdit tous les codecs
allow=h264                         ; Autorise le codec ulaw
nat=yes                            ; L'utilisateur ne se trouve pas derrière un NAT
hassip=yes                         ; L’utilisateur possède un compte SIP
hasiax=no                          ; L’utilisateur ne possède pas de compte iax
callwaiting = yes                  ; L’utilisateur peut mettre des appels en attente
transfer=yes                       ; L’utilisateur peut transférer des appels
canpark=yes                        ; L’utilisateur peut mettre des appels dans le parking
hasvoicemail=yes                   ; L’utilisateur possède une boîte vocale
qualify=yes
threewaycalling=yes

[100](template)                ; Numéro SIP et Template utilisé
fullname = Directeur           ; Nom complet de l'utilisateur us
username = directeur           ; Nom d'utilisateur
secret=XXXX                    ; Mot de passe
mailbox = 100                  ; N° de boîte vocale
context=Direction              ; Contexte de l’utilisateur

[105](template)
fullname = Secretaire
username = secretaire
secret = XXXX
mailbox = 105
context = Direction

...
```
Comme vous pouvez le voir ci-dessus, nous utilisons un template pour les différents utilisateurs. Nous attribuons un nom, un mot de passe et et un numéro à chaque utilisateur ainsi qu'une boîte vocale.

<br>

1. Entrée dans le container :
```
docker exec -ti CONTAINER_ID /bin/bash
```

2. Ouvrir CLI asterisk : 
```shell
asterisk -rvvvv
```

2. Dans le CLI : 
```shell
sip show peers 
sip show users
sip reload
dialplan reload
```