# Mise en place d'un service mail

## Cahier des charges

 

## Introduction:

## procédure d'installation:

Dans un dossier qui contiendra toutes les fichiers de config mail, puis créez dans ce dossier créez 2 nouveaux fichiers : "Dockerfile" et "start.sh". Creer 2 dossiers : "postfix" et "dovecot". Dans le dossier postfix, creer 3 ficheirs : "aliases", "main.cf" et "master.cf". Dans le dossier dovecot, creer 4 fichiers : "10-auth.conf", "10-mail.conf", "10-master.conf" et "10-ssl.conf". Copier-coller ensuite le contenu de ses fichiers se trouvant sur https://www.github.com/HE201408/projet_admin/tree/master/mail et collez le dans les fichiers ad-hocs.

Dans le shell, faites la commande

sudo docker build -t mail .

et ensuite