🖋 _**Réalisé par : Gaëtan Crabeels**_
# Besoins techniques
Le projet nécessite un hébergement cloud afin de pouvoir proposer ses différents services à distance.
De plus, cet hébergement cloud devra être flexible afin de migrer facilement en cas de changement de fournisseur.

Ce service proposera donc un accès sécurisé, grâce au protocole HTTPS, aux différentes fonctionnalités logées dans les containers Docker, utilisable via Azure CLI.
# Besoins fonctionnelles
1. Migration des différents containers Docker en l'équivalent Cloud
2. Sécurisation de la connexion via un VPS ou grâce aux fonctionnalités proposées par le service d'hébergement
3. Disponibilité du service Cloud
4. Flexibilité adaptée aux besoins de l'entreprise
5. Performance des services de l'entreprise
6. Coût adapté à l'utilisation du service par l'entreprise

# Solutions d'hébergement possibles

## Conteneurs gérés
Tout d'abord, parlons des différents services cloud tels que Amazon Elastic Container Service (ECS), Google Kubernetes Engine (GKE), Microsoft Azure Kubernetes Service (AKS) et DigitalOcean Kubernetes qui offrent des plateformes de conteneurs gérées et prennent en charge Docker.<br>

Les différents services permettent un déploiement sur les différents OS connus (Linux, Windows, etc.)<br>
Ils sont évolutifs, ce qui permettra à l'entreprise une expension progressive sans engendrer de problème.<br>

Ils prennent également en charge la gestion de l'infrastructure et les serveurs: Provisionnement des serveurs, Gestion des clusters et l'orchestration, etc.
Permettant ainsi à l'utilisateur de se concentrer uniquement sur la gestion des ressources mémoires et CPU allouées à l'application.


[1]


## Service de machine virtuelle
Les services de machine virtuelle (VM) comme Google Compute Engine (GCE), Microsoft Azure Virtual Machines, et DigitalOcean Droplets permettent également de déployer des conteneurs Docker. Cependant, il faudra gérer soi-même l'infrastructure sous-jacente.

Ils permettent à l'utilisateur d'avoir un temps de fonctionnement et une disponibilité frôlant la perfection (99.99% du temps), permettant ainsi un bon référencement par les moteurs de recherches et une réduction des pertes de clients.
Ils assurent également une disponibilité du site même pendant les maintenances et mises à jour.

Grâce à leur réseau étendu de manière mondiale, ils permettent un accès rapide aux utilisateurs.
Comparé aux conteneurs gérés, l'utilisateur devra configurer son infrastructure en fonction de ses besoins, lui demandant d'investir d'avantages de temps dans la configuration de son service Cloud mais lui permettant ainsi une personnalisation plus approfondie en fonction de ses besoins.
Il existe néanmoins des solutions "Click to Deploy" lui permettant de choisir parmi un éventail de préconfiguration d'hébergements.

[2]

## Service serverless
Tels que Amazon Web Services (AWS) avec AWS Lambda, Google Cloud Run et Microsoft Azure avec Azure Functions.<br>

Le principal avantage de ce type de service réside dans le coût adaptatif en fonction des besoins de l'utilisateur.(Avec parfois un paiement à l'inscription unique)
De plus ils sont compatibles avec les différents langages utilisés ou environnements d'éxécution
Ils permettent également l'utilisation d'autres applications intégrées pour la surveillance réseau, l'optimisation ou la sécurité.
Ils prennent en chargent la gesion de l'infrastructure orientant l'attention de l'utilisateur sur la partie "coding".

[3][4]
## Comparatif

| Solution|Infrastructure géré |OS|
|---|---|---|
| Conteneurs gérés|Oui|Windows, Linux|
| Service de VM |Non|Windows(Post 2008), Linux|
| Service serverless|Oui|Indépendant de l'OS, dépendant du langage utilisé|

## Choix technologique
Nous avons choisi d'utiliser un service serverless, Azure Container Instances.<br>
Ce choix se justifie grâce à l'isolation des containers rajoutant une couche de sécurité, sa compatibilité avec de nombreuses applications et frameworks(Docker, Kubernetes)<br>
De plus, les technologies serverless promettent une flexibilité importante de leurs services, une grande facilité de déploiement(Une seule commande suffit à déployer un container).
Pour l'aspect durable, les services serverless permettent un coût adapté à la consommation, utile pour le côté durable et financier, mais également une évolutivité en fonction de la croissance de l'entreprise.

Notre service a également soutenu la cause écologique car Microsoft a annoncé qu'ils atteindraient un bilan carbone nul d'ici 2030 et ont lancé un programme pour aider les clients à réduire leur propre empreinte carbone. Ils ont également lancé un programme d'achat d'énergie renouvelable pour alimenter leurs centres de données.



# Eléments concernant la sécurité 
-Utilisation nécessaire d'un VPN pour avoir une connexion sécurisé<br>
-Mise en place d'une authentification forte pour chaque utilisateur en veillant à restreindre les droits au maximum<br>
-Maintenance des logiciels de sécurité (Fire-wall, anti-malware etc..)<br>

