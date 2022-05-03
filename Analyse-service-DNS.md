# Besoins techniques
  <b>Serveur DNS:</b> Domain Name System <br>
  Il s'agit d'un service qui va traduire un nom de domaine dans IP.<br>
  Celui-ci permettra aux utilisateurs d'accéder au site sans avoir à saisir une adresse IP mais son nom de domaine.
  
Le client souhaite que ses clients soient en mesure d'accéder à son site web http://www.woodytoys.be de sa société woodytoys.<br>
### Elément technique:<br>
 SOA (Service Oriented Architecture): C'est un modèle de structure qui fourni les ressources critiques de validation des noms de domaines existant dans le serveur DNS 

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
* A. BIND9</b>: C'est un serveur DNS le plus utilisé sur Internet, spécialement sur les systèmes de type UNIX et est devenu de facto standard
* B. PowerDNS</b>: C'est un serveur libre DNS sous licence GNU GPL(General Public Licence.
* C. DNSmasq</b>: C'est un serveur léger conçu pour fournir les services DNS,DHCP Bootstrap Protocol et TFTP(Trivial File Transfert Protocol)pour un petit réseau, voire pour un poste de travail.
* D. Unbound</b>: C'est un résolveur DNS validateur, cache, récursif développé par NLnet Labs, VeriSign Inc.,Nominet, et Kirei, il est distribué sus licence BSD


## Comparatif 
| Propriétés | BIND9 | PowerDNS | DNSmasq | Unbound |  
------- | -------- | ------- | ------- | ------------
|IPv6 | Oui | Oui  | Non | Oui |
|Libre | Oui | Oui | Oui | Oui |
|Récursive | Oui | Oui | Non | Oui |
|Authoritative | Oui | Oui | Non | Non |
|Facile à utilisé | Oui | Oui | Oui| Oui |

1. BIND9, PowerDNS, DNSmasq, Unbound  
2. Unbound  
3. BIND9 
4. DNSmasq
5. PowerDNS

Sources:<br>
* [1](https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/)<br>
* [2 (A)](https://static.cinay.eu/htmldoc/Tutoriel%20DNS%20Unbound.html)<br>
* [3 (B)](https://www.astronomie-astrophotographie.fr/COMPUTING/Administration-Ubuntu-Serveur-INSTALLATION-DNS-SERVEUR-BERNIER-FRANCOIS.pdf)<br>
* [4 (C)](https://www.linuxtricks.fr/wiki/dnsmasq-le-serveur-dns-et-dhcp-facile-sous-linux)<br>
* [5 (D)](https://doc.ubuntu-fr.org/unbound)<br>
## Choix, descriptif précis et justification de la solution
BIND9:

Suite à l'analyse des service DNS, dans notre groupe nous avons choisie d'utiliser la solution du BIND9 car il est totalement complet pour les besoins du client le plus utiliser dans le monde. Vue la popularité qu'il porte et le nombre d'utilisateurs c'est à dire qu'il est fiable.<br><br>
En comparaison avec les autres DNS(PowerDNS, DNSmasq, Unbound), le BIND9 et le plus facile à utiliser. On l'a utilisé car le max d'étudiants l'ont choisi ce qui signifie qu'il est plus facile à trouvé des explications concernant ça configuration 

source: https://ns1.com/resources/bind-dns-pros-cons-and-alternatives

## Schéma réseau


## Eléments de configuration

- [x] Installer Docker 
- [x] Se connecter avec le compte Docker
- [x] Créer un container Docker 
- [x] Installer BIND9 et l'implémenter en SOA externe 
- [x] Traiter les fichiers de configuration <br>
       * Fichier de Zone <br>
       * 3 fichiers de configuration<br>
- [x] Faire démarrer le serveur <br>
- [ ] Sécuriser le container
Source: https://doc.ubuntu-fr.org/bind9#:~:text=Le%20service%20DNS%20(Domain%20Name,se%20souvenir%20des%20adresses%20IP.

## Bibliographie
| Numéros | Nom | Auteurs | Dates | Liens |
---|-----|-----|-------|------------
| I | Comparatif | Kibet John | September 22, 2021 | [Lien vers le site](https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/)|
| II | Unbound |Inconnu | Inconnu | [Lien vers le site](https://static.cinay.eu/htmldoc/Tutoriel%20DNS%20Unbound.html) |
| III | BIND9 | BERNIER François | 2012-2013 | [Lien vers le site](https://www.astronomie-astrophotographie.fr/COMPUTING/Administration-Ubuntu-Serveur-INSTALLATION-DNS-SERVEUR-BERNIER-FRANCOIS.pdf) | 
| IV | DNSmasq | Inconnu | Inconnu | [Lien vers le site](https://www.linuxtricks.fr/wiki/dnsmasq-le-serveur-dns-et-dhcp-facile-sous-linux) |
| V | PowerDNS | Stephane Arobase | Dernière modification: Le 21/03/2021 | [Lien vers le site](https://doc.ubuntu-fr.org/pdns) |
 
