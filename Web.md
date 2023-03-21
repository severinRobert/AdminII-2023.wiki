🖋 _**Réalisé par : Cécile Bonnet**_

***

# Cahier des charges 
Le client souhaite 3 sites web différents :   
_(Pour chacun, un code source a déjà été écrit)_  
* **Outil ERP web**
 
Un logiciel professionnel permettant de gérer un ensemble de processus au sein de l'entreprise afin de gérer plusieurs fonctions de gestion. Ce progiciel 
doit uniquement être accessible sur le réseau interne de l'entreprise. (Concerne les services internes)

* **Site web vitrine de leurs produits (www.woodytoys.be)**

Site web qui servira pour toutes les personnes qui tentent d'accéder au site de l'entreprise afin de voir les produits qu'ils proposent. Ce site est uniquement statique et dispose d'un code préexistant en HTML/CSS.

* **Site de vente en ligne B2B (b2b.woodytoys.be)**

Site de vente en ligne qui doit être uniquement accessible aux revendeurs potentiels. Ce site est dynamique et possède également un code préexistant en PHP/MySQL

***

# Eléments techniques 

Afin de mettre en place les sites web de cette entreprise, il faut un script HTML pour le site Statique et un site PHP pour le site Dynamique, et un .lab pour le ERP. Le site Dynamique et l'ERP doivent être liées à la base de donnée qui sera MySQL. Il seront hébergés sur un serveur web.   

# Solutions Possibles [(1)](https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.html) [(2)](https://www.webdevelopersnotes.com/web-servers-list)

* **NGINX** [(3)](https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/)

