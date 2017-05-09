# Procédure d’installation

## Mise en place d’un service Voip 
### Introduction:

### Installation:

Premièrement commencer, créez dans un dossier asterisk (par exemple) 5 nouveaux fichiers : "Dockerfile", "extensions.conf", "sip.conf", "users.conf" et "voicemail.conf". Ensuite, reprener le code de chaqu'un des ces fichiers se trouvant sur  et collez le dans les fichiers que vous venez de créer. Le fichier "start.sh" se trouvant sur github ne sert à rien et n'est là qu'en cas de refonte du fichier "Dockerfile". Puis, dans le shell, faites la commande

    sudo docker build -t asterisk

qui permet de construire l'image, ici asterisk

    sudo docker run -it -d -p 9080:80 -p 5060:5060/tcp -p 5060:5060/udp -p 16384:16384/udp -p 16385:16385/udp -p 
    16386:16386/udp -p 16387:16387/udp -p 16388:16388/udp -p 16389:16389/udp -p 16390:16390/udp -p 16391:16391/udp -p 
    16392:16392/udp -p :16393/udp -p 16394:16394/udp asterisk

Le système de voix par IP est maintenant lancé et vous maintenant communiqué par telephone IP avec vos collègues.

AVEC DOCKER HUB

Dans un dossier quelconque, créez 4 nouveaux fichiers : "extensions.conf", "sip.conf", "users.conf" et "voicemail.conf". Copier-coller ensuite le contenu de ses fichiers se trouvant sur https://github.com/HE201408/projet_admin/tree/master/asterisk et collez le dans les fichiers ad-hocs.

Dans le shell, faites la commande

sudo docker run -it -d -p 9080:80 -p 5060:5060/tcp -p 5060:5060/udp -p 16384:16384/udp -p 16385:16385/udp -p 16386:16386/udp -p 16387:16387/udp -p 16388:16388/udp -p 16389:16389/udp -p 16390:16390/udp -p 16391:16391/udp -p 16392:16392/udp -p :16393/udp -p 16394:16394/udp he201408/asterisk

Le système de voix par IP est maintenant lancé et vous maintenant communiqué par telephone IP avec vos collègues.

### configuration:



