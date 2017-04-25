# Procédure d'installation
### Introduction

Le service DNS (Domain Name Service) est un service TCP/IP permettant la correspondance entre un nom de domaine qualifié (FQDN : Fully Qualified Domain Name) et une adresse IP, par exemple www.wt12.ephec-ti.be = 193.55.221.76. Ainsi, grâce à DNS, il n'est pas nécessaire de se souvenir des adresses IP.

### Installation:

Dans le cadre du projet, nous avons sélectionné l'image suivante :


### Configuration:

Fichier de zone Pour ajouter une zone, et faire de BIND9 un serveur maître :

Editer le fichier named.conf.local :

`zone "wt4.ephec-ti.be" IN {
    type master;
    file "/etc/bind/db.wt12.ephec-ti.be";
};`