## Intégration de la sécurité au projet 
Une fois finalisé, notre projet contiendra les stocks de woodytoys, des informations confidentielles sur la clientèle ou le personnel de l'entreprise.

Il faut donc que nous prenions en considération les risques de nos choix et les contre-mesures à adopter.

Le risque de DNS spoofing et DNS cache-poisoning est élevé et les conséquences seraient catastrophiques pour l'entreprise.
Nous voulons limiter un maximum les accès non-autorisés sur le réseau de l'entreprise.

Et c'est pour cela que notre DNS passe les test de MXToolsbox et DNSSEC et est maintenu à jour.
De plus nous avons mis en place un système d'authentification décrit plus bas.

# Authentification
Pour accéder à nos fichiers de projet, il faut être un utilisateur approuvé, via une authentification par clef SSH.

Si la vérification échoue, l'utilisateur se verra refuser la connexion.

Pour ajouter un utilisateur privilégié, il faut, une fois connecté, entrer ces lignes dans l'invite de commandes.
```bash
# Créer l'utilisateur
adduser $USER

# Copier la config ssh dans l'utilisateur
cp -r /root/.ssh/ /home/$USER/
chown $USER:$USER /home/$USER/.ssh
chown $USER:$USER /home/$USER/.ssh/authorized_keys

# Mettre l'utilisateur dans le groupe sudo
usermod -aG sudo $USER

# Tester que vous ayez accès à l'utilisateur que vous venez de créer et tester que vous êtes dans le groupe sudo
ssh $USER@$IP
sudo ls

# Supprimer vos accès à l'utilisateur root
rm /root/.ssh/authorized_keys
```

De plus notre DB est isolé sur son propre réseau docker, avec un système de gestion de privilèges pour le droit des utilisateurs.  

# Routage

De plus le projet est constitué de plusieurs sous-réseaux Docker reliés entre-eux grâce à une configuration supplémentaire effectuée grâce à un router.sh affiché ci-dessus

```bash
#!/bin/sh
# This file need to be run as super user to work
DMZ_NET="172.16.0.0/24"
SOA_EXTERNE="172.16.0.2"
WEB="172.16.0.3"
MAIL="172.16.0.4"

DB_NET="10.2.0.0/24"
DB="10.2.0.2"

SECURED_NET="10.0.0.0/24"
SOA_INTERNE="10.0.0.2"

USER_NET="10.1.0.0/24"
ATELIER="10.1.0.2"
COMPTA="10.1.0.3"
DIRECTION="10.1.0.4"
HANGAR="10.1.0.5"


# Connect Mail with the USER network
iptables -I FORWARD -p tcp --match multiport -s $USER_NET -d $MAIL --dports 25,110,143 -j ACCEPT
iptables -I FORWARD -p tcp --match multiport -s $MAIL --sports 25,110,143 -d $USER_NET -j ACCEPT

# Connect Web with the USER network
iptables -I FORWARD -p tcp --match multiport -s $USER_NET -d $WEB --dports 80,443 -j ACCEPT
iptables -I FORWARD -p tcp --match multiport -s $WEB --sports 80,443 -d $USER_NET -j ACCEPT

# Connect Web with the DB
iptables -I FORWARD -p tcp --match multiport -s $WEB -d $DB --dports 3306 -j ACCEPT
iptables -I FORWARD -p tcp --match multiport -s $DB --sports 3306 -d $WEB -j ACCEPT

# DNS
iptables -I FORWARD -p tcp --match multiport -s $USER_NET -d $SOA_INTERNE --dports 53 -j ACCEPT
iptables -I FORWARD -p udp --match multiport -s $USER_NET -d $SOA_INTERNE --dports 53 -j ACCEPT
iptables -I FORWARD -p tcp --match multiport -s $SOA_INTERNE --sports 53 -d $USER_NET -j ACCEPT
iptables -I FORWARD -p udp --match multiport -s $SOA_INTERNE --sports 53 -d $USER_NET -j ACCEPT

```
Grâce à ces réglages, l'entreprise est protégée des intrusions extérieures virtuelles, quant aux intrusions physiques, un badge d'accès permettra à l'entreprise de ne pas être sabotée.


# Robustesse et Redondance :

Pour l'instant, le projet étant séparé en différents sous-réseaux Docker, si un service est corrompu cela ne touchera pas directement les autres mais néanmoins, n'ayant pas encore de rendondance, le réseau sera impacté.




# Sources
* [1] AVI, https://geekflare.com/fr/docker-hosting-platforms, 15 Février 2023, consulté le 15 Mars 2023
* [2] Matteo Duò, https://kinsta.com/fr/blog/hebergement-google-cloud/, 22 Novembre 2022, consulté le 15 Mars 2023
* [3] Adam Bertram, https://www.techtarget.com/searchcloudcomputing/answer/Choose-the-right-Google-Cloud-serverless-service, 22 Mars 2021, consulté le 15 Mars 2023
* [4] Ana Novokmet, https://fr.libelle.com/blog/serverless-computing-aws-lambda/, 25 Novembre 2021, consulté le 15 Mars 2023

