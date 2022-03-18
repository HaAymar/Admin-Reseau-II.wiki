# Analyse service DNS

## Les besoins techniques

### 1. Cahier des charges 

### 2. Les éléments techniques
* Le SOA externe 

## Les solutions possibles
* PowerDNS
* BIND9
* DNSmasq
* Unbound

## La comparaison 
PowerDNS | BIND9 | DNSmasq | Unbound
---------|-------|---------|--------

## La solution choisie et ses détails
Nous avons choisi BIND9 comme solution que nous allons implémenter 

## Les éléments/étapes de configuration
* Création d'un container DOCKER 
* Installation de BIND9
* Implémenter BIND9 en tant que SOA externe
...