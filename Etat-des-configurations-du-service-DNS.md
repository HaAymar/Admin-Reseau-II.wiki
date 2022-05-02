# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées (cfr [lien vers la liste des tâches de l'analyse](https://github.com/HaAymar/Admin-Reseau-II/wiki/Analyse-service-DNS)). 

Voici les fonctionnalités qui fonctionnent : 

* le container docker est créé
* le SOA est configuré 
* le docker est fonctionnel
* le SOA est fonctionnel
* Les records nécessaire pour le fonctionnement des sites web 
* Les records nécessaire pour le fonctionnement du mail 
* Les records nécessaire pour le fonctionnement de la Voip


Ne fonctionnent pas : 


* la sécurisation du container n'est pas encore faite
* Il manque le record TXT de la clé publique nécessaire pour la sécurisation du service mail

# Sources utilisée lors de la configuration du DNS
* Slides du cours
* [Vérification de la syntaxe des ficher](https://opensharing.fr/commandes-linux-named-checkconf) rédigé le 18 décembre 2016, consulté entre le 21 avril et le 2 mai 2022
* [Record pour la Voip](https://www.nurango.ca/blog/using-sip-srv-records) rédigé le 1 février 2018, consulté le 2 mai 2022