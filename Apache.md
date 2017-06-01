# Procédure d’installation

## Cahier des charges

L’entreprise dispose actuellement d’un site Web statique de présentation
de l’entreprise et de ses produits, à destination des clients potentiels.
Ce site est disponible à l’adresse 1 www.woodytoys.be. Elle souhaite également
disposer d’un site d’e-commerce B2B permettant aux revendeurs
de passer leurs commandes. L’adresse de ce site sera b2b.woodytoys.be.
Il s’agit bien sûr d’un site dynamique, nécessitant une base de données.
Enfin, l’ERP, accessible uniquement en interne, est disponible à l’adresse
intranet.woodytoys.be. Les employés doivent également avoir accès à Internet.


## Module 1 - Mise en place d’une infrastructure Web et DNS


### Introduction:

Le projet inclut un serveur apache qui a pour but de proposer trois sites différents. A savoir :

* Un site d'accueil présentant l'entreprise.
* Un b2b pour la consultation et la vente des produits. Ce site a accès à une base de donnée MySQL.
* Un intranet qui n'est donc accessible qu'aux employés de l'entreprise.

La création de ces différents sites a pu être possible grâce à l'utilisation d'une image docker.

### Installation:
Le container Apache est basé sur le dockerfile suivant:


Ce dockerfile crée un container apache et inclue également le support de PHP5, du SSL et php5-mysql

La commande docker run de base pourrait se résumer à celle-ci.

Nous précisons -it en paramètre afin de pouvoir rentrer dans le container en invite de commande, donnons un nom au container avec --name=name et déclarons les ports avec -p src:dest.

### Configuration:

## Hôtes virtuels basés sur le nom

Cette méthode est facile à implémenter et la plus conseillée. Il s'agit simplement d'associer plusieurs noms DNS à une seule adresse IP.

Après avoir lié les sites à la même adresse IP dans le DNS, nous allons créer un dossier dans le dossier /apache/sites dans les quel il y a un dossier b2b, html et intranet

Le but étant d'avoir accès à plusieurs sous-domaines, il est nécessaire de créer des virtual-hosts, dans notre cas trois. Ceci est le fichier apache.conf accessible dans apache/etc/sites-available. Il permet d'indiquer à Apache comment traiter la demande en fonction du sous-domaine choisi par l'utilisateur.

On crée donc le fichier apache.conf dans lequel on va configurer un virtualHost:

### Explication du fichier apache.conf:

* VirtualHost *:80 signifie que cette configuration est à considérer via le port public par défaut :80, c'est à dire sans port visible pour l'utilisateur.
* ServerAdmin reprend l'adresse mail de contact de l'administrateur ayant à charge ce site.
* ServerName indique l'url devant être saisie par l'utilisateur pour afficher le contenu qui s'y rapporte.
* ServerAlias est optionnel, il permet d'indiquer une seconde possibilité d'url permettant d'afficher le même contenu.
* DocumentRoot indique le chemin que doit suivre Apache pour afficher le contenu désiré. Nous avons choisi de nommer chaque dossier par l'url du site qui s'y rapporte mais ce n'est pas obligatoire. <url du site> peut-être remplacé par n'importe quoi pour autant que cela correspond au chemin des données à afficher

On peut ensuite placer le site dans son répertoire.

Pour se faire il est nécessaire de créer un dossier racine pour chaque sous-domaine.
Ensuite de donner les droits à l'utilisateur et d'y créer un fichier index.html et index.php.








