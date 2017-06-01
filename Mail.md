# Mise en place d'un service mail

## Cahier des charges

 

## Introduction:

## procédure d'installation:

Dans un dossier qui contiendra toutes les fichiers de config mail, puis créez dans ce dossier créez 2 nouveaux fichiers : "Dockerfile" et "start.sh". Creer 2 dossiers : "postfix" et "dovecot". Dans le dossier postfix, creer 3 ficheirs : "aliases", "main.cf" et "master.cf". Dans le dossier dovecot, creer 1 fichier : dovecot.conf. Copier-coller ensuite le contenu de ses fichiers se trouvant sur https://github.com/bastiaens/AdminReseaux/tree/master/MAIL et copier le contenu des fichiers dans les dossier venant d'être créer.

il nous suffit maintenant dans le shell, de faire la commande suivante pour créer l'image

sudo docker build -t mail .

et ensuite construire le contenaire grâce à la commande:

udo docker run -it -d -p 25:25 -p 2525:2525 -p 143:143 -p 587:587 -p 993:993 mail

Le contenaire mail est maintenant lancé et vous pouvez à présent envoyer et recevoir des mails.

