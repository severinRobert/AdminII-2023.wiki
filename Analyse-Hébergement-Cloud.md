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

|Solution|Prix|Personnalisation|Flexibilité|Sécurité|Disponibilité|
|---|---|---|---|---|---| 
| IaaS (ex:Digital Ocean) |120€/an [1]|Haute|Haute|Haute (VPS)|Suffisante|
| PaaS (ex:Microsoft Azure App Service)|50,81€/mois avec 12 mois gratuits [2]|Moyenne|Haute|Haute|Haute|
| SaaS (ex:Google Workspace)||||||

Ressources pour la comparaison :
[Comparaison IaaS, Paas, SaaS](https://www.leanix.net/fr/wiki/saas/iaas-vs-paas-vs-saas)

## Choix technologique
Nous avons choisi d'utiliser un service serverless, Azure Container Instances.<br>
Ce choix se justifie grâce à l'isolation des containers rajoutant une couche de sécurité, sa compatibilité avec de nombreuses applications et frameworks(Docker, Kubernetes)<br>
De plus, les technologies serverless promettent une flexibilité importante de leurs services, une grande facilité de déploiement(Une seule commande suffit à déployer un container).
Pour l'aspect durable, les services serverless permettent un coût adapté à la consommation, utile pour le côté durable et financier, mais également une évolutivité en fonction de la croissance de l'entreprise.

Notre service a également soutenu la cause écologique car Microsoft a annoncé qu'ils atteindraient un bilan carbone nul d'ici 2030 et ont lancé un programme pour aider les clients à réduire leur propre empreinte carbone. Ils ont également lancé un programme d'achat d'énergie renouvelable pour alimenter leurs centres de données.


# Sources
* [1] Frédéric C., https://www.creatorpjs.com/fr/digital-ocean.html, 15 février 2022, consulté le 29 Mai 2023
* [2] Microsoft https://azure.microsoft.com/fr-fr/pricing/calculator/, consulté le 29 Mai 2023
* [3] Adam Bertram, https://www.techtarget.com/searchcloudcomputing/answer/Choose-the-right-Google-Cloud-serverless-service, 22 Mars 2021, consulté le 15 Mars 2023
* [4] Ana Novokmet, https://fr.libelle.com/blog/serverless-computing-aws-lambda/, 25 Novembre 2021, consulté le 15 Mars 2023

