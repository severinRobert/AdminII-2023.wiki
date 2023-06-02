
# Mail
## Arborescence des fichiers
```
.
├── DMZ
│   └── Mail
│       ├── dkim
│       │   ├── internalhosts
│       │   ├── Keytable
│       │   ├── l1-3.ephec-ti.be.dkim.private
│       │   ├── l1-3.ephec-ti.be.dkim.txt
│       │   ├── opendkim.conf
│       │   ├── SigningTable
│       ├── dmarc
│       │   ├──ignore.hosts
│       │   ├──opendmarc.conf
│       ├──mailbox
│       │   ├──b2b
│       │   ├──contact
│       ├── Dockerfile
│       ├── dovecot.conf
│       ├── main.cf
│       ├── master.cf

```


Dans le répertoire mail se trouvent les différents fichiers relatifs au service Mail à savoir : 

Les fichiers relatifs à **Dovecot** (serveur IMAP qui permet de stocker les emails et les pièces jointes dans le serveur de messagerie après les avoir ouverts) : 

- Le fichier `dovecot.conf`qui est le fichier de configuration principal de Dovecot. 

- Le fichier `main.cf` le mentionne pour préciser quel est le type de SASL utilisé.

Les fichiers relatifs à **Postfix** (MTA) : 
- Le fichier `main.cf`, qui est le fichier de configuration principal de Postfix, reprend le nom de domaine. 
- Le fichier `master.cf` qui définit les processus de gestion des emails (réception, transmission, traitement..)

Les fichiers relatifs à la **mailbox** à savoir là où on reçoit les mails selon l’utilisateur à qui il a été envoyé. 

Le fichier **Dockerfile** permet d’actualiser les user sans les recharger à chaque fois. 

## Modification du service

**ATTENTION** après chaque modification il faut relancer le container avec la commande `docker-compose up mail`.


### Ajouter un utilisateur

Pour ajouter un utilisateur à notre service mail, il suffit d'ajouter celui-ci dans le fichier Dockerfile à la suite des autres, situé dans l'arborescence “DMZ/mail/Dockerfile”
Pour ce faire, il faut compléter la ligne de code suivante:

```RUN useradd -rm -p $(openssl passwd -1 NomUtilisateur) NomUtilisateur```



### Pour la modification ou suppression d'utilisateur

Vérifier que vous ayez bien suivi les étapes ci-dessus pour la modification de son nom d'utilisateur ou son adresse mail, pour la suppression il vous suffira d'effacer l'utilisateur du Dockerfile cités plus haut.

Afin que le projet prenne compte de vos modifications veuillez relancer le service via la commande "Docker compose up --force recreate mail".

## Mises à jour

Pour mettre à jour le service : `apt upgrade postfix && apt upgrade dovecot`

Cela permet au logiciel d’avoir les dernières mises à jour, ce qui est important pour garantir la sécurité de notre projet.


## Logs
Pour voir les logs du conteneur : `docker logs mail`

Pour voir les logs de postfix : `docker exec mail cat /var/log/postfix.log`

Pour voir les logs de dovecot : `docker exec mail cat /var/log/dovecot.log`

## Troubleshooting
Voici les outils utiles pour régler les erreurs du mail :

