# Organisation des configurations 

Les fichiers de configuration du service Interne se trouvent [ici](https://github.com/HaAymar/Admin-Reseau-II). 

## Les fichiers qui se trouvent dans le dossier du <b>SOA-INTERNE</b>:
- ```0.168.192.in-addr.arpa```  
- ```Dockerfile```  
- ```intranet.l1-4.ephec-ti.be```  
- ```named.conf```  
- ```resolv.conf```

On a le fichier ```named.conf``` qui représente le fichier principale de configuration:
| commandes  | Description  |
|------------|--------------|
|```allow-quey```| définit une liste d'adresses IP autorisées pour envoyer des requêtes vers le serveur. |
|```listen-on-v6 { none; };```|N'autorise pas la lecture des adresses ipv6.|
|```allow-recursion {none;};```| Il empêche le réorientation des requêtes |
|```recursion no:```| Il bloque la recursion |

configuration dans "named.conf"

```js
options {
        directory "/var/cache/bind";

        allow-query {
                192.168.0.2; //resolver
        };

        listen-on {
                127.0.0.1;
                192.168.0.3;//soa

        };
        listen-on-v6 { none; };

        pid-file "/var/run/named/named.pid";

        allow-recursion {none;};
        recursion no;
        //dnssec-enable no;
        //dnssec-validation no;

};

//Interne
zone "intranet.l1-4.ephec-ti.be" {
        type master;
        file "/etc/bind/intranet.l1-4.ephec-ti.be";
};

zone "0.168.192.in-addr.arpa" IN{

        type master;
        file "/etc/bind/0.168.192.in-addr.arpa";
};
```
## Fichiers de configuration dans le dossier du <b>Resolver </b>:
- Dockerfile  
- named.conf  
- resolv.conf

Configuration de zone dans le fichier "named.conf"
| commandes  | Description  |
|------------|--------------|
| allow-recursion {<br>127.0.0.1/32;<br>192.168.0.0/24;<br>192.168.1.0/24;<br>192.168.2.0/24;<br>192.168.3.0/24;<br>192.168.4.0/24;<br>192.168.5.0/24;<br>} ||
|```listen-on-v6 {none;};```||
|```allow-transfer {none;};```||
|```dnssec-enable no  et dnssec-validation no;```||

 ```js
zone "l1-4.ephec-ti.be" IN {
        type forward;
        forwarders { 51.68.226.111; };
        forward only;
};


zone "intranet.l1-4.ephec-ti.be" IN{
        type forward;
        forwarders { 192.168.0.3; }; //addresse du soa
        forward only;

};

```
## Fichier de configuration de samba

```

```
# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'un nouvel utilisateur

1. Ajouter un nouvel utilisateur
```
username <nom_utilisateur>
```
2. Ajouter un nouvel utilisateur dans la base de donée de Samba
```
usermod -aG sambashare <nom_utilisateur>
```
<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé

1. Supprimer l'utilisateur de la base de données samba
```
pdbedit -x <nom_utilisateur>
```

2. Supprimer le compte de l'utilisateur

```
userdel <nom_utilisateur>
```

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





