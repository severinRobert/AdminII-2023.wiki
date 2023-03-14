🖋 _**Réalisé par : Gaëtan Crabeels**_
# Besoins Techniques
Le projet nécessite un hébergement cloud afin de pouvoir proposer ses différents services à distance.
De plus, cet hébergement cloud devra être flexible afin de migrer facilement en cas de changement de fournisseur.

Ce service proposera donc un accès, grâce au protocole HTTPS, aux différentes fonctionnalités logées dans les containers Docker.<br>
Utilisable via Azure CLI.

# Solutions d'hébergement possibles

## Conteneurs gérés
Tout d'abord, parlons des différents services cloud tels que Amazon Elastic Container Service (ECS), Google Kubernetes Engine (GKE), Microsoft Azure Kubernetes Service (AKS) et DigitalOcean Kubernetes qui offrent des plateformes de conteneurs gérées et prennent en charge Docker.<br>

Ils permettent la gestion de l'infrastructure (sécurité, échelle, disponibilité)<br>
Ils sont légers, portables, rapides à mettre en place et faciles d'utilisation.<br>
[1]


## Service de machine virtuelle
Les services de machine virtuelle (VM) tels que Amazon Elastic Compute Cloud (EC2), Google Compute Engine (GCE), Microsoft Azure Virtual Machines, et DigitalOcean Droplets permettent également de déployer des conteneurs Docker. Cependant, il faudra gérer soi-même l'infrastructure sous-jacente.

Ils sont flexibles et compatibles, personnalisables et très sécurisés dû à l'isolation<br>[2]

## Service serverless
Amazon Web Services (AWS) avec AWS Lambda, Google Cloud Platform avec Cloud Functions, et Microsoft Azure avec Azure Functions.<br>

Ils s'adaptent en fonction de nos besoins, réduisant ainsi les ressources allouées et de ce fait le coût engendré, la maintenance est confiée au fournisseur du service et est rapide à mettre en place.<br>[3]
## Comparatif

| Solution| Protocole | Avantages | Inconvénient | 
|---|---|---|---|
| Conteneurs gérés| TCP, SSH, HTTP/HTTPS|Gestion contrôlée/Portable/Léger/Rapide|Service Cloud imposé|
| Service de VM | TCP, DNS, SSH, HTTP/HTTPS|Flexibilité/Compatibilité/Personnalisable/Sécurité renforcée(Isolation)|Lourd et coûteux/Mise à l'échelle difficile|
| Service serverless| WebSocket, MQTT, HTTP/HTTPS|Évolutivité/Adaptation du coût/Maintenance prise en charge/Déploiement rapide|Dépendance Fournisseur/Coût Imprévus/Limitations techniques|

## Choix technologique
Nous avons choisi d'utiliser un service serverless, Azure Container Instances.<br>
Ce choix est justifié par sa rapidité, facilité d'utilisisation et sa compatibilité avec de nombreuses applications et frameworks(Docker, Kubernetes)<br>
De plus pour l'aspect durable, les services serverless permettent un coût adapté à la consommation, utile pour le côté durable et financier, mais également une évolutivité en fonction de la croissance de l'entreprise.

Notre service a également soutenu la cause écologique car Microsoft a annoncé qu'ils atteindraient un bilan carbone nul d'ici 2030 et ont lancé un programme pour aider les clients à réduire leur propre empreinte carbone. Ils ont également lancé un programme d'achat d'énergie renouvelable pour alimenter leurs centres de données.



# Eléments concernant la sécurité 
-Utilisation nécessaire d'un VPN pour avoir une connexion sécurisé<br>
-Mise en place d'une authentification forte pour chaque utilisateur en veillant à restreindre les droits au maximum<br>
-Maintenance des logiciels de sécurité (Fire-wall, anti-malware etc..)<br>
# Intégration du service
Mise en place du service d'hébergement Cloud via un service de type serverless: Azure Container Instances

# Sources
* https://www.hpe.com/be/fr/what-is/containers.html[1]
* https://www.group-dis.com/blog/loffre-cloud/la-vm-principes-et-avantages [2]
* https://www.softfluent.fr/blog/serverless-cloud [3]