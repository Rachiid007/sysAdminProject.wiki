# Validation DNS Public

Afin de valider le service DNS public, nous devons procéder à des tests pour nous assurer qu'il est correctement mis en oeuvre.

## Checklist de validation

### 1. Ping

Tester la joignabilité du seveur.
```
ping -c 4 176.96.231.207
```

Résultat attendu :
```
--- 176.96.231.207 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3006ms
rtt min/avg/max/mdev = 26.852/59.338/148.278/51.442 ms
```

### 2. Dig

Effectue une recherche DNS en interrogeant des serveurs de noms et en vous affichant le résultat.

```
dig ns.m1-5.ephec-ti.be
```

Réponse attendue :
```
; <<>> DiG 9.16.1-Ubuntu <<>> ns.m1-5.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 26874
;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;ns.m1-5.ephec-ti.be.           IN      A

;; ANSWER SECTION:
ns.m1-5.ephec-ti.be.    0       IN      A       176.96.231.207

;; Query time: 0 msec
;; SERVER: 172.24.112.1#53(172.24.112.1)
;; WHEN: Sun May 15 22:48:32 CEST 2022
;; MSG SIZE  rcvd: 72
```

### 3. NSlookup
Permet d'interroger les serveurs DNS pour obtenir les informations définies pour un domaine déterminé.
```
nslookup m1-5.ephec-ti.be
```

Réponse attendue :
```
Server:         172.24.112.1
Address:        172.24.112.1#53

Non-authoritative answer:
Name:   m1-5.ephec-ti.be
Address: 176.96.231.207
```
