# Sécurité Web et Base de donnée

## Que doit on protéger ? 

- Les valeurs de la base de donnée 
- Les visiteurs de la page web 
- Les serveurs web et de base de donnée

## Qu'elles sont les menaces ? [(1)](https://www.one.com/fr/securite-de-site-web) 

### 📍Les malwares  
Les malwares ou logiciels malveillants regroupent les virus, les logiciels espions et les vers . Ils décrivent un logiciel conçu pour perturber, endommager ou obtenir un accès non autorisé à un système.  
Un malware peut se propager de multiples façons comme par exemple via le branchement de lecteurs USB infectés ou via des téléchargements accidentels à partir de sites Web infectés.  

#### 🔍 Solutions possibles ? [(2)](https://support.google.com/google-ads/answer/2375413?hl=fr)
- Mise à jour régulière des ordinateurs étrangers des logiciels 
- Utiliser dans la mesure du possible un compte non-administrateur
- Se méfier des sites, des liens à télécharger, des pièces jointes
- Limiter le partage des fichiers
- Utiliser un logiciel antivirus

### 📍Le cross-site scripting
Le cross-site scripting une faille dans les pages web que les pirates exploitent pour contourner les fonctionnalités de sécurité et y injecter des scripts malveillants. 

#### 🔍 Solutions possibles ? [(3)](https://www.ionos.fr/digitalguide/sites-internet/developpement-web/quest-ce-que-le-xss-cross-site-scripting/)
- Ne pas faire confiance à ce qui vient du navigateur/des utilisateurs.
- Mettre en place une white liste 
- Remplacer les caractères spéciaux HTML afin de sécuriser les données sortantes 
- Utilisations de pare-feu

### 📍L’Injection SQL
Une injection SQL est fait par une partie malveillante lui permettant d'accéder et à modifier une base de donnée. Cela se produit lorsqu’un formulaire de site web ne protège pas contre divers commandes et caractères spéciaux.  

#### 🔍  Solutions possibles ? [(4)](https://www.ionos.fr/digitalguide/serveur/securite/injection-sql-bases-et-mesures-pour-se-proteger/)

- Testez et filtrez les méthodes et paramètres utilisés par les applications connectées lors de vos saisies dans la base de données.
- S'assurer de la protection complète du serveur en activant/installant uniquement es applications/services nécessaires au bon fonctionnement de la base de donnée, supprimer les comptes utilisateurs qui ne sont pas nécessaires et s'assurer que les mises à jour des systèmes et programmes pertinents sont installés. 
- Renforcer les bases de données et utiliser des codes sûrs, installer un compte spécifique pour votre base de données qui ne sera prévu que pour accéder au web et qui aura des droit très restreint. 
- Enregistrer les données sensibles de manière chiffrée  


### 📍Les attaques d’intercepteur 
Une attaque d’intercepteur est une attaque où un tiers intercepte des messages entre deux entités qui croient communiquer entre elles.

#### 🔍 Comment s'en protéger ? [(5)](https://www.kaspersky.fr/resource-center/threats/man-in-the-middle-attack)

- Chiffrer le trafic entre le réseau et les appareils 
- Vérifier que les sites visitées sont sécuriser 
- Utiliser un pare-feu  

### 📍Broken Access Control [(6)](https://www.tutorialspoint.com/how-to-prevent-broken-access-control#) :
Les restrictions sur ce que les utilisateurs authentifiés sont autorisés à faire ne sont souvent pas correctement appliquées. Les attaquants peuvent exploiter ces failles pour accéder à des fonctionnalités et/ou des données non autorisées, telles que l'accès aux comptes d'autres utilisateurs, la consultation de fichiers sensibles, la modification des données d'autres utilisateurs, la modification des droits d'accès, etc.

#### 🔍 Comment s'en protéger ? 
- Mise en place de contrôle d'accès en fonction des niveau d'autorisations de chaque utilisateurs et de leur rôles 
- Mise en place d'une authentification 
- Mise en place d'audits et de tests réguliers 
- Traitement des erreurs afin qu'elles ne fournissent pas d'informations sensibles
 

## Qu'a t-on mis en place ? 

