🖋 _**Réalisé par : Cécile Bonnet**_

***
# Serveur Web 

## 📖 Cahier des charges 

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

## 🔧 Eléments techniques

### Besoin technique du client  

Afin de mettre en place les sites web de cette entreprise, il faut un script HTML pour le site Statique et un site PHP pour le site Dynamique, et un .lab pour le ERP. Le site Dynamique et l'ERP doivent être liées à la base de donnée qui sera MySQL. Il seront hébergés sur un serveur web.   

### Choix architectural 

Mise en place de deux serveurs : le premier contient le service ERP et est placé dans la Zone Utilisateur. Il n'est accessible que depuis le réseau interne et le second contient le site statique et le site dynamique qui se situe dans la DMZ afin d'être accessible depuis l'extérieur du réseau. Pour ce faire, nous allons utiliser du virtual hosting qui va permettre l'hébergement de plusieurs noms de domaine sur un seul serveur.
La communication est assurée par une table de routage (iptables). 

## Choix des différents serveurs [(1)](https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.html) [(2)](https://www.webdevelopersnotes.com/web-servers-list)

### Critères de choix pour un serveur web  
([(3)](https://www.twaino.com/definition/s/serveur-web/) [(4)](https://www.zdnet.fr/actualites/comment-choisir-un-serveur-d-applications-web-2124999.htm) _Chat GPT ("Quels sont les différents critères pour choisir un serveur web ?")_ 

- **Performance** : Pour un site web, la performance d'un serveur web est indispensable. 

- **Système d'exploitation** : Il est important de choisir un serveur web qui est compatible avec le système d'exploitation de la société. 

- **Sécurité** : Dans n'importe quel cas, le serveur doit supporter des solutions de sécurité tel que SSL/TLS, la gestion des certificats, ... . Pour s'assurer que la sécurité est à jour, il faut s'assurer que le serveur est régulièrement mis à jour afin de combler les possibles failles de sécurités.

- **Facilité d'administration** : Afin de permettre une gestion facile par l'équipe de la société, le serveur web doit avoir une méthode d'administration simple et intuitive ainsi que des outils qui permettent facilement le dépannage.

- **Evolutivité** : Le serveur web choisi doit pouvoir s'adapter à une potentielle évolution du site qui entrainera une augmentation du trafic ainsi qu'une augmentation du nombre de requêtes.  

- **Coût** : Dans le cadre d'une société, il faut s'assurer que le coût ait un bon rapport qualité/prix.

- **Compatibilité** : Dans le cadre d'une société déjà existante, il faut s'assurer que le serveur web soit compatible avec les technologies déjà existantes.  


<u>Pour résumer, dans le cas de la société WoodyToys</u> :    
* Le serveur Web doit supporter les technologies déjà mis en place dans la société (ici, html, php et mySQL).
* Les sites ne génèrent pas beaucoup de trafic et n'a pas donc pas besoin d'être lourd. 
* Les informations ne sont pas sensibles mais doit quand même disposer d'une sécurité classique. 
* L'avenir peut amener la société à évoluer et donc le serveur Web doit être évolutif.
* Il n'y a pas de contraintes de prix mais moins la solution est onéreuse mieux c'est. 
* Il faut que le serveur web mette à disposition des solution de monitoring. 
* Le système d'exploitation doit être compatible avec le plus grand nombre.
 

### Choix des différentes solutions software

#### 📍Apache http server project
> Représente 40.03% du marché en 2023 [(18)](https://fr.hostadvice.com/marketshare/server/)

- **Performance[(25)](https://httpd.apache.org/docs/2.4/fr/misc/perf-tuning.html)** : La version 2.x comporte des optimisations permettant d'améliorer le débit du serveur et sa personnalisation. La plupart de ces améliorations sont activées par défaut.

- **Système d'exploitation** [(6)](https://en.wikipedia.org/wiki/Apache_HTTP_Server) : Le serveur HTTP Apache tourne sous Microsoft Windows et type Unix

- **Sécurité** [(7)](https://httpd.apache.org/docs/2.4/misc/security_tips.html) : Le serveur HTTP Apache a une bonne réputation en matière de sécurité mais on peut trouver certains problèmes c'est pour ça qu'il faut se tenir informé des mises à jour.

- **Facilité d'administration** [(8)](https://httpd.apache.org/docs/2.4/fr/getting-started.html) : Apache HTTP Server met a disposition des journaux afin d'identifier les problèmes de sécurités. 

- **Evolutivité** [(3)](https://www.twaino.com/definition/s/serveur-web/) : Apache HTTP Server peut utiliser des modules afin de repartir les charges sur un ensemble de serveur. 

- **Coût** [(10)](https://httpd.apache.org) : Apache HTTP Server est un logiciel serveur web open-source et gratuit.

#### 📍 Nginx 
> Représente 28.35% du marché en 2023 [(18)](https://fr.hostadvice.com/marketshare/server/)

- **Performance** [(12)](https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/#:~:text=Nginx%20est%20conçu%20pour%20offrir,traitées%20dans%20un%20seul%20thread.) : Nginx est réputé pour ses performances élevées grâce à son modèle asynchrone et événementiel.

- **Système d'exploitation** [(13)](https://en.wikipedia.org/wiki/Nginx) :  Nginx est soutenu par BSD variants, HP-UX, IBM AIX, Linux, macOS, Solaris, Microsoft Windows 

- **Sécurité** [(14)](https://geekflare.com/fr/nginx-webserver-security-hardening-guide/) : Nginx permet de prendre en charge des fonctionnalité de sécurité tel que la mise en place d'un certificat SSL/TLS et l'implémentation d'un Waf... . 


- **Facilité d'administration** [(15)](https://fr.linux-console.net/?p=5828#gsc.tab=0) :  NGINX écrit ses événements dans deux types de journaux : le journal des erreurs et le journal des accès. Les journaux peuvent gagner du temps et des efforts dans le processus de débogage.

- **Evolutivité** [(16)](https://upcloud.com/resources/tutorials/configure-load-balancing-nginx): Nginx gère l'équilibrage des charges est un excellent moyen de faire évoluer votre application et d'augmenter ses performances et sa redondance.

- **Coût** [(17)](https://www.nginx.com) : Nginx possède une version open source gratuite, et une version Nginx Plus qui offre des fonctionnalités avancées. 


#### 📍 Lighttpd
> Représente 0.11% du marché en 2023 [(18)](https://fr.hostadvice.com/marketshare/server/)

- **Performance** [(19)](https://fr.wikipedia.org/wiki/Lighttpd) : Sa rapidité vient du fait qu'il a une plus petite empreinte mémoire que d'autres serveurs HTTP ainsi qu'une gestion intelligente de la charge CPU. 

- **Système d'exploitation** [(19)](https://fr.wikipedia.org/wiki/Lighttpd) :  Lighttpd tourne sous les types Unix.

- **Sécurité**  [(21)](https://redmine.lighttpd.net/projects/lighttpd/wiki/Docs_SSL): Lighttpd est régulièrement mis à jour et les version mortes sont marquées comme EOL -> End-Of-Life. Mise en place de SSL/TLS et d'autres configurations de sécurisations... 

- **Facilité d'administration** [(22)](https://ciksiti.com/fr/chapters/9865-parse-lighttpd-access-log) : Lighttpd permet de configurer le niveau de détails des informations dans les journaux. La méthode de journalisation configurable pour divers besoins et scénarios.

- **Evolutivité** : Lighttpd peut être configuré pour gérer une charge élevée de manière efficace. 

- **Coût** [(23)](https://boowiki.info/art/logiciel-multi-plateformes/lighttpd.html) : Lighttpd est logiciel libre et open Source (gratuit)

>Conclusion :  
La documentation des trois solutions révèle que les 3 solutions apportent des  avantages globalement similaire. Malheureusement lighttpd en plus de sa faible représentation sur le web ( -> faible documentation et faible communauté), ne tourne que sur des types Unix ce qui est restrictif. 



## Comparatif [(24)](https://www.twaino.com/blog/creation-site-web/serveur-apache/)

-> Apache est compatible avec Windows et Linux, alors que Nginx n’atteint toujours pas une synchronisation idéale avec Windows.   
-> Apache utilise des méthodes conventionnelles basées sur des fichiers pour gérer le contenu statique et le contenu dynamique alors que Nginx n’a pas la capacité de rendre le contenu dynamique de manière native. 
-> Nginx utilise mieux le processeur et de la mémoire qu'Apache.   
-> Nginx est traite plus rapidement les requêtes que Apache.  
-> Nginx à un niveau de sécurité élevé par rapport à Apache, car Nginx ne permet pas de distribuer l’accès aux paramètres de niveau répertoire à un utilisateur individuel.  


## Choix de la technologies

### 🔎 Pourquoi Apache Web Server ?

Malgré ses nombreuses qualité, Nginx semble tout indiqué pour des sites avec beaucoup de trafic et de requêtes, ce qui n'est pas le cas de WoodyToys.  

Nous avons donc décider d'utiliser Apache Web Server pour notre serveur web car:  

 ✓ Notre client possède un site dynamique et statique ce qui fait que Apache est le plus adéquat puisqu'il gère bien les deux.   
✓ Apache est supporté par tous les os ce qui permettra de l'implémenter facilement dans l'instante de la société.     
✓ C'est un open source ce qui réduit grandement le coût du développement.   
✓ Apache est aussi connu pour sa stabilité et sa fiabilité de part ses années d'expériences et son déploiement à grande échelle ce qui fait qu'il a été mis à l'épreuve.En plus, l'Apache Software Foundation (ASF), qui gère le développement open source du serveur web Apache, a créé des procédures et des techniques structurées pour des groupes de développeurs open source de collaboration ce qui rajoute de la stabilité Apache. [(5)](http://ordinateurgamers.blogspot.com/2012/10/pourquoi-choisir-apache-comme-serveur.html)  
✓ Apache Web Server dispose d'une configuration pour gérer un serveur reverse-proxy qui pourra être placé en frontal du serveur web afin d'optimiser la sécurité sur celui-ci étant donné que des accès depuis l'extérieur seront fréquents sur les sites web de l'entreprise.  

Malgré tous ces points positifs Apache a deux désavantages qui auront peu d'impacts sur le projet.  

✗ Il rencontre quelques soucis lors d'un trafic très élevé sur le site web, mais dans notre cas, le trafic ne sera pas aussi important que pour générer un tel problème.  
✗ Apache possède tellement d'options de configuration, qu'une sur-configuration pourrait mener à des failles dans la sécurité. Nous tâcherons de limiter nos configuration au nécessaire pour éviter ce problème.   
 
# ⚙️ Eléments de configuration 

## Site Statique 

* [ ] Télécharger Docker     
* [ ] Créer une image Apache dans docker avec ses fichiers de configuration
* [ ] Placer le serveur dans la DMZ   
* [ ] Lui donner un script HTML à lancer 
* [ ] Configurer l'iptables 
* [ ] Se rendre sur l'URL du site   
* [ ] Le site vitrine apparait   

## Site Dynamique  

* [ ] Télécharger Docker     
* [ ] Créer une image Apache dans docker avec ses fichiers de configuration    
* [ ] Le lier à une base de donner 
* [ ] Placer le serveur dans la DMZ    
* [ ] Lui donner un script PHP à lancer et des requête à la base de donnée
* [ ] Configurer l'iptables   
* [ ] Se rendre sur l'URL du site       
* [ ] Le site apparait et affiche les différents produits stockés dans la base de donnée 

## Site ERP 

* [ ] Télécharger Docker     
* [ ] Créer une image Apache dans docker avec ses fichiers de configuration  
* [ ] Placer le serveur dans la DMZ   
* [ ] Le lier à une base de donner   
* [ ] Lui donner un script PHP à lancer et des requête à la base de donnée  
* [ ] Configurer l'iptables 
* [ ] Se rendre sur l'URL du site       
* [ ] Le site apparait et interagit entre la base de donnée et l'utilisateur
      

# Intégration du service 
Les deux sites doivent se trouver dans la DMZ pour pouvoir être accessible depuis l'extérieur afin d'être consulté par des clients, et le site ERP doit être placé à l'intérieur de Secured Zone pour qu'elle ne soit accessible que depuis l'intranet. 

# Bibliographie

[1] La rédaction de ZDNet.fr ["5 serveurs web open source"] (https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.html ) 17 mars 2022 (consulté le 1 juin 2023)

[2] auteur non précisé [" Web Servers List "](https://www.webdevelopersnotes.com/web-servers-list) sans date ( consulté le 1 juin 2023)

[3] Alexandre Marotel ["DÉFINITION SERVEUR WEB"] (https://www.twaino.com/definition/s/serveur-web/) sans date ( consulté le 1 juin 2023) 

[4] Susan Sales Harkins et Martin W.P. Reid ["Comment choisir un serveur d'applications web"](https://www.zdnet.fr/actualites/comment-choisir-un-serveur-d-applications-web-2124999.htm)24 Mai 2002 ( consulté le 1 juin 2023)

[6] auteur non précisé ["Apache_HTTP_Server"](https://en.wikipedia.org/wiki/Apache_HTTP_Server) sans date ( consulté le 1 juin 2023)

[7] auteur non précisé ["Conseils sur la sécurité"](https://httpd.apache.org/docs/2.4/misc/security_tips.html) sans date ( consulté le 1 juin 2023)

[8] auteur non précisé ["Pour démarrer"](https://httpd.apache.org/docs/2.4/fr/getting-started.html)sans date ( consulté le 1 juin 2023)

[10] auteur non précisé ["The Number One HTTP Server On The Internet"](https://httpd.apache.org/)sans date ( consulté le 1 juin 2023) 

[12] auteur non précisé ["Qu’est-ce que Nginx ? Qu’est-ce que c’est et comment ça marche"](https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/#:~:text=Nginx%20est%20conçu%20pour%20offrir,traitées%20dans%20un%20seul%20thread) 11 février 2022 ( consulté le 1 juin 2023)

[13] auteur non précisé ["Nginx"](https://en.wikipedia.org/wiki/Nginx)sans date ( consulté le 1 juin 2023)

[14] Chandan Kumahttps ["Guide de sécurité et de renforcement du serveur Web Nginx"](https://geekflare.com/fr/nginx-webserver-security-hardening-guide/) 6 septembre 2022 ( consulté le 1 juin 2023)

[15] auteur non précisé ["Journaux d'accès et journaux d'erreurs NGINX"](https://fr.linux-console.net/?p=5828#gsc.tab=0)sans date ( consulté le 1 juin 2023)

[16] Janne Ruostemaa ["How to configure load balancing using Nginx"](https://upcloud.com/resources/tutorials/configure-load-balancing-nginx) 24 mai 2023 ( consulté le 1 juin 2023)

[17] auteur non précisé ["Improve the Performance, Reliability, and Security of Your Applications"](https://www.nginx.com/) sans date ( consulté le 1 juin 2023)

[18] auteur non précisé ["Parts de marché des serveurs web dans le monde en 2023"](https://fr.hostadvice.com/marketshare/server/) 2023 ( consulté le 1 juin 2023)

[19] auteur non précisé ["lighttpd"](https://fr.wikipedia.org/wiki/Lighttpd) sans date ( consulté le 1 juin 2023)

[21] auteur non précisé ["Secure HTTP"](https://redmine.lighttpd.net/projects/lighttpd/wiki/Docs_SSL) janvier 2023 ( consulté le 1 juin 2023)

[22] auteur non précisé ["Analyser Lighttpd acess.log"](https://ciksiti.com/fr/chapters/9865-parse-lighttpd-access-log) 13 décembre 2021 ( consulté le 1 juin 2023)

[23] auteur non précisé ["LIGHTTPD"](https://boowiki.info/art/logiciel-multi-plateformes/lighttpd.html) sans date ( consulté le 1 juin 2023)

[24] Alexandre MAROTEL ["SERVEUR APACHE : GUIDE COMPLET POUR DÉBUTANT"](https://www.twaino.com/blog/creation-site-web/serveur-apache/) sans date ( consulté le 1 juin 2023)

[25] auteur non précisé ["Optimisation des performances d'Apache"](https://httpd.apache.org/docs/2.4/fr/misc/perf-tuning.html) sans date ( consulté le 1 juin 2023)



# Utilisation de chatGPT 

Dans le cadre de mon analyse j'ai recours à ChatGPT dans la recherche d'une liste exhaustive des critères de choix d'un serveur Web. Malgré le fait que sa formation dans le domaine de l'informatique et de la technologie,se soit  arrêtée en septembre 2021,je peux dire que la liste ne comprend que des éléments viables en me basant sur mes connaissances. Une recherche complémentaire à été effectuer afin d'avoir une double validation mais je n'ai pu trouver qu'une validation que pour 5 point des 8. 









