# S3/S4 : Analyse et Schémas du projet

## Schéma d'entreprise 

* [x] Mettre un switch L3 pour la Zone Utilisateur   
* [x] Mettre un firewall avant la zone db et y relier la secured Zone qu'elle n'ai aucun accès à internet 
* [x] Mettre TCP/UDP partout sur le schéma et les protocoles associés 
* [x] Changer le texte de la Db   
* [x] Enlever le proxy de la doc
* [x] Pas de fils qui s'arrêtent dans le vide      


## Schéma réseau 

* [ ] Revoir la justification 
* [ ] Ajouter la zone DB au schéma
* [ ] Ajouter adresses Ip, Ports, Container, Réseaux 
<br>  


***

🔍 Comment va-t-on ajouter un firewall avec azure ?   
🔍 Qu'elles sécurités propose déjà Azure ? Est-ce suffisant ?   
🔍 Va-t-on devoir ajouter un container Firewall dans un premier temps ?   
🔍 Comment fonctionne la persistance des données de la Db dans un container docker si le serveur tombe ?  

<br> 

📌 Lire la page mode " Azure dans Docker "   

  

