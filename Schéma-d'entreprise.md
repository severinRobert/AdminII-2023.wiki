
![Capture d’écran 2023-03-08 à 11 24 41](https://user-images.githubusercontent.com/63249471/223688201-daa6c71e-727f-4e84-8cda-862468f44b52.png)



### Adressage IP du Schéma 
* Réseau Externe 172.16.0.0/24 <br>
* Réseau Interne 10.0.0.0/16 :<br>
  * Zone DB 10.2.0.0/24
  * Trusted Zone 10.0.0.0/24 <br>
  * LAN 10.1.0.0/16 : <br> 
    * Direction 10.1.0.0/24 <br>
    * Secretaria 10.1.1.0/24 <br>
    * Commerciaux  10.1.2.0/24 <br>
    * Atelier 10.1.3.0/24 <br>
    * Hangar 10.1.4.0/24 <br>
    * Comptabilité 10.1.5.0/24 <br>
## Explication du schéma réseau

Le schéma est définie en 4 zones principales 

1. **DMZ (Demilitarized zone)** : C’est un sous réseau du réseau interne isolé par un firewall qui reprend les serveurs accessibles par internet et qui n’ont pas besoin d’accéder au réseau LAN directement. Par défaut, tout le flux provenant d’internet est redirigé par le serveur proxy (Il sert d’intermédiaire avec internet et permet de faciliter et de surveiller les échanges) dans la DMZ.<br> Dans le cas de notre sous réseau on y retrouve : <br>
>* **Le serveur Web** : Il stocke les fichiers qui composent un site web ainsi qu’un serveur http capable de comprendre les URL et le protocole http. (www.woodytoys.be & B2B.woodytoys.be). Il doit pouvoir être joint depuis internet. 
>* **Le SOA externe** :Il permet de joindre des services en dehors du réseau interne.
>* **Le serveur Mail** :Il transfert des messages d'un serveur mail à un autre et doit pouvoir être joint depuis internet et depuis le réseau interne.

2) **Secured Zone** : La zone de sécurité est une zone réservé aux utilisateurs du réseau interne. On y retrouve les serveurs qui ne sont accessible iniquement dans le réseau interne. <br>
Dans notre sous-réseau on y retrouve : <br>
>* **Le SOA interne** :Il va permettre de joindre des services propre au réseau interne. 
>* **Le Serveur ERP** : Il  ne va être accessible qu'au sein du réseau interne et ne doit pas être accessible depuis internet. 

3) **LAN Zone** : La zone LAN ou la zone utilisateur va reprendre tous les sous-réseaux des différents utilisateurs du réseau interne (Direction, Secrétaria, Commercial, Atelier, Hangar, Compatibilité) 

4) **Zone Base de Donnée** : C'est la zone dans laquelle va se trouver la base de donnée reprenant toutes les informations relatives aux sites et aux clients. Elle doit être accessible par le serveur web afin que le site ait accès aux données mais elle ne peut pas être placer dans la DMZ car cela représente une trop grosse faille de sécurité. On va donc la mettre dans une zone à part afin qu'elle soit plus sécurisé. 