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

Le numéro de série doit être incrémenté à chaque changement dans le fichier de zone. En cas de multiples changements, une seule incrémentation suffit. Il permet aux serveurs de noms de savoir si il y a une nouvelle version de ce fichier. À chaque modification de votre zone vous devrez mettre à jour ce numéro.

La partie Name servers for the domain liste les serveurs de noms qui s'occupe de cette zone. Dans votre cas vous n'aurez peut-être pas deux serveurs mais un seul, voire plus. En réalité cela dépend uniquement de combien de serveurs DNS secondaires vous disposez. La partie Mail server déclare la liste des serveurs mx (mail exchange). Ce tutoriel ne s'attardera pas sur cette partie. La partie Aliases déclare les alias.

Il est maintenant possible d'ajouter des enregistrements DNS à la suite de la zone .


Lorsque la configuration est terminée, on relance le service pour que la nouvelle configuration soit prise en compte

`sudo /etc/init.d/bind9 restart`