🖋 _**Réalisé par : Séverin Robert**_
# Besoins Techniques
Il est nécessaire de prévoir un serveur mail.<br>
Ce serveur mail devra être capable de gérer les échanges de mails avec les 3 protocoles suivants: SMTP, POP3, IMAP.<br>
Le MTA s'occupe du transfert de mails entre la machine cliente et le serveur ainsi qu'éventuellement les serveurs eux mêmes.<br>
Le MDA se charge de télécharger les mails depuis le serveur vers la machine cliente.<br>

La société Woodytoys possède deux adresses mail de références.
* L'adresse mail du secrétariat: contact@tl2-2.ephec-ti.be
* L'adresse mail des commerciaux: b2b@tl2-2.ephec-ti.be

En plus de ces deux adresses mail, chaque employé se voit attribuer une adresse mail professionnelle: nom.prenom@woodytoys.be

Une documentation complète est préférable pour éviter à l'entreprise une surcharge de coût lié à la complexité de la solution trouvée. Une bonne documentation permettra aussi d'éviter des erreurs de configurations et donc des failles de sécurité.

Woodytoys a besoin d'un serveur mail classique, donc solution personnalisable n'est pas requise. Les fonctionnalités requises sont  un MTA (Mail Transport Agent) et MDA (Mail Delivery Agent) qui comprennent la gestion d'utilisateurs et le stockage des mails.

# Solutions possibles
## SMTP
 * **Postfix :** Créé par Wietse Venema comme alternative à Sendmail[1], est encore activement supporté par son créateur[2]. Postfix est un serveur mail SMTP (MTA)  Postfix a une documentation détaillé avec différents exemples de configuration en fonction des besoins[3]. Postfix est reconnu pour sa bonne sécurité étant donné son créateur et mainteneur[4]. Postfix est largement utilisé, avec une grande communauté.[11]

* **Sendmail :** Créé par Eric Allman, c'est le successeur de delivermail. Aucune documentation officielle n'a pu être trouvée. [5] [6] Sendmail a une grande communauté mais moins active que pour Postfix.[12]

* **Exim :** Créé par l'université de Cambridge, Exim est encore supporté par des mises à jour de maintenance[7]. Il a une documentation bien détaillée[8]. Exim a une communauté moins active que Postfix et Sendmail.[13]

## POP3 et IMAP
* **Dovecot :** Dovecot est un serveur IMAP et POP3 pour les systèmes d'exploitation Unix et dérivés, conçu avec comme premier but la sécurité. Son service IMAP est le plus utilisé dans le monde. Il est simple d'utilisation et rapide à configurer. [9] [10]

## Comparatif
Les avantages et inconvénients sont basés sur les descriptions des services précédentes.

| Solution | Gratuit | OS | Protocole | Avantages | inconvénients | 
|---|---|---|---|---|---|
| Postfix| Oui | Linux <br> MacOS | SMTP |  Serveur de messagerie orienté sécurité <br> Bonne documentation <br> Configuration simple | Personnalisation difficile |
| Sendmail | Oui | Linux | SMTP | Configuration simple <br> Flexible | Faiblement sécurisé |
| Exim | Oui | Linux <br> MacOS <br> Windows | SMTP <br> | Hautement configurable <br> Performant| Communauté plus limité |
| Dovecot| Oui | Linux <br> MacOS | IMAP <br> POP3| Utilisé en complément de Postfix <br> Axé sur la sécurité| Ne supporte pas le SMTP |

## Choix technologique
Nous avons choisit d'utiliser Postfix car il permet une forte sécurisation. Grâce à la grande communauté présente et active sur internet, Postfix offre une large documentation, ce qui nous aidera lors de l'implémentation et permet une maintenabilité de la configuration plus facile et donc un moindre coup pour woodytoys.<br>
Postfix ne s'occupant que du protocole SMTP, il nous faut également un service pour s'occuper des protocoles IMAP et POP.<br>
Pour ceux-ci nous avons choisit de travailler avec Dovecot car il s'implémente bien avec Postfix. Très populaire, sa sécurité comprend plusieurs protocoles dont SSL.

# Eléments de configuration
* Installation et configuration du serveur mail Postfix (SMTP) et Dovecot (POP3/IMAP)
* Définir un nom de domaine pour le service mail.
* Attribution des adresses mails pour les employés et les différents services.
* Stocker les informations d'accès des utilisateurs dans la base de données (adresses mail, mots de passe cryptés,..).
* Tester l'envoi et la bonne réception d'un mail en local et en externe.
* Chiffrement du mail lors de l'envoi et de sa réception.
* Mettre en place un filtre anti-spam (SpamAssassin). 

# Intégration du service
Le serveur mail se trouvera dans la zone DMZ car il doit être accessible de l'extérieur. Les interlocuteurs du service seront les postes utilisateurs des employés (ordinateurs de bureau, personnel et même smartphone) via un client mail. Le serveur mail aura certains droits sur la base de données pour pouvoir enregistrer les utilisateurs ce qui permettra une migration des services sans perte de données.
 

# Sources
* http://www.postfix.org/ [1]
* http://www.postfix.org/announcements.html [2]
* http://www.postfix.org/documentation.html [3]
* https://en.wikipedia.org/wiki/Wietse_Venema [4]
* https://en.wikipedia.org/wiki/Sendmail [5]
* https://www.proofpoint.com/us/products/email-protection/open-source-email-solution [6]
* https://www.exim.org/index.html [7]
* https://www.exim.org/exim-html-current/doc/html/spec_html/index.html [8]
* https://www.dovecot.org/ [9]
* https://fr.wikipedia.org/wiki/Dovecot [10]
* https://github.com/search?q=postfix&type=repositories [11]
* https://github.com/search?q=sendmail&type=repositories [12]
* https://github.com/search?q=exim&type=repositories [13]
* https://www.usenix.org/legacy/event/usenix99/full_papers/shapiro/shapiro.pdf
