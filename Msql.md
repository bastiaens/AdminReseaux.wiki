# Procédure d'installation:

### Introduction:

MySQL est un système de gestion de bases de données relationnelles (SGBDR). Il est distribué sous une double licence GPL et propriétaire. Il fait partie des logiciels de gestion de base de données les plus utilisés au monde, autant par le grand public (applications web principalement) que par des professionnels, en concurrence avec Oracle, Informix et Microsoft SQL Server.

Dans le cadre du projet WoodyToys, MySQL est utilisé comme base de donnée du site b2b.

### Installation:

Le container MySQL est basé sur le dockerfile suivant :


Ce conteneur est optimisé pour être lié à un autre conteneur.

On construit l'image de MySQL disponible sur Dockerhub. Ceci est la méthode d'installation recommandée :

`docker pull centurylink/mysql`

On lance ensuite la commande run afin de lancer le conteneur. Dans les options de la commande run, il faut ouvrir le port 3306 nécessaire pour l'accès à MySQL et monter les volumes entre le conteneur et le serveur host afin de sauvegarder les fichiers.

    docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=***** -e MYSQL_DATABASE=***** -e MYSQL_USER=***** -e 
    MYSQL_PASSWORD=***** -v /srv/docker/mysql:/data centurylink/mysql

### Explication des variables d'environement

* MYSQL_ROOT_PASSWORD : Mot de passe pour l'utilisateur Root, Par défaut si le champ est vide.
* MYSQL_DATABASE : Crée une base de données automatiquement si le champ est mentionné.
* MYSQL_USER : Crée un utilisateur qui a accès a la base de donnée spécifié avec MYSQL_DATABASE.
* MYSQL_PASSWORD : Change le mot de passe pour l'utilisateur spécifié avec MYSQL_USER.

### Configuration

Par défaut, l'accès à MySQL est restreint à l'adresse IP LocalHost 127.0.0.1. Pour avoir accès à la base de données à distance, il faut modifier le fichier /etc/mysql/my.cnf.

On cherchera ensuite l’option « bind-address » où l’on indiquera l’IP du serveur sur le réseau qui accèdera à la base de données.

Lorsque la configuration est terminée, on relance le service pour que la nouvelle configuration soit prise en compte.

`sudo /etc/init.d/mysql restart`

