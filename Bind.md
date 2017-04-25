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

Editer le nouveau fichier pour la zone (/etc/bind/db.wt4.ephec-ti.be), Changer localhost par le FQDN de votre serveur, en laissant le point "." supplémentaire à la fin. Changer 127.0.0.1 par l'adresse IP du serveur de nom et root.localhost par une adresse mel valide, mais avec un point "." à la place de l'arobase "@". Laisser également le point à la fin. Créer un enregistrement de type hôte A pour le serveur de nom ns.wt4.ephec-ti.be :

`$ORIGIN wt12.ephec-ti.be.`
`$TTL 38400`
`wt12.ephec-ti.be.      IN      SOA    ns1.wt12.ephec-ti.be. hostmaster.wt12.ephec-ti.be. (`
                                        `1458005545 `
                                        `10800      `
                                        `3600      `
                                        `604800   `
                                        `38400 )    `



`wt12.ephec-ti.be.                    IN                NS                   ns1.wt12.ephec-ti.be.`
`ns1.wt12.ephec-ti.be.                IN                A                    IP de VPS`
`www.wt12.ephec-ti.be.                IN                A                    IP de VPS`
`b2b.wt12.ephec-ti.be.                IN                A                    IP de VPS`
`intranet.wt12.ephec-ti.be.           IN                A                    IP de VPS`