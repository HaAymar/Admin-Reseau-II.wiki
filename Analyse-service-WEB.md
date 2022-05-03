# Besoins techniques

Traduction du CdC en besoins techniques.  

Le client veux 2 sites web : 
- Un site de vitrine statique (HTML et CSS)
- Un site b2b dynamique de vente en ligne lié à une base de donnée (PHP et MYSQL)

Le code source des 2 sites étant déjà préexistant, le client ne nous demande pas de concevoir ces sites web.


Par ex : Le client a besoin de sauvegarder 2000  photos chaque mois => il faut une solution de stockage avec backup, capable de sauvegarder 2000 photos * 5 Mo par mois.  Le client souhaite que sa solution soit valable au moins 4 ans => Il faut prévoir un stockage de minimum 500 Go, soit sur le cloud, soit en local.  

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
- Apache 
- Nginx
- Node.js
- Lighttpd 

## Comparatif

| Solution |Gratuit 	|HTTPS|  Hébergement virtuel  	|  IPV6 | FastCGI |
|---   |---	|---	|---	|---	|---  |
| Apache |   	|   	|   	|   	|     |
| Nginx |   	|   	|   	|   	|     |
| Node.js |   	|   	|   	|   	|     |
| Lighttpd |   	|   	|   	|   	|     |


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