C'est un serveur web open source populaire. Il est 2.5 fois plus rapide que Apache puisqu'il peut traiter 1000 connexions simultanément [(4)](https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/).  Connu pour ses grandes performances, stabilité et configuration simple, NGINX n'utilise presque pas de ressource puisqu'il sert les ressources statiques sans l'intervention de PHP. 
Il peut gérer 20232 requête/s. [(5)](https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/)
NGINX à une utilisation de la mémoire faible et une grande simultanéité car les requêtes sont traitées dans un seul Thread (Approche Asynchrone et Evénementielle)[(6)](https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/) 
Il est utilisé par 34.4% des web sites.[(7)](https://w3techs.com/technologies/overview/web_server) Il ne fournit que des mécanismes de diffusion de contenu Web statique [(8)](https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/)
NGINX ne traite pas les contenus dynamiques 

* **APACHE Web HTTP Server** [(9)](https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/#Les-avantages-et-inconvenients-dApache) [(5)](http://www.ordinateur.cc/r%C3%A9seaux/Autre-R%C3%A9seaux-informatiques/78896.html) 
 
 
C'est un serveur web open source qui a été développé par Apache Software Foundation.
Il peut gérer 10770 requête/s. [(10)](https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/)

Il est utilisé par 32.2% des sites web [(11)](https://w3techs.com/technologies/cross/web_server/ranking)    [(12)](https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/)


## Comparatif [(13)](https://www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/) [(14)](https://www.freelancinggig.com/blog/2017/05/25/lighttpd-vs-nginx-need-know/) [(15)](https://stackshare.io/stackups/apache-httpd-vs-lighttpd) [(16)](https://detechter.com/the-battle-of-the-web-servers-apache-vs-nginx-vs-lighttpd-2/)
| Solution| OS | Avantages | inconvénient | 
|---|---|---|---|
|APACHE Web Server|Tourne sur presque tous les OS|* Possède un interpréteur qui permet de traiter le language de programmation directement dans le server web    * Implémentation des modules pour la mise à disposition de contenues statiques | * Problème lors d'un trafic trop élevé <br> * ** Ne fonctionne pas bien avec les sites statiques**|
|NGINX|Presque tous les OS mais l'installation sur Windows peut entrainer des limitations|* Le plus fiable en therme d'évolutivité et de vitesse <br> * Traite de nombreuses requêtes simultanément(architecture asynchrone et événementielle)<br> * Bonne gestion de l'évolution du trafic<br> |* Peu d’hébergeurs offrent la prise en charge de Nginx<br>* Communauté moins développée et donc faible documentation<br>* Une moins bonne option pour servir du contenu dynamique|
## Choix de la technologies
### Pourquoi Apache Web Server ?

Nous avons décider d'utiliser Apache Web Server pour notre serveur web car:  

- Notre client possède un site dynamique et statique ce qui fait que Apache est le plus adéquat puisqu'il gère bien les deux. 
- Apache est supporté par tous les os ce qui permettra de l'implémenter facilement dans l'instante de la société. 

- C'est un open source ce qui réduit grandement le coût du développement.
 
- Apache est aussi connu pour sa stabilité et sa fiabilité de part ses années d'expériences et son déploiement à grande échelle ce qui fait qu'il a été mis à l'épreuve.En plus, l'Apache Software Foundation (ASF), qui gère le développement open source du serveur web Apache, a créé des procédures et des techniques structurées pour des groupes de développeurs open source de collaboration ce qui rajoute de la stabilité Apache. [(5)](http://ordinateurgamers.blogspot.com/2012/10/pourquoi-choisir-apache-comme-serveur.html)

- Apache Web Server dispose d'une configuration pour gérer un serveur reverse-proxy qui pourra être placé en frontal du serveur web afin d'optimiser la sécurité sur celui-ci étant donné que des accès depuis l'extérieur seront fréquents sur les sites web de l'entreprise.

Malgré tous ces points positifs Apache a deux désavantages qui auront peu d'impacts sur le projet.  

- Il rencontre quelques soucis lors d'un trafic très élevé sur le site web, mais dans notre cas, le trafic ne sera pas aussi important que pour générer un tel problème.
- Apache possède tellement d'options de configuration, qu'une sur-configuration pourrait mener à des failles dans la sécurité. Nous tâcherons de limiter nos configuration au nécessaire pour éviter ce problème. 
 
# Eléments de configuration 

## Site Statique 

* [ ] Télécharger Docker     
* [ ] Créer une image Apache dans docker avec ses fichiers de configuration    
* [ ] Lui donner un script HTML à lancer  
* [ ] Se rendre sur l'URL du site   
* [ ] Le site vitrine apparait   

## Site Dynamique  

* [ ] Télécharger Docker     
* [ ] Créer une image Apache dans docker avec ses fichiers de configuration    
* [ ] Le lier à une base de donner   
* [ ] Lui donner un script PHP à lancer et des requête à la base de donnée  
* [ ] Se rendre sur l'URL du site       
* [ ] Le site apparait et affiche les différents produits stockés dans la base de donnée 

## Site ERP 

* [ ] Télécharger Docker     
* [ ] Créer une image Apache dans docker avec ses fichiers de configuration    
* [ ] Le lier à une base de donner   
* [ ] Lui donner un script PHP à lancer et des requête à la base de donnée  
* [ ] Se rendre sur l'URL du site       
* [ ] Le site apparait et interagit entre la base de donnée et l'utilisateur
      

# Intégration du service 
Les deux sites doivent se trouver dans la DMZ pour pouvoir être accessible depuis l'extérieur afin d'être consulté par des clients, et le site ERP doit être placé à l'intérieur de Secured Zone pour qu'elle ne soit accessible que depuis l'intranet. 

# Bibliographie

https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.html [La rédaction de ZDNet.fr, consulté 21.03] 

https://www.webdevelopersnotes.com/web-servers-list [consulté 21.03]  

https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/ [Damien Tremblay
, 2022, consulté 21.03] 

https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/ [Jacques Tremblay, 2020, consulté 21.03]  
 
https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/  [consulté 21.03]

https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/  [consulté 21.03]

https://w3techs.com/technologies/overview/web_server  [consulté 21.03]

https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/  [consulté 21.03]

https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/#Les-avantages-et-inconvenients-dApache  [consulté 21.03]

http://www.ordinateur.cc/r%C3%A9seaux/Autre-R%C3%A9seaux-informatiques/78896.html  [consulté 21.03]

https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/  [consulté 21.03]

https://w3techs.com/technologies/cross/web_server/ranking  [consulté 21.03]

https://www.ionos.fr/digitalguide/serveur/know-how/nginx-vs-apache/  [consulté 21.03]

https://www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/  [Ismail, 2023,consulté 21.03]

https://detechter.com/the-battle-of-the-web-servers-apache-vs-nginx-vs-lighttpd-2/  [Sagar Parajulie, consulté 21.03]



