# Infrastructure de partage de fichiers
## Cahier des charge
* Chaque employé doit pouvoir disposer de son répertoire personnel, de même que le directeur et la secrétaire
* Chaque groupe d’employés doit disposer d’un répertoire commun
* Les employés doivent pouvoir accéder aux fichiers partagés via l’explorateur natif du système
* Le système doit pouvoir être backupé facilement
* Les employés doivent avoir la possibilité d’accéder à leurs fichiers en déplacement (PC portable ou smartphone).

## Introduction
Sur cette page, nous allons expliquer comment nous avons configuré notre serveur de partage de fichier. 

Premièrement, nous avons choisis d'utiliser owncloud comme solution de partage, car ce logiciel est facile à installer et à configurer. 

Par ailleurs, il est disponible gratuitement, et est accessible pour tout utilisateur grâce à n'importe quel navigateur web, sur n'importe quelle machine. Son interface graphique rend son utilisation très facile et intuitive. 

## Procédure d'installation 
Pour installer owncloud sur docker, il suffit d'entrer la commande suivante: docker run -d -p 80:80 owncloud:latest
-d car ce container tournera en arrière plan
-p 80:80 pour mapper le port 80 de notre container à notre VPS
owncloud:latest on utilise la dernière image officielle de owncloud


Afin d'accéder facilement à ce cloud, nous avons ajouté une entrée DNS correspondant au vps sur lequel était installé owncloud à: [owncloud.wt12.ephec-ti.be](owncloud.wt12.ephec-ti.be)

Ensuite, il suffit de configurer owncloud via l'interface graphique, une foi connecté avec le compte administrateur.
Nous avons spécifié la possibilité de partager des fichiers entre différents groupes, créés nos utilisateurs ainsi que nos différents groupes.

### Notre compte d'administration est root.

### Nos utilisateurs sont:
* commercial1
* commercial2
* comptable1
* comptable2
* directeur
* ouvrier1
* ouvrier2
* secretaire1
* secretaire2

### Les groupes créés sont:
* comemrcial
* comptable
* directeur
* ouvrier
* admin
* secretaire

Nous avons créés des dossiers pour chaque groupes avec notre compte root, que nous avons partagé avec les différents utilisateurs concerné. Ce partage se spécifie en entrant dans les détail de chaque dossiers créés.

Il ne nous reste plus qu'à configurer un lien lecteur réseau pour accéder aux fichiers partagés via l'exporateur de fichier natif.
Pour ce faire, nous avons:
suivie un petit tutoriel, voici le lien [tutoriel](https://www.it-connect.fr/connexion-en-webdav-a-owncloud-sous-windows/)




 