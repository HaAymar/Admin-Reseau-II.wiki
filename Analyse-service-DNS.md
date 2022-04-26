# Besoins techniques
  <b>DNS:</b> Domain Name System <br>
  Est un service informatique distribué utilisé qui traduit les noms de 
  domaine Internet en adresse IP ou autre enregistrement. Le serveur DNS 
  agit comme un annuaire que consulte un ordinateur au moment d'accéder à un autre ordinateur via un réseau 

 Le client souhaite que ses clients puissent avoir accès aux liste des sites web de la société que la société à mis en ligne.<br>
### Elément technique:<br>
 SOA externe: qui est une forme d'architecture de médiation et un modèle d'interaction applicative , il va nous permettre de mettre en œuvre des 
 couplage externe
    

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
- <b>A. BIND9</b>: C'est un serveur DNS le plus utilisé sur Internet, spécialement sur les systèmes de type UNIX et est devenu de facto standard
- <b>B. PowerDNS</b>: C'est un serveur libre DNS sous licence GNU GPL(General Public Licence.
- <b>C. DNSmasq</b>: C'est un serveur léger conçu pour fournir les services DNS,DHCP Bootstrap Protocol et TFTP(Trivial File Transfert Protocol)pour un petit réseau, voire pour un poste de travail.
- <b>D. Unbound</b>: C'est un résolveur DNS validateur, cache, récursif développé par NLnet Labs, VeriSign Inc.,Nominet, et Kirei, il est distribué sus licence BSD


## Comparatif 
| Propriétés | BIND9 | PowerDNS | DNSmasq | Unbound |  
------- | -------- | ------- | ------- | ------------
|IPv6 | Oui | Oui  | Non | Oui |
|Libre | Oui | Oui | Oui | Oui |
|Récursive | Oui | Oui | Non | Oui |
|Authoritative | Oui | Oui | Non | Non |
|Facile à utilisé | Oui | Oui | Oui| Oui |

1. BIND9, PowerDNS, DNSmasq, Unbound : https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/ <br>
2. Unbound : https://static.cinay.eu/htmldoc/Tutoriel%20DNS%20Unbound.html
3. BIND9 : https://www.astronomie-astrophotographie.fr/COMPUTING/Administration-Ubuntu-Serveur-INSTALLATION-DNS-SERVEUR-BERNIER-FRANCOIS.pdf
4. DNSmasq: https://www.linuxtricks.fr/wiki/dnsmasq-le-serveur-dns-et-dhcp-facile-sous-linux
5. PowerDNS: https://livingobjects.com/les-avantages-dune-bdd-pour-la-gestion-du-dns/


## Choix, descriptif précis et justification de la solution
BIND9:

Suite à l'analyse des service DNS, dans notre groupe nous avons choisie d'utiliser la solution du BIND9 comme résolveur parce que c'est le DNS le plus utiliser dans le monde. Vue la popularité qu'il porte et le nombre d'utilisateurs c'est à dire qu'il est fiable.<br><br>
En comparaison avec les autres DNS(PowerDNS, DNSmasq, Unbound), le BIND9 et le plus facile à utiliser. On l'a utilisé car le max d'étudiants l'ont choisi ce qui signifie qu'il est plus facile à trouvé des explications concernant ça configuration 

source: https://ns1.com/resources/bind-dns-pros-cons-and-alternatives


## Eléments de configuration

- [x] Installer Docker 
- [x] Se connecter avec le compte Docker
- [x] Créer un container Docker 
- [x] Installer BIND9 et l'implémenter en SOA externe 
- [x] Traiter les fichiers de configuration <br><br>
      * Fichier de Zone <br>
      * 3 fichiers de configuration :<br>
            * named.conf
            * named.conf.options
            * named.conf.local

- [x] Faire démarrer le serveur <br>
- [ ] Sécuriser le container

Source: https://doc.ubuntu-fr.org/bind9#:~:text=Le%20service%20DNS%20(Domain%20Name,se%20souvenir%20des%20adresses%20IP.

