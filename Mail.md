# Mise en place d'un service mail

## Cahier des charges

L’entreprise disposant d’un nom de domaine, souhaite proposer une boîte
mail à l’ensemble de ses employés. Chaque employé doit donc disposer d’une
adresse mail type nom.prenom@<domaine>. En plus de cela, l’entreprise
souhaite également créer des adresses mail de service génériques (contact@<domaine>,
b2b@<domaine> par exemple), qui seront redirigées au besoin vers le ou les
employés responsables du service en question.
Les employés doivent pouvoir consulter leur courrier électronique et en
envoyer à l’aide d’un client mail classique (i.e. pas webmail) depuis
l’entreprise, mais ils doivent également être en mesure d’utiliser leur mail en
déplacement ou à domicile. 

## Introduction:

Sur cette page, nous allons expliquer comment nous avons configuré notre serveur mail.

## procédure d'installation:

Dans un dossier qui contiendra toutes les fichiers de config mail, puis créez dans ce dossier créez 2 nouveaux fichiers : "Dockerfile" et "start.sh". Creer 2 dossiers : "postfix" et "dovecot". Dans le dossier postfix, creer 3 ficheirs : "aliases", "main.cf" et "master.cf". Dans le dossier dovecot, creer 1 fichier : dovecot.conf. Copier-coller ensuite le contenu de ses fichiers se trouvant sur https://github.com/bastiaens/AdminReseaux/tree/master/MAIL et copier le contenu des fichiers dans les dossier venant d'être créer.

il nous suffit maintenant dans le shell, de faire la commande suivante pour créer l'image

sudo docker build -t mail .

et ensuite construire le contenaire grâce à la commande:

udo docker run -it -d -p 25:25 -p 143:143 -p 587:587 -p 993:993 mail

Le contenaire mail est maintenant lancé et vous pouvez à présent envoyer et recevoir des mails.

## IL encore des erreurs(mail marche pas)

Après avoir passer quelques semaines a trouver une solution pour faire fonctionner le mail, nous avons décider de faire les autres missions.Malheureusement nous avions plus eu le temps pour trouver et corriger l'implémentation du service mail.

