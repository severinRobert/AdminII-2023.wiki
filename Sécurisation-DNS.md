# Intégration de la sécurité au projet 
Une fois finalisé, notre projet contiendra les stocks de woodytoys, des informations confidentielles sur la clientèle ou le personnel de l'entreprise.

Il faut donc que nous prenions en considération les risques de nos choix et les contre-mesures à adopter.

Le risque de DNS spoofing et DNS cache-poisoning est élevé et les conséquences seraient catastrophiques pour l'entreprise.
Nous voulons limiter un maximum les accès non-autorisés sur le réseau de l'entreprise.

Et c'est pour cela que notre DNS passe les test de MXToolsbox et DNSSEC et est maintenu à jour.
De plus nous avons mis en place un système d'authentification décrit plus bas.

## Authentification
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

## Routage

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


## Robustesse et Redondance :

Pour l'instant, le projet étant séparé en différents sous-réseaux Docker, si un service est corrompu cela ne touchera pas directement les autres mais néanmoins, n'ayant pas encore de rendondance, le réseau sera impacté.