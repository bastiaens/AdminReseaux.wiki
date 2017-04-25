#Procédure d'installation:

###Introduction:

MySQL est un système de gestion de bases de données relationnelles (SGBDR). Il est distribué sous une double licence GPL et propriétaire. Il fait partie des logiciels de gestion de base de données les plus utilisés au monde, autant par le grand public (applications web principalement) que par des professionnels, en concurrence avec Oracle, Informix et Microsoft SQL Server.

Dans le cadre du projet WoodyToys, MySQL est utilisé comme base de donnée du site b2b.

###Installation:

Le container MySQL est basé sur le dockerfile suivant :


Ce conteneur est optimisé pour être lié à un autre conteneur.

On construit l'image de MySQL disponible sur Dockerhub. Ceci est la méthode d'installation recommandée :

`docker pull centurylink/mysql`

On lance ensuite la commande run afin de lancer le conteneur. Dans les options de la commande run, il faut ouvrir le port 3306 nécessaire pour l'accès à MySQL et monter les volumes entre le conteneur et le serveur host afin de sauvegarder les fichiers.

    docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=***** -e MYSQL_DATABASE=***** -e MYSQL_USER=***** -e 
    MYSQL_PASSWORD=***** -v /srv/docker/mysql:/data centurylink/mysql