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
  

## Qu'a t-on mis en place ? 

- Mise en place de **HTTPS** (Hypertext Transfer Protocol Secure) qui est la version sécurisé et crypté de HTTP. Il va sécuriser la confidentialité des données lors des échanges. Il limite les risques pour l'internaute qui visite notre site. 

- Mise en place de la base de donnée dans un **sous-réseau indépendant** afin qu'il ne soit pas directement lié à internet. 

- Création d'utilisateurs avec des **droits restreints** et une IP spécifique. 

- Mise en place d'une protection de bout en bout par le vps grâce à un **cryptage supplémentaire** mis par défaut dans DigitalOcean. 

- Configuration du **pare-feu** par défaut de DigitalOcean "Cloud Firewalls" pour contrôler le trafic entrant et sortant de leur VPS.


***

❗️ Pas encore en place mais le sera : 

- Mise en place d'une **fonction PHP htmlentities** pour empécher le XSS et le cross-scripting, cela vas permettre de résoudre la faille de sécurité injection

- Mise en place de **MySQLi** pour protéger les formulaires des injections SQL 




  


