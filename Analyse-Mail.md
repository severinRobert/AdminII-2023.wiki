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

Une documentation complète et une communauté active est préférable pour éviter à l'entreprise une surcharge de coût lié à la complexité de la solution trouvée. Une bonne documentation permettra aussi d'éviter des erreurs de configurations et donc des failles de sécurité.

Pour baisser le cout de la maintenance Woodytoys à besoin que le service tourne sur un système léger et fiable.

Woodytoys a besoin d'un serveur mail classique, donc solution personnalisable n'est pas requise. Les fonctionnalités requises sont  un MTA (Mail Transport Agent) et MDA (Mail Delivery Agent) qui comprennent la gestion d'utilisateurs et le stockage des mails. Woodytoys a besoin que ses employés puissent envoyer des mail entre eux, vers l'extérieur et pouvoir recevoir des mails de l'extérieur.

# Solutions possibles
## SMTP
 * **Postfix :** Créé par Wietse Venema comme alternative à Sendmail[1], est e180 minutesncore activement supporté par son créateur[2]. Postfix est un serveur mail SMTP (MTA)  Postfix a une documentation détaillé avec différents exemples de configuration en fonction des besoins[3]. Postfix est reconnu pour sa bonne sécurité étant donné son créateur et mainteneur[4]. Postfix est largement utilisé, avec une grande communauté.[11]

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
Nous avons choisit d'utiliser Postfix pour le MTA du service mail. Grâce à sa grande communauté active sur internet, Postfix offre une large documentation, ce qui nous aidera lors de l'implémentation et permet une maintenabilité de la configuration plus facile et donc un moindre coût pour Woodytoys.<br>
Postfix ne s'occupant que du protocole SMTP, il nous faut également un service pour s'occuper des protocoles IMAP et POP.<br>
Pour ceux-ci nous avons choisit de travailler avec Dovecot car il s'implémente bien avec Postfix. Très populaire, sa sécurité comprend plusieurs protocoles dont SSL.

# Eléments de configuration
* Installation et configuration du serveur mail Postfix (SMTP) et Dovecot (POP3/IMAP)
* Définir un nom de domaine pour le service mail.
* Attribution des adresses mails pour les employés et les différents services.
* Tester l'envoi et la bonne réception d'un mail en local et en externe.
* Chiffrement du mail lors de l'envoi et de sa réception.
* Mettre en place un filtre anti-spam (SpamAssassin). 

# Intégration du service
Le serveur mail se trouvera dans la zone DMZ car il doit être accessible de l'extérieur. Les interlocuteurs du service seront les postes utilisateurs des employés (ordinateurs de bureau, personnel et même smartphone) via un client mail. Les mails sont enregistrés dans des fichiers mbox.
 

# Sources
* [1] Postfix, http://www.postfix.org/, consulté le 2 juin 2023
* [2] Postfix, http://www.postfix.org/announcements.html, consulté le 2 juin 2023
* [3] Postfix, http://www.postfix.org/documentation.html, consulté le 2 juin 2023
* [4] Wikipedia, https://en.wikipedia.org/wiki/Wietse_Venema, consulté le 2 juin 2023
* [5] Wikipedia, https://en.wikipedia.org/wiki/Sendmail, consulté le 2 juin 2023
* [6] Proofpoint, https://www.proofpoint.com/us/products/email-protection/open-source-email-solution, consulté le 2 juin 2023
* [7] Exim, https://www.exim.org/index.html, consulté le 2 juin 2023
* [8] Exim, https://www.exim.org/exim-html-current/doc/html/spec_html/index.html, consulté le 2 juin 2023
* [9] Dovecot, https://www.dovecot.org/, consulté le 2 juin 2023
* [10] Wikipedia, https://fr.wikipedia.org/wiki/Dovecot, consulté le 2 juin 2023
* [11] Github, https://github.com/search?q=postfix&type=repositories, consulté le 2 juin 2023
* [12] Github, https://github.com/search?q=sendmail&type=repositories, consulté le 2 juin 2023
* [13] Github, https://github.com/search?q=exim&type=repositories, consulté le 2 juin 2023
* https://www.usenix.org/legacy/event/usenix99/full_papers/shapiro/shapiro.pdf, consulté le 2 juin 2023