| Faille de sécurité|Contre mesure|Explication|
| --- | --- | --- |
|Broken Access Control| Droits restreints | Création d'utilisateurs avec des droits restreints et une IP spécifique pour ne pas accorder des droits trop élevés aux utilisateurs de la DB afin de limiter les risques  |
|Les attaques d’intercepteur | HTTPS|Il va sécuriser la confidentialité des données lors des échanges. Il limite les risques pour l'internaute qui visite notre site. |
|Les attaques d’intercepteur |Crypatage |Mise en place d'une protection de bout en bout par le vps grâce à un cryptage supplémentaire mis par défaut dans DigitalOcean|
|Le cross-site scripting |Pare-feu|Configuration du pare-feu par défaut de DigitalOcean "Cloud Firewalls" pour contrôler le trafic entrant et sortant de leur VPS.|
|Injection SQL|Sous-réseau indépendant|Mise en place de la base de donnée dans un sous-réseau indépendant afin qu'il ne soit pas directement lié à internet|
|Malware|Maintenance|Se tenir au courant des mise à jour et des nouvelles technologie de protection du serveurs et des services et les implémentés|
| Pas encore en place mais le sera :
|Le cross-site scripting|Fonction PHP htmlentities|Mise en place de htmlentities vas permettre de résoudre la faille de sécurité|
|Injection SQL|MySQLi|Mise en place de MySQLi pour empêcher le SQLI |

## Quels sont les risques résiduels ? 

- Les risques liés aux erreurs humaines 
- Les failles de sécurité des fournisseurs extérieur
- Les attaques qui exploitent des vulnérabilités inconnues et non corrigées
- Les catastrophes naturelles
- Les actes de malveillance/délinquance internes aux sociétés

## Validation des contres mesures
- On ne peut pas accéder en http au site, on est redirigé en https. 
- On ne peut pas accéder aux ports de la db depuis le vps ( ils sont ouverts dans le docker).
- On ne peut pas se connecter à la base de donnée sauf via l'ip du web.
  
# Base de Donnée interne (Source : chat GPT) 

### 📍Attaques physiques
Les attaques physiques sont des tentatives pour accéder physiquement à l'emplacement où la base de données est stockée et la manipuler ou la voler. Cela peut inclure le vol de disques durs, l'installation de logiciels malveillants sur le serveur de la base de données ou la modification des configurations du serveur.

#### 🔍 Comment s'en protéger ?
- Stocker les serveurs physique dans une zone sécurisé avec des rôles d'accès limités. 

### 📍Attaques par injection locale
Les attaques par injection locale peuvent être utilisées pour exploiter les vulnérabilités dans les applications qui accèdent à la base de données en interne. Cela peut inclure l'injection de code malveillant dans les paramètres de l'application ou l'exploitation d'une vulnérabilité de l'application pour accéder à des informations sensibles stockées dans la base de données.

#### 🔍 Comment s'en protéger ?
- Stocker les serveurs physique dans une zone sécurisé avec des rôles d'accès limités.

### 📍Attaques par force brute 
Les attaques par force brute peuvent également être utilisées pour accéder à une base de données qui n'est pas connectée à Internet. Les attaquants peuvent tenter de deviner les noms d'utilisateur et les mots de passe en utilisant des outils automatisés pour accéder à la base de données.

#### 🔍 Comment s'en protéger ? [(7)](https://www.combell.com/fr/blog/attaques-force-brute-se-proteger/#:~:text=Une%20alternative%20consiste%20à%20ne,cas%20d%27échec%20de%20connexion.&text=À%20chaque%20échec%20de%20connexion,pouvoir%20faire%20une%20nouvelle%20tentative.)
- À chaque échec de connexion, l'utilisateur devra attendre de plus en plus longtemps avant de pouvoir faire une nouvelle tentative.
- Limiter le nombre de tentative 
- Utilisez toujours un mot de passe difficile à trouver
- Laissez l’utilisateur prouver qu’il n’est pas un robot
- Autorisez ou refusez l’accès sur la base des adresses IP
- Posez la question secrète après deux ou trois tentatives de connexion échouées

### 📍Attaques d'ingénierie sociale
Les attaques d'ingénierie sociale peuvent être utilisées pour obtenir des informations sensibles sur la base de données, telles que les mots de passe ou les identifiants d'utilisateur, en manipulant les utilisateurs internes de la base de données.

#### 🔍 Comment s'en protéger ?
- Instruire et conscientiser les employés de se méfier


Web interne 
Sécurisé parce que .. 


  


