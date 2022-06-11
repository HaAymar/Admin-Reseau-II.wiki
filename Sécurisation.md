# Analyse de sécurité

## Identification des risques
1. Utilisation de failles de sécurité du système
2. Connection en root par une personne malveillante 
3. Utilisation de la méthode "Brute Force" avec le protocole SSH afin de trouver un mot de passe permettant une connexion au VPS
4. Stockage des mots de passe sur GitHub
5. Ouverture de port non nécessaire au fonctionnement des services

## Contre-mesures contrant les risques identifiés
1. Effectuer les mises à jours d'Ubuntu dès qu'elle sont disponible
2. Désactivation de la connexion en root
3. Modification du port de connexion en SSH
4. Mise en place de Fail2Ban
5. Suppression des mots de passes de GitHub
6. Fermer les ports non utilisé ou ne nécessitant pas d'être accessible de l'extérieur du VPS
7. Configuration d'un firewall

## Choix des contre-mesures mises en place et justification. 
### Utilisation de failles de sécurité du système

Afin de limiter les risque d'utilisation des potentielles failles de sécurité d'Ubuntu, nous avons fait les mises à jour disponibles.

Commandes utilisées : `apt-get update` et `apt-get upgrade`

### Connexion en root par une personne malveillante 

Nous avons désactivé la connexion en SSH à l'utilisateur root de nos VPS.

Pour ce faire nous avons modifié le fichier `/etc/ssh/sshd_config`. Dans ce fichier, nous avons modifié la valeur de la variable `PermiRootLogin`.

![image](https://user-images.githubusercontent.com/56791491/172586549-b3d6ad00-543f-41c6-a7ca-81cee506e16f.png)

Cependant le mot de passe est toujours demandé lorsque quelqu'un tente de se connecter en root. Ne disposant pas du mot de passe root nous ne pouvons pas déterminer si la connexion en root est bien refusée.

![image](https://user-images.githubusercontent.com/56791491/172704371-57fd79b6-30a8-4c7b-8e69-2cf774083563.png)


### Utilisation de la méthode "Brute Force" avec le protocole SSH afin de trouver un mot de passe permettant une connexion au VPS
1. Nous avons mis en place Fail2Ban afin de limiter le nombre de tentatives qu'un attaquant peut faire. 
Le fonctionnement de Fail2Ban consiste à placer les adresses IP de machine ayant entré trop de fois un mauvais password dans des blacklists appelées des "jails". Une adresse IP mise dans la jail pourra retenter de faire une authentification ssh lorsque un délai, défini dans la configuration de Fail2Ban, sera arrivé à son terme.

>Nous avons décidé de modifier la valeur bantime qui était fixée par défaut à 10 minutes et de la fixer à un jour, ce qui limitera les tentatives de Brut Force

![image](https://user-images.githubusercontent.com/56791491/172610253-aa48dcda-7fa9-408d-a9ee-15d4577c12a9.png)



>Nous avons ensuite activé Fail2Ban pour le service sshd et redémarré le service Fail2ban afin de prendre en compte les modifications.

![image](https://user-images.githubusercontent.com/56791491/172610155-6a3d8657-a41a-4cd3-873b-afdbd53830d6.png)


![image](https://user-images.githubusercontent.com/56791491/172611565-cc52fc00-92ec-4676-b8d0-f2c45e427a13.png)

![image](https://user-images.githubusercontent.com/56791491/172653710-322faa08-b78b-4749-8342-befc1405364d.png)



2. Nous avons modifié le numéro de port utilisé par défaut pour les connexions SSH 
La majorité des tentatives de connexion venant de bot utilisent le port 22 qui est le port par défaut. Nous avons donc modifié le port utilisé par SSH en   
modifiant la variable `Port` du fichier `/etc/ssh/sshd_config`. Ensuite nous avons redémarré le service afin que les modifications soit prises en compte

![image](https://user-images.githubusercontent.com/56791491/172589335-f939562a-f5be-45fb-b3c7-1d32fd1abadc.png)

![image](https://user-images.githubusercontent.com/56791491/172703731-4c525e23-3b1c-4435-910e-2a83c067a4b3.png)


### Stockage des mots de passe sur GitHub

Nous avons supprimé tous les mots de passe présents dans les fichiers commités sur GitHub. Ils ont tous été remplacés par la valeur [password]. Il faudra à présent directement demander à l'administrateur du service pour connaitre un mot de passe ou alors consulter les fichier sur le serveur.

### Fermeture de port non nécessaire au fonctionnement des services

Nous avons vérifié grâce à nmap que seuls les ports nécessaires à nos services étaient ouverts. 

![image](https://user-images.githubusercontent.com/56791491/172651533-3b952328-ff47-4564-9ed7-0000493813f6.png)

- Sur 176.96.231.164 il y a le DNS externe (53) et le serveur mail (25, 143, 587, 993)
- Sur 176.96.231.163 il y a le service web(80) dont l'implémentation n'est pas finie
- Sur 176.96.231.162 il n'y a aucun service


### Configuration d'un firewall

Nous avons choisit de mettre en place le firewall "UFW" afin de limiter les connexion autorisées au ports nécessaires au services implémenté. Par défaut UFW bloque toutes les connexion entrantes n'ayant pas été précisées dans des règles, nous ne devrons donc que lui préciser quelles sont les connexion que nous voulons autoriser.

Nous avons dans un premier temps configurer UFW afin d'autoriser les connexion SSH via le nouveau port configuré (12322)

`sudo ufw allow 12322 comment 'SSH'`

Ensuite nous avons activé UFW sur chaque VPS
`sudo ufw enable`

Enfin, nous avons ajouté des règles en fonction des services actuellement implémenté sur les différents VPS via la même commande que celle utilisé pour le trafic SSH 
 - VPS de Vincent : DSN externe et Mail 

![image](https://user-images.githubusercontent.com/56791491/173191125-fc789766-640f-4aa9-bb88-dc4b821b38b2.png)
 - VPS de Aymar : Web (non terminé)

![image](https://user-images.githubusercontent.com/56791491/173191464-73f02d4d-ed0e-4705-bc6e-c05609019433.png)
 - VPS de Serge : Aucun 

![image](https://user-images.githubusercontent.com/56791491/173191247-347baa5a-9628-47e0-adb7-95c4454db554.png)

### Connexion par clé 

Nous avons mis en place la connexion par clé pour l'utilisateur vincent sur les 3 VPS en utilisant PuTTy et PuTTy key generator  

![image](https://user-images.githubusercontent.com/56791491/173196962-8d43feb9-4b3d-4356-8c70-b3a83b4b25a6.png)


## Identification des risques résiduels (non-couverts par des contre-mesures)
- Les attaques de Brute Force ne peuvent pas être évitées mais nous en avons grandement réduit le nombre.
- L'utilisateur root est toujours accessible par une personne étant connectée en ssh au serveur par un autre utilisateur
- De nouvelles failles de sécurités peuvent être découvertes à tout moment, il faudra donc faire attention à faire régulièrement les mises à jour