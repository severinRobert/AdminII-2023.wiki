
![Capture d’écran 2023-02-26 à 20 18 53](https://user-images.githubusercontent.com/63249471/221432031-0b495d7a-dd0e-4c8c-a5ea-417112255c08.png)


### Adressage IP du Schéma 
* Réseau Interne 172.16.0.0/24 <br>
* Réseau Externe 10.0.0.0/16 :<br>
  * Trusted Zone 10.0.0.0/24 <br>
  * LAN 10.1.0.0/16 : <br> 
    * Direction 10.1.0.0/24 <br>
    * Secretaria 10.1.1.0/24 <br>
    * Commerciaux  10.1.2.0/24 <br>
    * Atelier 10.1.3.0/24 <br>
    * Hangar 10.1.4.0/24 <br>
    * Comptabilité 10.1.5.0/24 <br>
## Explication du schéma réseau

Le schéma est définie en 3 zones principales 

1. **DMZ (Demilitarized zone)** : C’est un sous réseau du réseau interne isolé par un firewall qui reprend les serveurs accessibles par internet et qui n’ont pas besoin d’accéder au réseau LAN directement. Par défaut, tout le flux provenant d’internet est redirigé par le serveur proxy (Il sert d’intermédiaire avec internet et permet de faciliter et de surveiller les échanges) dans la DMZ.<br> Dans le cas de notre sous réseau on y retrouve : <br>
>* **Le serveur Web** : Il stocke les fichiers qui composent un site web ainsi qu’un serveur http capable de comprendre les URL et le protocole http. (www.woodytoys.be & B2B.woodytoys.be). Il doit pouvoir être joint depuis internet. 
>* **Le SOA externe** :Il permet de joindre des services en dehors du réseau interne.
>* **Le serveur Mail** :Il transfert des messages d'un serveur mail à un autre et doit pouvoir être joint depuis internet et depuis le réseau interne.

2) **Secured Zone** : La zone de sécurité est une zone réservé aux utilisateurs du réseau interne. On y retrouve les serveurs qui ne sont accessible iniquement dans le réseau interne. <br>
Dans notre sous-réseau on y retrouve : <br>
>* **Le SOA interne** :Il va permettre de joindre des services propre au réseau interne. 
>* **La base de donnée** : Elle contient l'ensemble des data nécessaire au bon fonctionnement de l'entreprise.