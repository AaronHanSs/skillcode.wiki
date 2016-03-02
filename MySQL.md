**I - Présentation**


***


**II - Installation**

_Installer sous Linux_

Dans le terminal, entrer :

`sudo apt-get install mysql-server mysql-client`

(mysql-server = logiciel serveur mySQL
mysql-client = logiciel permettant de faire des requêtes sur un serveur mySQL)

Se connecter au client mysql

`mysql`

Définir la localisation du serveur (l'hôte), le nom d'utilisateur et le mot de passe :

`mysql -h localhost -u root -pmotdepassetopsecret`

Autre syntaxe :

`mysql --host=localhost --user=root --password=motdepasse`

Ou, pour ne pas taper son mot de passe en clair :

`mysql -h localhost -u root -p`

Se connecter

`mysql -u root -p`

Se déconnecter

`Quit ou exit`

Se connecter en root n'étant pas très sécurisé, il vaut mieux créer un nouvel utilisateur :

`GRANT ALL PRIVILEGES ON elevage.* TO 'nom_utilisateur'@'localhost' IDENTIFIED BY 'mot_de_passe';`

Pour se connecter avec ce nouvel utilisateur, il faut entrer :

`mysql -u nom-utilisateur -p`

A chaque connexion, il faut préciser l'encodage :

`SET NAMES 'utf8';`


***


**III - CRUD**


***



**IV - Conclusion**




***
