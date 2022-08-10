# Besoins techniques
 
 Le client a besoin d’une implémentation d'un service de courriel (mail) pour sa société Woodytoys. Il voudrait avoir une adresse e-mail pour chacun de ses employés dans le format (prenom.nom@woodytoys.be).

 Il a également besoin d'adresses e-mail génériques comme contact@woodytoys.be qui est redirigé vers le secrétaire et b2b@woodytoys.be redirigé vers les vendeurs. Les employés doivent aussi consulter et envoyer un mail à l’aide d’un client mail classique.
## Elements techniques
- Serveur SMTP
- Serveur Pop/IMAP
- MX du Serveur mail dans le SOA externe 
- Configuration du SOA externe 
- Mise en place de l'adresse mail de chacun des employés ainsi que les adresses mails génériques
# Identification et comparaison des solutions possibles

### Serveur SMTP
- Exim : C’est serveur de messagerie électronique utilisé par le système d’exploitation Linux, il vise à être un logiciel de messagerie général et flexible avec des fonctionnalités étendue pour vérifier les e-mails entrants 
              Il est aussi sécurisé et facile à l’utilisation [Exim]( https://en.wikipedia.org/wiki/Exim)
- OpenSMTPD :  Il est open source et ses objectifs de conception comprennent la sécurité, la fiabilité, la configuration facile et le support des cas d'utilisation commune.
- Postfix : c'est un agent MTA (Mail Transfer Agent) qui a été conçu pour être plus rapide, plus facile à utiliser et sécurisé.
- Qmail : son architecture est modulaire et comporte un ensemble de commandes simples.
- Sendmail : Il est open source , il est charger de livraison de courrier , il est fortement critiqué pour être lent, complexe et difficile à maintenir par rapport à d'autres agents de transfert de courrier (MTA) comme Qmail et Postfix.

### Serveur POP/IMAP
- Courier Mail Server : Il est surtout reconnu pour son composant serveur IMAP. Un utilisateur n'est jamais directement en contact avec ce serveur mais utilise soit un client mail installé sur son terminal (Computer ou Smartphone), soit une messagerie web.  

- Cyrus :  il a été créé dans l'objectif d'une fiabilité et d'une évolutivité optimales, principalement utilisé pour gérer de très grandes quantités de comptes de courriel.

- Dovecot : il a été conçu avec un objectif de sécurité en premier. Il est open source et il utilise UNIX comme systèmes d’exploitation
 
## Comparatif (non finalisé)
                                                      
| Solution: SMTP |Système d'exploitation |IPV6	|  Documentation	|   License	| Active syncrone|
|---   |---	|---	|---	|---	|--- |
| Exim  |   Linux,  Windows(Via Cygwin),  macOS |   Oui | Complet   |   GPLv2+	|   No   |
| OpenSMTPD	|   Linux, macOS	|   Oui	|   Complet	|   ISC(Internet Système Consortium) gratuit	| No  |
| Postfix 	|  Linux, macOS 	|   Oui	|  Complet 	|   IBM License public	|  No | 
| Sendmail 	|  Linux, macOS	|   Oui	|   Complet  |  Sendmail License | No |

| Solutions:  POP/IMAP | Système d'exploitation 	|IPV6	|   Documentation	|   License	| Prix |
|---   |---	|---	|---	|---	|--- |
| Courier Mail Server  |   Linux, macOS	|   Oui	|   	|   Logiciel gratuit	|
| Cyrus	|    Linux, macOS |   Oui  |   	|   BSD License gratuit	| No   | 
| Dovecot 	|   Linux, macOS	|   Oui 	|   	|   MIT License gratuit, LGPL License gratuit	| No |
 

## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

