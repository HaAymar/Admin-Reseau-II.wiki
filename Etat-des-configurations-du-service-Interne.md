# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées [(cfr)](https://github.com/HaAymar/Admin-Reseau-II). 

## Contenu dans le fichier named.conf du SOA INTERNE:
### I. Options de configuration:

```js
options {
        directory "/var/cache/bind";

        allow-query {
                192.168.0.2; //resolver
                127.0.0.1/32;
        };

        listen-on {
                any;

        };
        allow-transfer {none;};
        listen-on-v6 { none; };

        pid-file "/var/run/named/named.pid";

        allow-recursion {none;};
        recursion no;
        //dnssec-enable no;
        //dnssec-validation no;

};

```
### II. La zone interne

```js
zone "intranet.l1-4.ephec-ti.be" {
        type master;
        file "/etc/bind/intranet.l1-4.ephec-ti.be";
};

``` 
### III. Le fichier de zone ```intranet.l1-4.ephec-ti.be``` de la zone interne

```js

```
