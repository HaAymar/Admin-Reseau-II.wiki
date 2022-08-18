# Organisation des configurations 

Les fichiers de configuration du service Interne se trouvent [ici](https://github.com/HaAymar/Admin-Reseau-II). 

Les fichiers qui se trouvent dans le dossier du SOA-INTERNE:
- ```0.168.192.in-addr.arpa```  
- ```Dockerfile```  
- ```intranet.l1-4.ephec-ti.be```  
- ```named.conf```  
- ```resolv.conf```
On a le fichier ```named.conf``` qui représente le fichier principale de configuration:
| Commande | Description |
| -------- | ----------- |
|```allow-quey```||
|```listen-on-v6 { none; };```||
|```allow-recursion {none;};```||
|```recursion no:```||
# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'un nouvel utilisateur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'une nouvelle page web

<Liste des commandes avec explication de chaque étape>

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Fichiers /X/Y/logs.log
- Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Permissions incorrectes sur le fichier XXX  => La page demandée ne s'affiche pas
- ... 





