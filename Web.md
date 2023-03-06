🖋 _**Réalisé par : Cécile Bonnet**_

***

# Besoins Techniques 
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

## Qu'est ce que le **Green Web Hosting** ? [(11)](https://www.doteasy.com/web-hosting-articles/what-is-green-web-hosting.cfm)

L'hébergement web est très énergievore, entre l'hébergement en lui même, le système de refroidissement, les sécurités 24/7... et tout cela à un impact négatif sur l'environnement. Le **Green Web Hosting** à pour but de trouver des sources d'énergies renouvelable pour alimenter les data center. 

### Quels sont les meilleurs hébergeurs verts en 2023 ? 

 ####   **PlanetHoster** [(13)](https://www.leptidigital.fr/hebergement-web/alternative-planethoster-29355/)

Actuellement le meilleur sur le marché français en therme de performance et de et d'écologie. 
 
<u>Comment ?</u>
  * Le DataCenter Canadien et le système de refroidissement est alimenté à 100% grâce à un barrage hydraulique  et le DataCenter Français ne tourne qu'avec des énergie renouvelables. 
  * Dans les bureaux, l'entreprise tente également de réduire son impact environnemental.   

<u>Inconvénients</u>
  * Ne répond pas à tous les besoins car ne propose que deux variétés d'offres  
  * N'a pas un prix d'entrée aussi attractif que ses concurrents.  

 #### **Infomaniak** [(13)](https://lesmakers.fr/infomaniak/)

C'est l'un des meilleurs hébergements web suisse qui prend énormément d'engagement vert. 

<u>Comment ?</u>
   * Ils utilisent 100% d'énergies renouvelables ( 40% d'énergie verte et 60% d'énergie hydraulique)
   * Les dataCenter utilisent l'air extérieur pour le refroidissement 
   * Compensation à 200% des émissions de CO2
   * Certification ISO 50001  sur le Management de l’énergie

<u>Inconvénients</u>
   * Optimisé World Press et Thème Word Press offert (Ce n'est pas le cas de notre client qui va payer pour des fonctionnalités qu'il n'utilisera pas. 
   * Nombre de visiteur mensuels limité 

Les solutions proposées sont payantes et peuvent présenter des inconvénients qui ne sont pas rencontrés par les solutions classiques. 

***

# Solutions Possibles [(2)](https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.html) [(6)](https://www.webdevelopersnotes.com/web-servers-list)

* **NGINX** [(1)](https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/)

Serveur web open source populaire qui inclut également un serveur proxy IMAP/POP3. Il est utilisé par 7.5% des domaines dans le monde. Connu pour ses grandes performances, stabilité et configuration simple, NGINX n'utilise presque pas de ressource. 

* **APACHE Web Server** [(3)](https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/#Les-avantages-et-inconvenients-dApache) [(5)](http://www.ordinateur.cc/r%C3%A9seaux/Autre-R%C3%A9seaux-informatiques/78896.html) 
 
 
Le plus populaire et open source serveur web dans le monde. Développé par Apache Software Foundation. Le serveur web Apache peut être installé sur presque tous les systèmes d'opération comme Linux, Unix, Windows, Mac OS X et plus. Presque 60% des serveurs web tournent sous APACHE web serveur. 

* **Lighttpd Web Server**  [(4)](https://www.elegantthemes.com/blog/wordpress/lighttpd-web-server)

Lighttpd Web Server est gratuit et opensource qui est spécifiquement utile pour les applications qui nécessitent une grande rapidité.
C'est un serveur très économique en ressources. Utilisé nativement sous Linux/Unix mais peut aussi être installé sous Windows.

## Comparatif [(7)](https://www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/) [(8)](https://www.freelancinggig.com/blog/2017/05/25/lighttpd-vs-nginx-need-know/) [(9)](https://stackshare.io/stackups/apache-httpd-vs-lighttpd) [(10)](https://detechter.com/the-battle-of-the-web-servers-apache-vs-nginx-vs-lighttpd-2/)
| Solution| OS | Avantages | inconvénient | 
|---|---|---|---|
|APACHE Web Server|Tourne sur presque tous les OS|* Stable <br>  * Fiable <br>  * Déploie régulièrement des MAJ <br> * Large communauté et donc large documentation| * Problème lors d'un trafic trop élevé <br> * La sur-configuration peut mener à des failles de sécurités|
|Lighttpd Web Server| UNIX/Linux et Windows|* Faible consommation de la RAM donc plus efficace<br> * Possède de nombreuses fonctionnalitées| * Faible communauté et donc faible documentation<br> * Manque de modules personnalisables et de fonctionnalités avancés <br> * Faible performances pour des sites à plus large trafic|
|NGINX|Presque tous les OS mais l'installation sur Windows peut entrainer des limitations|* Le plus fiable en therme d'évolutivité et de vitesse <br> * Traite de nombreuses requêtes simultanément(architecture asynchrone et événementielle)<br> * Bonne gestion de l'évolution du trafic<br> |* Peu d’hébergeurs offrent la prise en charge de Nginx<br>* Communauté moins développée et donc faible documentation<br>* Une moins bonne option pour servir du contenu dynamique|
## Choix de la technologies
### Pourquoi Apache Web Server ?

Nous avons décider d'utiliser Apache Web Server pour notre serveur web car en plus d'être le serveur web le plus utilisé dans le monde c'est un open source ce qui réduira grandement le coût du développement. Apache est aussi connu pour sa stabilité et sa fiabilité. En raison de sa grande utilisation, il déploie régulièrement des mises à jours et des correctifs de sécurité mais possède également une grande communauté ce qui facilite l'accès à la documentation.  Il fonctionne tout aussi bien sur Windows que sur Unix (nous sommes sous Unix dans notre cas).   

Malgré tous ces points positifs Apache a deux désavantages qui auront peu d'impacts sur le projet. Il rencontre quelques soucis lors d'un trafic très élevé sur le site web, mais dans notre cas, le trafic ne sera pas aussi important que pour générer un tel problème. Et enfin, Apache possède tellement d'options de configuration, qu'une sur-configuration pourrait mener à des failles dans la sécurité. Nous tâcherons de limiter nos configuration au nécessaire pour éviter ce problème. 
Enfin, Apache Web Server dispose d'une configuration pour gérer un serveur reverse-proxy qui devra être placé en frontal du serveur web afin d'optimiser la sécurité sur celui-ci étant donné que des accès depuis l'extérieur seront fréquents sur les sites web de l'entreprise.
 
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
* [ ] Le site apparait et interagit entre la base de donnée et l'utilisateur     

# Intégration du service 
Les deux sites doivent se trouver dans la DMZ pour pouvoir être accessible depuis l'extérieur afin d'être consulté par des clients, et le site ERP doit être placé à l'intérieur de Secured Zone pour qu'elle ne soit accessible que depuis l'intranet. 
