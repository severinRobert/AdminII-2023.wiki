
# Mail
## Arborescence des fichiers
```
.
├── DMZ
│   └── Mail
│       ├── Dockerfile
│       ├── dovecot
│       │   ├── 10-auth.conf
│       │   ├── 10-mail.conf
│       │   ├── 10-master.conf
│       │   ├── 10-ssl.conf
│       │   ├── 15-mailboxes.conf
│       │   ├── 20-lmtp.conf
│       │   ├── auth-passwdfile.inc
│       │   ├── auth-system.conf.ext
│       │   └── dovecot.conf
│       ├── mailbox
│       │   ├── atelier
│       │   ├── commerciaux
│       │   ├── compta
│       │   ├── contact
│       │   ├── direction
│       │   └── secretariat
│       └── postfix
│           ├── main.cf
│           ├── master.cf
│           └── virtual
└── docker-compose.yml
```


Dans le répertoire mail se trouvent les différents fichiers relatifs au service Mail à savoir : 

Les fichiers relatifs à Dovecot (serveur IMAP qui permet de stocker les emails et les pièces jointes dans le serveur de messagerie après les avoir ouverts) : 
- Le fichier `10-mail.conf` qui indique où se trouve la boite mail. 
- Le fichier `10-master.conf` qui définit les protocoles utilisés et fait le lien entre Dovecot et Postfix.
- Le fichier `20-lmtp.conf` qui définit l’utilisation d’un `filtre Sieve` (Server Side Mail Filtering) et de l’utilisation du `protocol LMTP` (Local Mail Transfer Protocol )
- Le fichier `15-mailboxes.conf`qui sert à définir les boîtes aux lettres et les dossiers disponibles pour les utilisateurs du serveur.
- Le fichier `dovecot.conf`qui est le fichier de configuration principal de Dovecot. 

Les fichiers relatifs à Postfix (MTA) à savoir : 
- Le fichier `main.cf`, qui est le fichier de configuration principal de Postfix, reprend le nom de domaine. 
- Le fichier `master.cf` qui définit les processus de gestion des emails (réception, transmission, traitement..)
- Le fichier `virtual` qui reprend les adresses et les mdp des utilisateurs 

Les fichiers relatifs à la `mailbox` à savoir là où on reçoit les mails selon l’utilisateur à qui il a été envoyé. 

Le fichier `Dockerfile` permet d’actualiser les user sans les recharger à chaque fois. 

## Modification du service

**ATTENTION** après chaque modification il faut relancer le container avec la commande `docker-compose up mail`.


### Ajouter un utilisateur

Pour ajouter un utilisateur à notre service mail, il suffit d'ajouter celui-ci dans le fichier virtual situé dans l'arborescence “DMZ/mail/virtual”
Pour ce faire, il faut entrer l'adresse mail relative à cet utilisateur, laisser un espace, et rentrer le nom de l'utilisateur souhaité.

Une fois cela fait, il faut également rajouter dans le dockerfile lié au mail la commande "RUN adduser *nomutilisateur*" .

Il faudra aussi compléter la ligne "command bash: ..." dans le service mail par la phrase suivante : "&& chown *nomutilisateur* /var/mail/*nomutilisateur*".
Cette ligne se situe dans le fichier docker-compose interne.yml, lui même situé à la racine du projet.

### Pour la modification ou suppression d'utilisateur

Vérifier que vous ayez bien suivi les étapes ci-dessus pour la modification de son nom d'utilisateur ou son adresse mail, pour la suppression il vous suffira d'effacer l'utilisateur des trois fichiers cités plus haut.

Afin que le projet prenne compte de vos modifications veuillez relancer le service via la commande "Docker compose up --force recreate mail".

## Mises à jour

Pour mettre à jour le service : `apt upgrade postfix && apt upgrade dovecot`

Cela permet au logiciel d’avoir les dernières mises à jour, ce qui est important pour garantir la sécurité de notre projet.


## Logs

## Troubleshooting
