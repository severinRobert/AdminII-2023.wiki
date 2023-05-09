# Intégration de la sécurité au projet 
Une fois finalisé, notre projet contiendra les stocks de woodytoys, des informations confidentielles sur la clientèle et le personnel de l'entreprise.

Il faut donc que nous prenions en considération les risques de nos choix et les contre-mesures à adopter afin que ni ces données, ni les biens de l'entreprise ne soient volés, usurpés.


## Risques

Le risque de DNS spoofing et DNS cache-poisoning est élevé et les conséquences seraient catastrophiques pour l'entreprise.
Le premier consiste à se faire passer, usurper l'identité DNS d'un domaine pour rediriger l'utilisateur vers un domaine malveillant.
Le deuxième, lui, consiste à corrompre les données de cache du DNS du domaine pris pour cible afin que ces données servent les intérêts du pirate comme le vol de données ou la redirection vers un domaine malveillant etc.

Nous voulons limiter un maximum les accès non-autorisés sur le réseau de l'entreprise et fait en sorte d'être le plus résistant aux pannes.



| Nom | Risque | Probabilité |  Contre mesure |
| -------------- | ------------- | ---------- | --------------- |
| DNS poisining |Élevé|Élevée|Mise en place du DNSSEC et MxToolbox|
| DNS spoofing |Élevé|Élevée|Sécurisation du réseau et authentification via des clefs|
| Déni de services| Haut| Moyenne| Mise en place d'assasin de spam, Mesures anti-DDOS|



## Contre-mesures

Nous avons pris des mesures préventives en configurant notre DNS afin qu'il passe les test de DNSSEC.
Des mises à jours sont régulièrement effectuées pour maintenir le système à jour.
Grâce à DNSSEC, nous savons que le réseau est sécurisé et robuste face au DNS poisoning.
De plus pour contre-carrer toutes usurpations d'identités, notre système de clefs nous permet de vérifier l'authenticité des réponses.

La création et mise en place des clefs se fait comme suit :
Notre DNS étant unique, nous n'avons pas besoin de prendre le risque d'autoriser le transfert de zone.
Pour se faire nous avons configuré le transfert à "none" dans notre fichier named.conf.
Nous avons également besoin d'indiquer au DNSSEC qu'il peux prendre les clefs qu'on lui fourni par défaut et qu'aucune récursion n'est autorisée.


```

allow-transfer { none; };
recursion no;
dnssec-validation auto;

```

Il faut ensuite générer des clés qui permettrons de signer la zone, grâce aux lignes de commande suivante,nous allons créer 4 clés :
```
dnssec-keygen -a RSASHA256 -b 2048 -f KSK l1-3.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 1280 l1-3.ephec-ti.be
```
Une fois créées, nous les ajoutons au fichier de zone comme suit : 
```
$INCLUDE <clé1>
$INCLUDE <clé2>
$INCLUDE <clé3>
$INCLUDE <clé4>
```
Et enfin nous pouvons signer la zone grâce à la ligne suivante : 
```
dnssec-signzone -A -3 $(head -c 1000 /dev/random | sha1sum | cut -b 1-16) -N INCREMENT -o l1-3.ephec-ti.be -t db.l1-3.ephec-ti.be
```

Nous pouvons à présent vérifier notre site sur DNSSEC Analyzer : <br>
![image](https://user-images.githubusercontent.com/92713802/237007570-fa94c552-bf42-4168-a3c5-6ecd951b8b21.png)

Ou sur MxToolbox : <br>
![image](https://user-images.githubusercontent.com/92713802/237008044-08d7ed38-3a72-4423-99a0-2337e25ea4ac.png)



Le site est également hébergé en HTTPS comme vous pouvez le constater [ici](https://www.l1-3.ephec-ti.be/)