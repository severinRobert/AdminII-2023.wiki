# Web

## Arborescence des fichiers
```
.
├── DMZ
│   └── Web
│       ├── Dockerfile
│       ├── b2b.l1-3.ephec-ti.be.conf
│       ├── b2b.php
│       ├── default
│       │   └── index.html
│       ├── default.conf
│       ├── www.html
│       └── www.l1-3.ephec-ti.be.conf
├── database
│   └── init.sql
├── docker-compose.yml
└── trusted-zone
    └── Web
        ├── Dockerfile
        ├── default
        │   └── index.html
        ├── default.conf
        ├── intranet.l1-3.ephec-ti.be.conf
        ├── intranet.php
        └── intranet.woodytoys.lab.conf
```

Dans les répertoires `Web`, se trouvent les fichiers relatifs aux différents sites web de l'entreprise à savoir : 

Le fichier `default.conf` :

- Le fichier qui permet d'indiquer le site par default que l'on souhaite afficher si il ne connait pas le nom de domaine demandé (ceci est une sécurité

Le fichier `Dockerfile` : 
- Lance apache (permet de consommer moins de ressource car update l'image au lieu de la reconstruire à chaque fois)


Dans le répertoire `DMZ/Web`, se trouvent les fichiers relatifs aux différents sites web externe de l'entreprise à savoir : 

Les fichiers relatifs au site statique `www.woodytoys.be` :

- Le fichier `www.html` qui contient la structure HTML de la page statique. 
- Le fichier `www.woodytoys.be.conf` qui contient les configurations du virtualHosting. 

Les fichiers relatifs au site dynamique `b2b.woodytoys.be` :

- Le fichier `b2b.php` qui contient la stucture de la page dynamique et les appels à la base de donnée (SELECT). 
- Le fichier `b2b.woodytoys.be.conf` qui contient les configurations du virtualHosting.


Dans le répertoire `trusted-zone/Web`, se trouvent les fichiers relatifs aux différents sites web de l'entreprise à savoir : 

Les fichiers relatifs à l'intranet `intranet.woodytoys.lab`  : 

- Le fichier `intranet.php` qui contient la stucture de la page dynamique et les appels à la base de donnée (SELECT & INSERT). 
- Le fichier `intranet.woodytoys.lab.conf` qui contient les configurations du virtualHosting.

-> Virtual Hosting : Permet l'hébergement de plusieurs noms de domaine sur un seul serveur.

Dans le fichier `Database` se trouve le script nécessaire à la création des tables et à leur remplissage.

## Modification du service
**ATTENTION** après chaque modification il faut relancer le container avec la commande `docker-compose up web`.
### Comment ajouter un nouveau site web (ex : `www.exemple.woodytoys.be`) ?

1)  Créer la structure de la page dans le language désiré (ici HTML) dans un fichier `exemple.html` : 
```html
<html>
   <head>
   </head>
   <body>
       <h1> Page exemple </h1>
   </body>
</html>
```
2) Créer un fichier `www.exemple.woodytoys.be.conf` afin de mettre en place le virtualHosting. Pour ce faire veillez à respecter la structure suivante : 
```aconf
<VirtualHost *:80>
	ServerAdmin he201811@students.ephec.be
	ServerName www.exemple.woodytoys.be
	DocumentRoot /var/www/www.exemple.woodytoys.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Ceci permet la création du site web en HTTP ce qui représente un manque de sécurité pour remédier à ça, nous allons passer en HTTPS : 

```aconf
<VirtualHost *:80>
	ServerAdmin he201811@students.ephec.be
	ServerName www.exemple.woodytoys.be
	DocumentRoot /var/www/www.exemple.woodytoys.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log              
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:443>
	ServerAdmin he201811@students.ephec.be
	ServerName www.exemple.woodytoys.be/
	DocumentRoot /var/www/www.exemple.woodytoys.be/

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
	
	SSLEngine on
	SSLCertificateFile /etc/ssl/certs/www.crt
	SSLCertificateKeyFile /etc/ssl/certs/www.key
</VirtualHost>
```

3) Allez ajouter les RR dans le fichier de zone DNS ( voir documentation DNS)

### Comment supprimer un ancien site web ? 

1) Supprimer les fichiers relatifs au site choisi ( sa structure et son .conf) 
2) Supprimer le ressource recorde du fichier de zone DNS ( voir documentation DNS)

## Mises a jour

### Comment mettre à jour Apache2 ? 

```aconf
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt install apache2
```

## Logs

### Comment accéder aux log en cas d'erreur ? 

Il existe dans Apache deux fichiers de log dans `var/log/apache` : 

- `error.log` : informations de diagnostiques et et erreurs rencontrées lors d'une demande. 

- `access.log` : stockage des évènements sur le serveur (ex : lorsque quelqu'un visite un site ext.. )

### Commandes utiles de troubleshooting 

- `Docker ps` : Permet de vérifier si le container web est up. 
- `Docker inspect` : Permet de lister les informations liées au Docker 
- `apachectl configtest` : test la validité du fichier de configuration du serveur Apache.

