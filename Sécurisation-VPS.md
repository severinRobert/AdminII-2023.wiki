# Biens à protéger
* Les fichiers du VPS.
* L'accès au VPS.
* Les services du VPS.
* L'utilisateur root.

# Vulnérabilités et menaces
* Attaque par brute-force : essai de combinaison de mot en continue pour trouver le mot de passe d'accès au VPS.
* DoS/DDoS : attaque par Deni de Service est le fait d'envoyer un grand nombre de requête à un serveur pour tenter de le mettre hors service. Cette attaque peut être dite 'ditribuée', des machines soit contrôlée par l'attaquant soit infectée envoient des requêtes à la cible en même temps.
* Intrusion par une vulnérabilité d'un service présent sur le VPS : chaque service/programme installé sur le serveur est une possible faille de sécurité (voir CVE).
* Intrusion par étape : l'attaquant peut essayer d'accéder à un service en trouvant une faille sur un autre service.
  
# Risques
 Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
--------|-------------|--------|----------------------|---------------|
 brute-force | Moyenne | Fort | Elevé | Accès uniquement par clé ssh
 DoS    | Faible | Fort(sur une courte durée) | Faible | Mettre un firewall qui ne sert qu'à filtrer les requêtes
 Intrusion par vulnérabilité | Forte | Moyenne | Moyen | Suppression de tout ce qui n'est pas utile au bon fonctionnement des services et mettre à jour les services
 Intrusion par étape | Forte | Moyen | Fort | Isoler le plus possible les services les uns des autres

# Contre-mesures mises en place

## Sécurisation des accès

### Création d'un utilisateur
L'accès par mot de passe ssh n'a jamais été activé sur notre VPS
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
# Vérifier que vous n'ayez plus accès à l'utilisateur root
ssh root@$IP
```
### Configuration de ssh
Pour s'assurer de ne pas avoir accès au root via ssh, que l'authentification par mot de passe et que seul l'utilisateur qu'on utilise soit accéssible on ajoute/modifie ces trois lignes au fichier `/etc/ssh/sshd_config`.
```
PermitRootLogin no
PasswordAuthentication no
AllowUsers michel
```

### Configuration de fail2ban
Pour se protéger contre les attaques par brute force sur nos services on install fail2ban et on le configure.
```
sudo apt install fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo vim /etc/fail2ban/jail.local

  bantime  = 1h
  findtime  = 10m
  maxretry = 3

  [sshd,apache-auth,apache-badbots,apache-noscript,apache-overflows,apache-nohome,postfix,dovecot]
  enabled = true 

sudo service fail2ban restart
```
Pour surveiller le status de fail2ban
```
sudo fail2ban-client status
sudo fail2ban-client status [name-of-jail]
```

## Isolation des services
Pour isoler les services au niveau du VPS on a simulé le [schéma réseau](https://github.com/severinRobert/AdminII-2023/wiki/Sch%C3%A9ma-VPS) en créant des réseaux docker et en implémentant un routage restrictif entre ces réseaux grâce à la commande `iptables`. Donc un service à accès que aux services dont il dépend pour son fonctionnement.
* Création des différents réseaux Docker dans le docker-compose
```yml
networks:
  DMZ_NET:
    ipam:
      driver: default
      config:
        - subnet: 172.16.0.0/24
  DB_NET:
    ipam:
      driver: default
      config:
        - subnet: 10.2.0.0/24
  SECURED_NET:
    ipam:
      driver: default
      config:
        - subnet: 10.0.0.0/24
  USER_NET:
    ipam:
      driver: default
      config:
        - subnet: 10.1.0.0/24
```
* Ajout du routage pour permettre la communication entre certaines IP de certains réseaux sur des ports bien spécifiques grâce à la commande iptables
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

Voici un schéma qui résume les règles misent en place par le routage

![Screenshot from 2023-05-16 10-51-21](https://github.com/severinRobert/AdminII-2023/assets/64019051/c6448834-dd19-41a6-9348-b3bfcd165801)

* Vérifier que le routage est bien en place
```bash
sudo iptables -L -n
```
## Limiter les failles possibles
* Par défaut tous les ports sont fermés donc seul les ports utilisé par les conteneurs docker sont ouverts avec celui de ssh.
![Screenshot from 2023-05-08 20-20-39](https://user-images.githubusercontent.com/64019051/236904350-26e0a2f8-6e90-4ca8-8ab6-3954c6f0eaa7.png)

* Aucun service n'est installé directement sur le VPS, donc si un service est compromis, l'attaquant n'aura pas directement accès au système.
## Assurer la continuité des services
* Crash d'un service : une politique pour relancer le service est mise en place via le docker-compose.
```yml
restart: on-failure
```

# Risques résiduels
* Attaque par brute-force : si l'attaquant trouve la clé ssh, il aura accès au VPS mais n'aura tout de même pas accès au commandes `sudo`.
* DoS/DDoS : la probabilité de recevoir une attaque de ce type est faible, l'impact est élevé seulement pour un relativement court instant et le coût pour s'en protéger est élevé.

# Validation
* L'utilisateur root n'est pas accéssible via ssh.
* Seuls les administrateurs ont un accès à la plateforme via clé ssh uniquement.
* Les services ne savent communiquer que avec les autres services avec lesquels ils ont une nécessité de communiquer. Ex: seuls le mail et le web savent communiquer avec la db sur le port 3306, les services mail, web, SOA externe et DB ne savent pas communiquer avec le SOA interne.

# Surveillance et maintenance à long terme
* Surveiller les CVE liées aux services utilisés, par example en cherchant [ici](https://cve.mitre.org/cve/search_cve_list.html).
* Mettre régulièrement à jour les services utilisés.
* Surveiller les connections ssh avec la commande `last` pour voir si il y a des activités suspectent (nouvelle IP de connection, connection en dehors des heures de travails,..).
* `sudo cat /var/log/auth.log` permet également de voir les connections ssh mais aussi les accès au sudo ainsi que les commandes executées (ajouter ` | grep sudo` pour afficher uniquement les accès sudo).
* Un attaquant peut aussi laisser des traces dans l'historique des commandes bash/fish/zsh/..
* `ps -A` permet de lister tous les processus en train de tourner sur le serveur, ça peut être intéressant de vérifier la légitimité des processus et de faire un script qui vérifie par la suite si de nouveaux processus inconnu ce sont lancé.

