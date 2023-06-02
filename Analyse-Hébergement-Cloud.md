🖋 _**Réalisé par : Gaëtan Crabeels**_
# Besoins techniques
Le projet nécessite un hébergement de container Docker sur le cloud afin de proposer ses différents services à distance.<br>
De plus, cet hébergement cloud devra être flexible afin de migrer facilement en cas de changement de fournisseur.<br>
<br>
Nous devrons choisir en fonction des besoins du projet si un serveur pour l'entièreté des services suffira ou s'il faudra en attribuer un par service.
Il est également nécessaire de se renseigner sur le prix que cela va coûter voir si des options sont gratuites.<br>

Certains de nos services devront être accessibles depuis l'extérieur du réseau de l'entreprise, il faudra donc assurer la sécurité de notre client.

# Besoins fonctionnelles
Hébergement des services web, mail et DNS sur le cloud.<br>

Nos choisirons aussi un service proposant une bonne disponibilité car les services seront utilisés régulièrement.<br>

Le service choisi devra être flexible pour pouvoir s'adapter à l'évolution de l'entreprise.


# Solutions d'hébergement possibles
Pour le coté hébergement plusieurs options s'offrent à nous en prenant en compte le prix, la sécurité, la disponibilité, la flexibilité et l'administration possible du service.

## Infrastructure as a Service (IaaS)
IaaS fournit une infrastructure de base composée de ressources virtuelles, telles que des machines virtuelles, des serveurs, du stockage et des réseaux.
Il offre un contrôle total sur l'infrastructure, permettant aux utilisateurs de configurer et de gérer les ressources selon leurs besoins.
Les utilisateurs sont responsables de l'installation et de la configuration des systèmes d'exploitation, des applications et des logiciels sur l'infrastructure.
Il offre une grande flexibilité et extensibilité, permettant de créer des environnements personnalisés.
Exemples d'IaaS : Amazon Web Services (AWS), Microsoft Azure, Google Cloud Platform, Digital Ocean.
## Platform as a Service (PaaS)
PaaS fournit une plateforme complète pour le développement, le déploiement et la gestion d'applications.
Il offre un environnement de développement prêt à l'emploi, avec des outils, des bibliothèques et des frameworks préconfigurés.
Nous pouvons donc nous concentrer sur le développement du projet sans se soucier de la gestion de l'infrastructure sous-jacente.
Les fonctionnalités de mise à l'échelle automatique sont souvent incluses pour gérer la demande des applications.
Exemples de PaaS : Heroku, Google App Engine, Microsoft Azure App Service.
## Software as a Service (SaaS)
SaaS fournit des applications prêtes à l'emploi, accessibles via Internet, sans nécessiter d'installation ou de configuration côté utilisateur.
Les applications SaaS sont hébergées et gérées par le fournisseur de services cloud.
Les utilisateurs peuvent accéder aux applications via des interfaces web ou des clients spécifiques.
Les mises à jour et la maintenance du logiciel sont gérées par le fournisseur de services.
Exemples de SaaS : Salesforce, Google Workspace, Dropbox.

## Conclusion
En résumé, PaaS est axé sur le développement et le déploiement d'applications, IaaS offre une infrastructure de base personnalisable et SaaS propose des applications prêtes à l'emploi via Internet.


## Comparatif

|Solution|Prix|Personnalisation<br>[4][5]|Flexibilité<br>[4][5]|Sécurité<br>[4][5]|Disponibilité<br>[4][5]|
|---|---|---|---|---|---| 
| IaaS (ex:Digital Ocean) |120€/an [1]|Haute|Haute|Haute (VPS)|Suffisante|
| PaaS (ex:Microsoft Azure App Service)|50,81€/mois avec 12 mois gratuits [2]|Moyenne|Haute|Haute|Haute|
| SaaS (ex:Google Workspace)|69€/an [3]|Basse|Faible|Moyenne|Haute|


## Choix technologique
Nous avons choisi d'utiliser un service IaaS à savoir Digital Ocean.<br>

Ce choix se justifie par le fait que Digital Ocean possède une documentation fournie et variée.
Nous utiliserons le VPS afin d'avoir une connexion sécurisé pour l'entreprise.
De plus sa politique de tarification est transparente: nous ne paions que pour ce que nous consommons.<br>
Nous avons également besoin de son évolutivité et de sa diversité, à travers les différentes configurations possibles nous pourrons choisir celle qui convient le mieux à notre entreprise, afin de posséder une personnalisation et administration de notre réseau optimal.
Nous pourrons, en cas de problème, également bénéficier du support d'une communauté active.


# Sources
* [1] Frédéric C., (https://www.creatorpjs.com/fr/digital-ocean.html), 15 février 2022, consulté le 29 Mai 2023
* [2] Microsoft, (https://azure.microsoft.com/fr-fr/pricing/calculator/), consulté le 29 Mai 2023
* [3] Google Support, (https://support.google.com/a/answer/1247364), consulté le 29 Mai 2023
* [4] Leanix, (https://www.leanix.net/fr/wiki/saas/iaas-vs-paas-vs-saas), 2023, consulté le 29 Mai 2023
* [5] Cloudmeb, (https://cloudmeb.com/resource/saas-vs-paas-vs-iaas-quelle-est-la-difference-et-comment-choisir/?lang=fr), 2022, consulté le 29 Mai 2023
