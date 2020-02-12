# Guide d'installation

## Connexion au serveur

Placez-vous dans votre répertoire contenant la clé ssh permettant de se connecter à l'instance AWS EC2 et lancer cette commande:

     ssh admin@63.34.240.248 -i KEY_RIA1_ANGULAR.pem

## Installer nginx

Lancez cette commande sur le serveur:

    sudo apt-get install nginx