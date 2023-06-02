# DNS
## Arborescence des fichiers

```
.
├── docker-compose.yml
└── trusted-zone
    └── DNS
        ├── db.10.0.0
        ├── db.woodytoys.be
        ├── db.woodytoys.lab
        └── named.conf
```
Dans l'arborescence de fichier il y a les fichiers de zone:
* db.10.0.0 : pour le reverse DNS, notamment utile pour le service mail.
* db.woodytoys.be : pour les services externes
* db.woodytoys.lab : pour les services internes de l'entreprise

Et le fichier de configuration `named.conf` pour la configuration du service. 

Le docker-compose crée le conteneur à partir de l'image `ubuntu/bind9`, expose le port 53 en tcp/udp et crée des volumes pour donner les fichiers de configuration et de zones. Enfin la commande qui lance le service dns est `named -g`.

```yml
soa-interne:
    image: ubuntu/bind9
    expose:
      - 53/udp
      - 53/tcp
    volumes:
      - ./trusted-zone/DNS/named.conf:/etc/bind/named.conf
      - ./trusted-zone/DNS/db.woodytoys.be:/etc/bind/db.woodytoys.be
      - ./trusted-zone/DNS/db.woodytoys.lab:/etc/bind/db.woodytoys.lab
      - ./trusted-zone/DNS/db.10.0.0:/etc/bind/db.10.0.0
    command: named -g
    container_name: soa-interne
    networks:
      dmz_net:
        ipv4_address: 10.0.0.4
```

## Modification du service
**ATTENTION** après chaque modification il faut relancer le container avec la commande `docker-compose up soa-interne`.
### Ajouter un sous-domaine
Pour ajouter un sous-domaine à woodytoys.[be/lab] il suffit d'ajouter le Ressource Record au fichier de zone `db.woodytoys.[be/lab]`. C'est de bonne pratique de créer un record inverse dans le fichier de zone correspondant au réseaux du RR ajouter.

### Ajouter une nouvelle zone
On peut aussi ajouter une nouvelle zone, par exemple on ajoute un site web sur l'adresse `www.woodytoys.internal`.
* Créer un fichier de zone `db.woodytoys.internal`.
```DNS Zone
$ORIGIN woodytoys.internal.
$TTL	3600
@	IN	SOA	ns.woodytoys.internal.   root.woodytoys.internal. (
    2022061457 ; serial
    21600      ; refresh after 6 hours
    3600       ; retry after 1 hour
	1814000     ; expire after 3 week
	86400 )    ; minimum TTL of 1 day

;Nom de serveur faisant autoriter sur le domaine woodytoys.internal.
@      IN      NS      ns.woodytoys.internal.

;Le nom de mon serveur assigner à son IP
ns			IN	A	10.0.0.4;

;Server Web
www	IN	A	172.0.0.2;
```
* [Optionnel(mais fortement conseillé si ça référence un serveur mail)] Comme l'IP du serveur web est dans un autre réseau il faut créer un nouveau fichier de reverse DNS. On va le nommer `db.172.0.0`.
```DNS Zone
$TTL 604800 ; 1 semaine
$ORIGIN 0.0.172.in-addr.arpa.
@ IN SOA ns.woodytoys.lab. root.woodytoys.lab. (
    2013020905 ;serial
    3600 ; refresh (1 hour)
    3000 ; retry (50 minutes)
    4619200 ; expire (7 weeks 4 days 11 hours 6 minutes 40 seconds)
    604800 ; minimum (1 week)
)

2 IN PTR www.woodytoys.intranet.
```
* Ajouter le fichier de zone et de zone reverse à la configuration du dns dans le `named.conf`.
```
zone "woodytoys.internal" {
    type master;
    file "/etc/bind/db.woodytoys.internal";
};

zone "0.0.172.in-addr.arpa." {
	type master;
	file "/etc/bind/db.172.0.0";
};
```
* Ajouter les fichiers créés au conteneur :
```yml
      - ./trusted-zone/DNS/db.woodytoys.intranet:/etc/bind/db.woodytoys.intranet
      - ./trusted-zone/DNS/db.172.0.0:/etc/bind/db.172.0.0
```

## Arborescence des fichiers externe

```
.
├── docker-compose.yml
└── trusted-zone
    └── DNS
        ├── db.164.92.132
        ├── db.li-3.ephec-ti.be
        └── named.conf
```
Dans l'arborescence de fichier il y a les fichiers de zone:
* db.164.92.132: pour les PTR
* db.li-3.ephec-ti.be : pour les glue reccord

Le fichier named.conf côté externe empêche la récursion.
Les zones sont en 'master'  car c'est sur ce serveur que seront géré les requêtes.

