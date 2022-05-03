# Besoins techniques

Traduction du CdC en besoins techniques.  

Le client a besoin 2 sites web publique: 
- Un site de vitrine statique (HTML et CSS)
- Un site b2b dynamique de vente en ligne lié à une base de donnée (PHP et MYSQL)

Le code source des 2 sites étant déjà préexistant, le client nous demande de concevoir le prototype avec des sites web simple.
Pour le site dynamique, le client aura besoin d'une base de donnée qui ne pourra être accessible que depuis l'intérieur de l'entreprise.


# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
- Apache 
- Nginx
- Node.js
- Lighttpd 

## Comparatif

| Solution |Gratuit 	|HTTPS|  Hébergement virtuel |  IPV6 | FastCGI | stack intégrant MYSQL et PHP | Reverse Proxy Intégré|
|---   |---	|---	|---	|---	|---  |---  |---  |
| Apache |  Oui |  Oui 	|  Non 	|  Oui 	|  Oui   |  Oui   | Non |
| Nginx |   Oui	|  Oui	|  Oui 	|  Oui	|  Oui   |  Oui   | Oui |
| Node.js |  Oui |  Oui |  Oui	|  Oui 	|  Oui   |  Non   | Non |
| Lighttpd |  Oui | Oui |  Oui 	|  Oui	|  OUi   |  Non   | Non |


## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- [x] Installer les disques durs dans les slots prévus. 
- [x] Connecter le NAS au réseau local et le démarrer.  Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation. 
- [ ] Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers
- [ ] ... 
- [ ] ... 

# Sources utilisées : 
- https://www.tecmint.com/best-open-source-web-servers/ dernière mise a jours le 29 juillet 2020, consulté le 3 mai 2022