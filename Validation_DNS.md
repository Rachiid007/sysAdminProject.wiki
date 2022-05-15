# Validation DNS Public

Afin de valider le service DNS public, nous devons procéder à des tests pour nous assurer qu'il est correctement mis en oeuvre.

## Checklist de validation

1. Ping

L'objectif est de tout d'abord test la joignabilité du seveur.
```
ping 176.96.231.207
```

2. Dig

L'utilitaire dig permet de faire des requêtes DNS évoluées et fournit un maximum d'informations sur la requête. Il est très utile pour vérifier la bonne configuration d'un serveur DNS.

Requête sur le champ "A" du nom www.m1-5.ephec-ti.be auprès du serveur DNS 176.96.231.207 :
```
dig @176.96.231.207 www.m1-5.ephec-ti.be A
```

Requête sur la champ "MX" du nom m1-5.ephec-ti.be auprès du serveur DNS 176.96.231.207 :
```
dig @176.96.231.207 m1-5.ephec-ti.be MX
```

Requête sur tous les champs du nom m1-5.ephec-ti.be auprès du serveur DNS 176.96.231.207 :
```
dig @176.96.231.207 m1-5.ephec-ti.be ANY
```

```
dig @176.96.231.207 -t NS m1-5.ephec-ti.be
```

3. NSlookup

`nslookup m1-5.ephec-ti.be`
