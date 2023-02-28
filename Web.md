🖋 _**Réalisé par : Cécile Bonnet**_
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


# Solutions Possibles 

* **NGINX** 

Serveur web open source populaire qui inclut également un serveur proxy IMAP/POP3. Il est utilisé par 7.5% des domaines dans le monde. Connu pour ses grandes performances, stabilité et configuration simple, NGINX n'utilise presque pas de ressource. 

* **APACHE Web Server**  
 
 
Le plus populaire et open source serveur web dans le monde. Développé par Apache Software Foundation. Le serveur web Apache peut être installé sur presque tous les systèmes d'opération comme Linux, Unix, Windows, Mac OS X et plus. Presque 60% des serveurs web tournent sous APACHE web serveur. 

* **Lighttpd Web Server**

Lighttpd Web Server est gratuit et opensource qui est spécifiquement utile pour les applications qui nécessitent une grande rapidité.
C'est un serveur très économique en ressources. Utilisé nativement sous Linux/Unix mais peut aussi être installé sous Windows.

## Comparatif
| Solution| OS | Avantages | inconvénient | 
|---|---|---|---|
|APACHE Web Server|Tourne sur presque tous les OS|Stable<br>  Fiable<br>  Déploie régulièrement des MAJ<br> Large communauté et donc large documentation| Problème lors d'un trafic trop élevé <br> La sur-configuration peut mener à des failles de sécurités|
|Lighttpd Web Server| UNIX/Linux et Windows|Faible consommation de la RAM donc plus efficace<br> Possède de nombreuses fonctionnalitées| Faible communauté et donc faible documentation<br> Manque de modules personnalisables et de fonctionnalités avancés <br> Faible performances pour des sites à plus large trafic|
|NGINX|Presque tous les OS mais l'installation sur Windows peut entrainer des limitations|Le plus fiable en therme d'évolutivité et de vitesse <br> Traite de nombreuses requêtes simultanément(architecture asynchrone et événementielle)<br> Bonne gestion de l'évolution du trafic<br> |Peu d’hébergeurs offrent la prise en charge de Nginx<br>Communauté moins développée et donc faible documentation<br>Une moins bonne option pour servir du contenu dynamique|
## Choix de la technologies
### Pourquoi Apache Web Server ?

Nous avons décider d'utiliser Apache Web Server pour notre serveur web car premièrement c'est le serveur web le plus utilisé dans le monde, son potentiel n'est donc plus à démontrer. Mais ce n'est pas tout, Apache est avant tout open source, même dans le domaine commerciale ce qui réduira grandement le coût du développement. Apache se dit aussi très stable et fiable et qui déploie régulièrement des mises à jours et des correctifs de sécurité. Il fonctionne tout aussi bien sur Windows que sur Unix (nous sommes sous Unix dans notre cas). Et dernière chose, Apache Web Server possède une très grande communauté, il n'est donc pas difficile de trouver de la documentation / de l'aide sur ce que l'on veut.
Malgré tous ces points positifs Apache a quelques désavantages (qui n'auront que très peu d'impacts sur le projet). Il rencontre quelques soucis lors d'un trafic très élevé sur le site web, mais dans notre cas, le trafic ne sera pas aussi important que pour générer un tel problème. Et enfin, Apache possède tellement d'options de configuration, qu'une sur-configuration pourrait mener à des failles dans la sécurité. Nous tâcherons de limiter nos configuration au nécessaire pour éviter ce problème. 
Enfin, Apache Web Server dispose d'une configuration pour gérer un serveur reverse-proxy qui devra être placé en frontal du serveur web afin d'optimiser la sécurité sur celui-ci étant donné que des accès depuis l'extérieur seront fréquents sur les sites web de l'entreprise.
 
# Eléments de configuration 
# Intégration du service 
Les deux sites doivent se trouver dans la DMZ pour pouvoir être accessible depuis l'extérieur afin d'être consulté par des clients, et le site ERP doit être placé à l'intérieur de Secured Zone pour qu'elle ne soit accessible que depuis l'intranet. 
# Sources

_https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.html_

_http://www.ordinateur.cc/r%C3%A9seaux/Autre-R%C3%A9seaux-informatiques/78896.html_

_https://fr.wikipedia.org/wiki/Serveur_web_

_https://www.webdevelopersnotes.com/web-servers-list_

_https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/#Les-avantages-et-inconvenients-dApache_

_https://www.tecmint.com/best-open-source-web-servers/_  

_https://www.elegantthemes.com/blog/wordpress/lighttpd-web-server_  

_https://www.opportunites-digitales.com/guide-complet-du-serveur-nginx/_