**Général**
* `telnet mail.l1-3.ephec-ti.be 25` : Permet l'envoi d'un mail à postfix grâce aux commandes HELO, MAIL, RCPT. Example de connection telnet :
```
Connected to mail.l1-3.ephec-ti.be
220 mail.l1-3.ephec-ti.be ESMTP Postfix
HELO l1-3.ephec-ti.be
250 mail.l1-3.ephec-ti.be
MAIL FROM: contact@l1-3.ephec-ti.be
250 2.1.0 Ok
RCPT TO: atelier@l1-3.ephec-ti.be
250 2.1.5 Ok
DATA
354 End data with <CR><LF>.<CR><LF>
Ceci est le sujet du mail      

Et voici le contenu du mail
Bien à vous,
L'équipe l1-3
.
250 2.0.0 Ok: queued as EBB391B61EB
QUIT
221 2.0.0 Bye
Connection closed by foreign host
```
* `mutt` : Permet l'envoi de mail et la consultation des mails. Il faut configurer un fichier `~/.mutt/muttrc` pour l'authentification.
```
set imap_user = USERNAME@l1-3.ephec-ti.be
set imap_pass = PASSWORD

set spoolfile = +INBOX                  # Dossier pour enregistrer les mails
set header_cache = ~/.cache/mutt        # Configure le cache
```
* `dig [nome de domaine]` : Permet de vérifier si la configuration du dns fonctionne (La si la commande n'existe pas, elle peut être installer via le packet dnsutils)
* `docker ps -a` : Permet de voir les états de tous les conteneurs avec le service en train de tourner, les ports exposés et les ports ouverts à l'extérieur. Vérifier bien que l'état du conteneur `mail` soit "UP" et que le port 25, 110 et 143 soit ouverts à l'extérieur en tcp.

**Postfix**
* `postconf` : Permet d'afficher la configuration actuelle de postfix.
* `postfix check` : Permet de vérifier la configuration de postfix.
* `service postfix status` : Permet de voir si le service tourne au niveau du conteneur Docker.
* `docker exec mail ls /etc/postfix` : Pour vérifier que les fichiers de configurations sont présents dans le conteneur.

**Dovecot**
* `doveconf` : Permet d'afficher la configuration actuelle de dovecot.
* `doveconf 1>/dev/null && echo $?` : Permet de vérifier la configuration de dovecot.
* `service dovecot status` : Permet de voir si le service tourne au niveau du conteneur Docker.
* `docker exec mail ls /etc/dovecot` : Pour vérifier que les fichiers de configurations sont présents dans le conteneur.


# Analyse complémentaire :

Notre groupe n'ayant pas réussi à faire fonctionner entièrement le service mail, nous avons décidé de produire une documentation expliquant les différentes approches, les problèmes rencontrés ainsi que les diverses solutions possibles.

Le service mail fonctionne en interne sans problème, il arrive à recevoir depuis l'extérieur mais nous n'avons pas réussi à envoyer vers l'extérieur.
Nous arrivions à configurer soit DKIM et DMARC (avec quelques erreurs) soit nous mettions en place le SASL mais nous ne sommes pas arrivés à faire cohabiter les deux au même moment dans notre réseau.

## Les différentes approches et les problèmes rencontrés : 

Nous avons parcouru plusieurs forums et tutos afin de surmonter l'obstacle.
### Tutoriels Ocean Digital :
Tout d'abord nous avons suivi le [tutoriel Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-dkim-with-postfix-on-debian-wheezy).

Nous proposant une configuration de notre fichier opendkim.conf

```
AutoRestart             Yes
AutoRestartRate         10/1h
UMask                   002
Syslog                  yes
SyslogSuccess           Yes
LogWhy                  Yes

Canonicalization        relaxed/simple

ExternalIgnoreList      refile:/etc/opendkim/TrustedHosts
InternalHosts           refile:/etc/opendkim/TrustedHosts
KeyTable                refile:/etc/opendkim/KeyTable
SigningTable            refile:/etc/opendkim/SigningTable

Mode                    sv
PidFile                 /var/run/opendkim/opendkim.pid
SignatureAlgorithm      rsa-sha256

UserID                  opendkim:opendkim

Socket                  inet:12301@localhost
```

Après création des différents fichiers et le suivi du tuto, nous parvenions à avoir un DMARC up mais notre DKIM était perpétuellement dead.
### Tutoriel Peter Molnar :
Nous nous sommes donc rabattus sur un autre tutoriel du site de [Peter Molnar](https://petermolnar.net/article/howto-spf-dkim-dmarc-postfix/)


La marche à suivre était similaire, à l'exception des noms de fichier.

La configuration était semblable aussi

```
Socket local:/var/spool/postfix/private/opendkim
Syslog yes
UMask 002
UserID postfix

Selector mail
Mode sv
SubDomains yes
AutoRestart yes
Background yes
Canonicalization relaxed/relaxed
DNSTimeout 5
SignatureAlgorithm rsa-sha256
X-Header yes
Logwhy yes

InternalHosts /etc/internalhosts
KeyTable /etc/opendkim/keytable
SigningTable refile:/etc/opendkim/signtable

OversignHeaders From
```


Au final, nous avons opté pour un mélange des deux après en suivant diverses pistes de forums sur le sujet.
Notre configuration à présent ressemble à ça :

```
AutoRestart             Yes
UMask                   007
Syslog                  yes
SyslogSuccess           Yes
LogWhy                  Yes

ExternalIgnoreList      refile:/etc/opendkim/internalhosts
InternalHosts           refile:/etc/opendkim/internalhosts
KeyTable                refile:/etc/opendkim/keytable
SigningTable            refile:/etc/opendkim/signtable

PidFile                 /var/run/opendkim/opendkim.pid
SignatureAlgorithm      rsa-sha256

UserID                  opendkim:opendkim
```

Nous avons décidé d'épurer un maximum les configurations superflue, avons donné les pleins droits à notre fichier pour éviter les soucis de permissions. 
<br>
Nous avons également rajouté notre IP de manière temporaire aux réseaux autorisés dans le fichier main.cf en ajoutant complétant la ligne suivante :
```mynetworks = 172.16.0.0/24 127.0.0.0/8 [::1]/128``` avec notre adresse IP.
Permettant ainsi le relay sans se soucier pour l'instant de la connexion SASL.
<br> 
Malgré cela, nous ne sommes pas arrivés à faire fonctionner SASL et DKIM/DMARC
### Conclusion :
En les comparant de plus près, on remarque que la syntaxe n'est pas totalement identique.
On voit aussi que le premier tuto nous demande de créer un fichier pour le PID de notre service, le deuxième non.

De plus on remarque que dans le fichier Keytable qu'ils nous demandent de remplir, la notation du domaine n'est pas similaire, dans Digital Ocean le nom de domaine est précédé de " mail_ " ce qui n'est pas le cas dans le deuxième, rendant la tâche de configurer correctement le service plus difficile.

Après quelques ajustements et en prenant le plus utile des deux tutoriels, nous sommes parvenus à faire fonctionner DMARC et DKIM sans l'ajout de la connexion SASL SMTP.

Nous avons également perdu du temps sur une erreur de manipulation nous obligeant à devoir tout recommencer, ainsi le mélange des deux tutoriels n'était plus totalement identique à avant.


## Les solutions : 

Après avoir consulté plusieurs forums et tutos, nous sommes arrivés à la conclusion que seul notre DKIM était mal configuré car notre DMARC, lui, fonctionnait sur chaque configuration différente des tutos.

Nous savons que c'est en lien avec la sécurité de notre service mail mais pour autant, malgré nos efforts, la configuration est restée incomplète.
Peut-être que notre syntaxe est dépassée, obsolète.<br>
Par crainte de faire plus de dégats, nous n'avons pas voulu recommencer la configuration à zéro, l'ayant déjà fait une fois, cela ne nous est pas semblé utile de recommencer.


