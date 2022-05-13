# Validation DNS Public

Afin de valider le service DNS public, nous devons procéder à des tests pour nous assurer qu'il est correctement mis en oeuvre.

Checklist :

1. Tester la joignabilité du serveur :
```
ping 176.96.231.207
```

2. Dig sur le serveur
```
dig m1-5.ephec-ti.be
```

3. NSlookup
```
nslookup m1-5.ephec-ti.be
```