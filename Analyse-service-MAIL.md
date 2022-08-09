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
- Exim
- OpenSMTPD
- Postfix
- Qmail
- Sendmail

### Serveur POP/IMAP
- Courier Mail Server
- Cyrus
- Dovecot

## Comparatif (non finalisé)
                                                      
| Solution: SMTP |Système d'exploitation |IPV6	|  Documentation	|   License	| Prix |
|---   |---	|---	|---	|---	|--- |
| Exim  |   	|   Linux, Windows(Via Cygwin, macOS	|  Oui 	|   	|       |
| OpenSMTPD	|   	|   	|   	|   	|  |
| Postfix 	|   	|   	|   	|   	|  |
| Sendmail 	|   	|   	|   	|   	|  |

| Solutions:  POP/IMAP | Système d'exploitation 	|IPV6	|   Documentation	|   License	| Prix |
|---   |---	|---	|---	|---	|--- |
| Courier Mail Server  |   	|   	|   	|   	|
| Cyrus	|   	|   	|   	|   	|
| Dovecot 	|   	|   	|   	|   	|
 

## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