```DNS Zone 
options {
	directory "/var/cache/bind";
	querylog yes;
	version "Not Found";

	# accepter toutes les requêtes
	listen-on { any; };
	allow-query { any; };
	listen-on-v6 { any; };

	# refuser la recursion
	recursion no;
	# refuser tous transfert de zone
	allow-transfer { none; };

	# sécurité
	dnssec-validation auto;

};

zone "l1-3.ephec-ti.be" {
	type master;
	file "/etc/bind/db.l1-3.ephec-ti.be.signed";
};

zone "131.92.164.in-addr.arpa." {
	type master;
	file "/etc/bind/db.164.92.131";
};
```

Le fichier db.li-3.ephec-ti.be contient un ressource-record de type NS qui réfère au nom de la machine qui joue le rôle de name-serveur dans le domaine, un glue-record qui indique l'adresse du name-server du sous-domaine


```
$ORIGIN l1-3.ephec-ti.be.
$TTL	3600
@	IN	SOA	ns.l1-3.ephec-ti.be.   root.l1-3.ephec-ti.be. (

    2022061457 ; serial
    21600      ; refresh after 6 hours
    3600       ; retry after 1 hour
	1814000     ; expire after 3 week
	86400 )    ; minimum TTL of 1 day

;Nom de serveur faisant autoriter sur le domaine l1-3.ephec-ti.be.
@      IN      NS      ns.l1-3.ephec-ti.be.


;Le nom de mon serveur assigner à son IP
ns			IN	A	164.92.131.165;

;Server Web
b2b	IN	A	164.92.131.165;
www	IN	A	164.92.131.165;

;Server Mail
mail	IN	A	164.92.131.165;
@	IN	MX	10	mail;
@	IN 	TXT 	"v=spf1 ip4:164.92.131.165 -all";
mail._domainkey.l1-3.ephec-ti.be.       1800    IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
	  "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAs592qfx9BlwUTOHf3zo7ixM7za4seMKMymjNxNlHdcvAYhkgQZ845hfplLHDyGHcibRnTMnktI0z/PNV8YXRcQOm4JUj70N0NmIhLzw11ha6Serxrs/FVR/Q19045F0ZDW/Run+6H5lO2vKnVQFM331Dnd1dEi+1yfR71ESx92RSmkjvUUyowib57F8CC/Q1OZbOBrGs1HWpPD"
	  "iU7y1GdNMATkSWm/ycFexjNg1XnAcHpCjAgMnhPVrBauk2kldrr/rwlfISijsE+WCcmrWp7edgV4IJ/9pCzxj6C+PWti4cv6yS6d4WX9ocbURIKcnznEEr8TlxozcB1dYPE4HqvQIDAQAB" )  ;
_dmarc.l1-3.ephec-ti.be. 1800 IN TXT "v=DMARC1; p=reject; rua=mailto:contact@l1-3.ephec-ti.be"

```
Le fichier  db.164.92.132 PTR DNS est exactement l'inverse de l'enregistrement A  qui fournit l'adresse IP associée à un nom de domaine. Ils sont utilisés dans les recherches DNS inversées 

```
$TTL 604800 ; 1 semaine
$ORIGIN 131.92.164.in-addr.arpa.
@ IN SOA ns.woodytoys.lab. root.woodytoys.lab. (
    2013020905 ;serial
    3600 ; refresh (1 hour)
    3000 ; retry (50 minutes)
    4619200 ; expire (7 weeks 4 days 11 hours 6 minutes 40 seconds)
    604800 ; minimum (1 week)
)
@ IN NS ns.woodytoys.lab.

165 IN PTR intranet.woodytoys.lab.
165 IN PTR www.l1-3.ephec-ti.be.
165 IN PTR b2b.l1-3.ephec-ti.be.
165 IN PTR mail.l1-3.ephec-ti.be.

```

### Supprimer un sous-domaine
Supprimez simplement le Resource Record.

## Mises a jour
Pour mettre à jour le service : `apt upgrade bind9`

## Logs
Pour voir les logs : `docker logs soa-interne`

## Troubleshooting
Voici les outils utiles pour régler les erreurs du dns :
* `named-checkconf [nom de fichier]` : Permet de verifier la syntaxe du fichier de zone indiqué.
* `named-checkconf -z` : Permet de verifier la syntaxe des fichiers de zone importé dans le `named.conf`.
* `service named status` : Permet de voir si le service tourne au niveau du conteneur Docker.
* `dig [nome de domaine]` : Permet de vérifier si le serveur dns est accéssible et si il renvoi les bonnes adresses IP. On peut aussi utiliser `dig @[IP] [nom de domaine]` pour cibler le soa directement si le nom de domaine parent n'a pas encore été configurer. (La si la commande n'existe pas, elle peut être installer via le packet dnsutils)
* `docker ps -a` : Permet de voir les états de tous les conteneurs avec le service en train de tourner, les ports exposés et les ports ouverts à l'extérieur. Vérifier bien que l'état du conteneur `soa-interne` soit "UP" et que le port 53 soit exposé en tcp et udp.
* `docker exec soa-interne ls /etc/bind` : Pour vérifier que les fichiers de configurations sont présents dans le conteneur.


