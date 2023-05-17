# Intégration de la sécurité au projet 
Une fois finalisé, notre projet contiendra les stocks de woodytoys, des informations confidentielles sur la clientèle et le personnel de l'entreprise.

Concrètement en interne, notre DNS devra restreindre les accès aux services de l'entreprise (Où seuls les IPs des employés seront autorisées) grâce au SOA interne.
Il devra également leurs donner accès à internet via le résolveur.

En externe, le DNS devra être configuré afin de rendre accessibles les différents services publics aux utilisateurs externes à l'entreprise via le SOA externe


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
| Déni de services| Haut| Moyenne| Mise en place de pare-feux, Mesures anti-DDOS(Limitation de tentatives)|
| Force Brute| Élevé| faible| Mot de passes forts, sensibilisation des employés|




## Contre-mesures

Nous avons pris des mesures préventives en configurant notre DNS afin qu'il passe les test de DNSSEC.
Des mises à jours sont régulièrement effectuées pour maintenir le système à jour.
Notre SOA sera configuré afin de ne pas effectuer de résolution de nom de domaine.
Grâce à DNSSEC, nous savons que le réseau est sécurisé et robuste face au DNS poisoning.

Lorsque nous parlons de "réseau sécurisé" cela fait référence à:
1. Une restriction des IPs autorisées au sein de notre réseau d'entreprise afin de limiter les accès qu'aux personnels autorisés
1. La mise en place de pare-feu afin de limiter les accès depuis l'extérieur 
1. Un monitoring de l'activité DNS afin de pouvoir consulter les tentatives, leur nombre, leur provenance et toutes autres activités suspectes.
1. Une sensibilisation des utilisateurs de notre entreprise afin que ceux-ci suivent les bonnes pratiques en terme de sécurité face au phishing et à les encourager à utiliser des mots de passe d'authentification forts et robustes (éviter les mots de passes répétitifs, trop courts, trop simples qui seraient une vulnérabilité face au force brute)
1. De plus nous avons utilisé un sous-domaine de notre domaine public dont la zone n'existe que dans le DNS interne pour limiter les intrusions.


De plus pour contre-carrer toutes usurpations d'identités, notre système de clefs nous permet de vérifier l'authenticité des réponses.

Grâce au système de clefs, chaque réponse DNS est certifiée authentique et intègre, grâce à une paire de clefs, une publique et une privée, une fois la réponse réçue un checksum peut-être effectué afin de recalculer si la clef privée reçue correspond bien à la clef publique de la zone DNS qui a envoyé la réponse.
Aucune usurpation n'est donc possible.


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

## Validation des contre-mesures:

Nous pouvons à présent vérifier notre site sur DNSSEC Analyzer : <br>
![image](https://user-images.githubusercontent.com/92713802/237007570-fa94c552-bf42-4168-a3c5-6ecd951b8b21.png)

Ou sur MxToolbox : <br>
![image](https://user-images.githubusercontent.com/92713802/237008044-08d7ed38-3a72-4423-99a0-2337e25ea4ac.png)

Grâce à ces deux tests en ligne, nous savons que notre réseau est résistant face aux DNS poisoning,spoofing.

Une vérification des mots de passes des employés ainsi qu'un changement fréquent de ceux-ci nous permettra d'être résistants au forces brutes (Seul l'équipe informatique aura accès à ces informations)

Des requêtes internes et externes pourront être effectuées afin de vérifier que les pares-feux et les listes d'IPs autorisées sont bien fonctionnels 

Le site est également hébergé en HTTPS comme vous pouvez le constater [ici](https://www.l1-3.ephec-ti.be/)

L'équipe informatique effectuera aussi des mises à jour régulières des logiciels utilisés afin d'éviter toutes exploitations de failles et vulnérabilités de versions antérieures 