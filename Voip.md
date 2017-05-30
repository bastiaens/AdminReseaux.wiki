# Procédure d’installation

## Mise en place d’un service Voip 
### Introduction:


### Installation:

Premièrement commencer, créez dans un dossier asterisk (par exemple) 5 nouveaux fichiers : "Dockerfile", "extensions.conf", "sip.conf", "users.conf" et "voicemail.conf". Ensuite, reprener le code de chaqu'un des ces fichiers se trouvant sur  et collez le dans les fichiers que vous venez de créer. Le fichier "start.sh" se trouvant sur github ne sert à rien et n'est là qu'en cas de refonte du fichier "Dockerfile". Puis, dans le shell, faites la commande qui permet de construire l'image, ici asterisk

    sudo docker build -t asterisk .

et enfin lancer le contenaire:

    sudo docker run -it -d -p 9080:80 -p 5060:5060/tcp -p 5060:5060/udp -p 16384:16384/udp -p 16385:16385/udp -p 
    16386:16386/udp -p 16387:16387/udp -p 16388:16388/udp -p 16389:16389/udp -p 16390:16390/udp -p 16391:16391/udp -p 
    16392:16392/udp -p :16393/udp -p 16394:16394/udp asterisk

Le système de voix par IP est maintenant lancé et vous pouvez maintenant communiqué par telephone IP avec vos collègues.

### testez votre installation:

une fois l'image construit et le contenaire lancer, il vous vaudra tester si tout fonctionne bien et savoir comment appeler. Personnellement nous avons opter d'utiliser une application smartphone tel que (Zoiper). Ce logiciel support le protocol SIP (Session Initiation Protocol). Elle permet de rendre la communication multimédia (audio, vidéo et autres communications de données) possibles. Une l'application lancé, vous devez créer un nouveau compte (settings, account, +, manual configuration, SIP account). Donnez le nom que vous souhaitez à ce compte. Selectionnez le protocol SIP. Dans "UserID", indiquez le numero de l'utilisateur (A voir dans la liste qui suivera). Le "Domaine" sera "151.80.119.125". Le mot de passe sera celui associé au compte choisi (A voir dans la liste). Choisissez un Display Name (nom que les autres personnes verront). Enfin, "l'Authorization name" sera le même numéro que le "UserID". Clickez sur "OK". Vous êtes à présent connecté et vous pouvez maintenant appeler vos collègues par leur numéro dans la liste.

### Liste des numeros associer aux utilisateurs:

1XXX => Les secretaires

2XXX => Les ouvriers

3XXX => Les comptables

4XXX => Les commerciaux

5XXX => Les directeurs

Seul les secretaires peuvent appeler les directeurs

Seul les comptables peuvent appeler le 3999 (le premier comptable disponible)

### Ajout d'une redirection d'appel:

Suite au cahier des charges il nous est demandé de faire une redirection d'appel pour que la secrétaire puisse redirigé les appels vers la direction. Pour cela, il faudra faire une tout petite modification dans le fichier extension.conf.

Ajoutez la commandes suivantes(voir le code pour avoir un exemple -> extension.conf)

    exten => _5XXX,1,Dial(SIP/1001,20)

Dans notre cas le 5000 est la direction donc 5××× qui va être dirigé à 1001 qui est le secrétariat
(voir Liste des numeros associer aux utilisateurs).

### Liste des numeros des autre Entrepris de Groupe 17 :

6XXX  => Les secretaires                                                       
 
7XXX  => Les ouvriers                          

8XXX  => Les comptables                          

9XXX  => Les commerciaux                       

10XXX => Les directeurs


Pour entrer dans le contenair en mode et le debuger :
On a utilise ces commandes pour debuger et voir à l'intérieur et comprends la situation

  docker exec -ti Id_du_process bash
  cd /etc/asterisk
  asterisk -cvvvvvvvvvvvvvvvvvvr

Dans le fichier extension.conf :
  [remote]
  exten => _6XXX,1,Dial(SIP/g17/${EXTEN})

  exten => _7XXX,1,Dial(SIP/g17/${EXTEN})

  exten => _8XXX,1,Dial(SIP/g17/${EXTEN})

  exten => _9XXX,1,Dial(SIP/g17/${EXTEN})

  exten => _10XXX,1,Dial(SIP/g17/${EXTEN})

   [g17_incoming]

   include => secretariat

   include => labor

   include => comptabilite

   include => commerce

   include => direction



