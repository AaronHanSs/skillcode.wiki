**INTRO**

- MySQL est un système de gestion de base de données relationnelles (SGDBR).

- Une base de données relationnelles est une base de données où l'information est organisée dans des tableaux à deux dimensions appelés des relations ou tables.

- Pratiquement tous les systèmes relationnels utilisent le langage SQL (The Structured Query Language, en français langage de requête structurée) pour interroger les bases de données.

***

**I - Présentation**

Le système de gestion de base de données Mysql se comporte par défaut :  

- Multi plateforme (seulement 2 OS non pris en charge pour le moment)

- Capable de prévenir la perte de données (data-loss prevention) et de garantir l'intégrité des données

- Particulièrement performant pour l'accès massif et rapide à des informations déjà présentes en base

- Capable de gérer le partitionnement des bases, pour garantir de bonnes performances et une haute disponibilité

- Dispose des fonctionnalités de base de données essentielles, mais n'est pas 100% respectueux du standard SQL

***


**II - Installation**

* Installer sous Linux

Dans le terminal, entrer :

`sudo apt-get install mysql-server mysql-client`

_mysql-server_ est le logiciel serveur mySQL et _mysql-client_ est le logiciel permettant de faire des requêtes sur un serveur mySQL



* Installer sous MAC OS

Se rendre sur le site de MySQL et télécharger [l'archive DMG](http://dev.mysql.com/downloads/mysql/#downloads)

Ouvrir le fichier "mysql-5.7.11-osx10.6-x86_64.pkg", qui permettra d'installer MySQL, suivre les instructions.

Dans son terminal :

`cd /usr/local/mysql`

`sudo ./bin/mysqld_safe`

Entrer son mot de passe, taper CTRL + Z, puis dans la console :

`bg`

Taper CTRL + D, puis quitter le terminal.

Pour définir son mot de passe : 

`/usr/local/mysql/bin/mysqladmin -u root password motdepasse`

Pour accéder au logiciel depuis le terminal, taper :

`echo 'export PATH=/usr/local/mysql/bin:$PATH' >> ~/.profile`

Redémarrer le terminal pour que les changements soient pris en compte. 


* Se connecter au client mysql

`mysql`

* Définir la localisation du serveur (l'hôte), le nom d'utilisateur et le mot de passe :

`mysql -h localhost -u root -pmotdepassetopsecret`

Autre syntaxe :

`mysql --host=localhost --user=root --password=motdepasse`

Ou, pour ne pas taper son mot de passe en clair :

`mysql -h localhost -u root -p`

* Se connecter

`mysql -u root -p`

* Se déconnecter

`Quit ou exit`

Se connecter en root n'étant pas très sécurisé, il vaut mieux créer un nouvel utilisateur :

`CREATE USER 'nom_utilisateur'@'localhost' IDENTIFIED BY 'motdepasse`

Puis on accorde les permissions à ce nouvel utilisateur :

`GRANT ALL PRIVILEGES ON * . * TO 'nom_utilisateur'@'localhost';`

Enfin :

`FLUSH PRIVILEGES;`

Pour se connecter avec ce nouvel utilisateur, il faut entrer :

`mysql -u nom_utilisateur -p`

* A chaque connexion, il faut préciser l'encodage :

`SET NAMES 'utf8';`

* On peut également le paramétrer par défaut. Aller dans le fichier suivant :

`/etc/mysql/my.cnf`

Puis ajouter à la fin de la section [mysqld] :

`character-set-server=utf8`

`skip-character-set-client-handshake`

Enfin, relancer MySQL :

`sudo service mysql restart`


***


# **III - CRUD**

 
#### Définir comment vos données sont stockées
   +  **CREATE DATABASE**  est utilisé pour créer une nouvelle base de données vide. 
   +  **DROP DATABASE**   est utilisé pour détruire complètement une base de données existante. 
   +  **CREATE TABLE**   est utilisé pour créer une nouvelle table dans laquelle vos données seront enregistrées. 
   +  **ALTER TABLE**   est utilisé pour modifier la définition d'une table existante. 
   +  **DROP TABLE**    est utilisé pour détruire complètement une table existante. 
  
  #### Manipuler vos données

  +  **SELECT** est utilisé quand vous voulez lire (ou sélectionner) vos données.  
  +  **INSERT** est utilisé quand vous voulez ajouter (ou insérer) de nouvelles données. 
  +  **UPDATE** est utilisé quand vous voulez modifier (ou actualiser) des données existantes. 
  +  **DELETE** est utilisé quand vous voulez enlever (ou supprimer) des données existantes. 
  +  **REPLACE** est utilisé quand vous voulez ajouter ou modifier (ou remplacer) des données existantes ou non. 
  + **TRUNCATE** est utilisé quand vous voulez vider (ou supprimer) toutes les données d'un modèle. 
         
 #### Spécifier le type de données
           
  +  **NOT NULL** : empêche d’enregistrer une valeur nulle pour une colonne.
  +  **DEFAULT** : attribuer une valeur par défaut si aucune données n’est indiquée pour cette colonne lors de l’ajout d’une ligne dans la table.

  +  **PRIMARY KEY** : indiquer si cette colonne est considérée comme clé primaire pour un index.

  +  **CHAR**(n) est un type de données qui respecte de la longueur dont n caractères stockée même si la longueur du texte est inférieure à n, il y aura alors un remplissage à blanc.

Exemple :
« toto » en CHAR(12) donne : "toto     "

 +  **VARCHAR**(n) est un type de données de longueur variable avec au maximum n caractères stockée + stockage de la longueur du texte (en général sur 2 octets) et pas de remplissage à blanc.

Exemple « toto » en VARCHAR(12) donne : 04"toto"
 

***


## I] CREATE 
 * créer une base de données: 
   `CREATE DATABASE nom_de_la_db`  ou `CREATE DATABASE IF NOT EXISTS nom_de_la_db` (pour être sur de créer une db qui n'existe pas encore )
 * créér une table :
    `CREATE TABLE nom_de_la_table`
 * Insérer une ligne en spécifiant toutes les colonnes :
   `INSERT INTO table VALUES ('valeur 1', 'valeur 2', …)`

   _Cette syntaxe possède les avantages et inconvénients suivants :_
   * Obliger de remplir toutes les données, tout en respectant l’ordre des colonnes.
*    Il n’y a pas le nom de colonne, donc les fautes de frappe sont limitées. Par ailleurs, les colonnes peuvent être renommées sans avoir à changer la requête.
*    L’ordre des colonnes doit resté identique sinon certaines valeurs prennent le risque d’être complétée dans la mauvaise colonne.

 * Insérer une ligne en spécifiant seulement les colonnes souhaitées :
  `INSERT INTO'table (nom_colonne_1, nom_colonne_2, ...
    VALUES ('valeur 1', 'valeur 2', …)`
  Cette deuxième solution est très similaire, excepté qu’il faut indiquer le nom     des colonnes avant « VALUES ».
  
  _On peut aussi insérer plusieurs lignes à la fois_
  ex :


`INSERT INTO client (prenom, nom, ville, age)
  VALUES
  ('Rébecca', 'Armand', 'Saint-Didier-des-Bois', 24),
  ('Aimée', 'Hebert', 'Marigny-le-Châtel', 36),
  ('Marielle', 'Ribeiro', 'Maillères', 27),
  ('Hilaire', 'Savary', 'Conie-Molitard', 58);`
***
## II] READ
récupérer de la donnée à partir de la base de données, les tables, les colonnes ou les lignes dans les colonnes . Pour cela on utilise le « **SELECT** » en précisant la ou les colonnes , et « **FROM** » pour sélectionner les tables dans lesquelles se trouvent les colonnes. On peut aussi cibler les alias des colonnes et ajouter des conditions afin de filtrer nos recherches.  

*  Sélectionner des colonnes d'une table :  
  `SELECT column1,column2,... FROM table;`
*  Récupérer des données de façon ordonnée :
  `SELECT column1,column2,...
        FROM table
        [ORDER BY column(s) [DESC]];` 
*  Récupérer l'alias d'une colonne :
   `SELECT column1 [AS alias1],
        column2 [AS alias2], …`
*  Sélection  par multiple critères :

  **Commande:** `SELECT [DISTINCT]                
        column1 [AS alias1],
        column2 [AS alias2], ...
        FROM table1 [alias1],
         table2 [alias2],...
        [WHERE condition(s)]
        [GROUP BY column(s)]
        [HAVING condition(s)]
        [ORDER BY column(s) [DESC]];`

 **Exemple:** `SELECT Points, COUNT(*) AS Cnt
       FROM Students S,Assignments A 
       WHERE S.StudentID=A.StudentID AND 
       A.AssignmentID=12
       GROUP BY Points
       HAVING Points > 10
        ORDER BY Cnt, Points DESC;`
***
## III] UPDATE

*  La syntaxe basique d’une requête utilisant UPDATE est la suivante :
 `UPDATE table
 SET nom_colonne_1 = 'nouvelle valeur'
 WHERE condition`

*  Mèttre à jour la base de données :


  **Commande:** `UPDATE table SET
        column1=value1,
        column2=value2,
        ...
        columnk=valuek
        [WHERE condition(s)];`

  **Exemple:** `UPDATE Students SET 
       LastName='Jones' WHERE
        StudentID=987654321;
 UPDATE Students SET 
       LastName='Jones', Major='Theatre' 
        WHERE StudentID=987654321 OR
      (MAJOR='Art' AND FirstName='Pete');`
***
## V] DELETE

*  La syntaxe pour supprimer des lignes est la suivante :
 `DELETE FROM table
   WHERE condition`
*  Supprimer la base de données:

**Commande:**`DELETE FROM table
        [WHERE condition(s)];
(Omit WHERE to delete all data)`  

**Exemple:** `DELETE FROM Students 
        WHERE LastName='Smith';
DELETE FROM Students 
        WHERE LastName like '%Smith%';
       AND FirstName='John';
DELETE FROM Students;`
 
pour plus de commandes et d'info voici une cheat sheet MYSQL : :http://cse.unl.edu/~sscott/ShowFiles/SQL/CheatSheet/SQLCheatSheet.html


le Site SQL: http://sql.sh/

***
#### Informations suplementaires

**Exporter des bases de donnée dans un fichier**

*  La commande suivante exportera le contenu de l’ensemble des bases de données du serveur vers le fichier serveur.sql, le mot de passe de l’utilisateur (ici root) vous sera demandé :

`mysqldump --all-databases -u root -p > serveur.sql`

*  Pour éviter la demande de mot de passe de l’utilisateur (utile lors de l’utilisation dans un script par exemple), il suffit de changer l’option -p en --password=mot_de_passe_root comme :

 `mysqldump --all-databases -u root --password=mot_de_passe_root > serveur.sql`

*  Pour n’exporter que le contenu d’une seule base, il est nécessaire de préciser son nom (par exemple ma_base ici) de la sorte :

 `mysqldump -u root --password=mot_de_passe_root ma_base > ma_base.sql`

**Lister l’ensemble des bases de données du serveur**
 
*  En SQL, pour connaitre l’ensemble des bases de données du serveur, la commande suivante est utilisée :

  `SHOW DATABASES;`

 ![](http://www.it-connect.fr/wp-content-itc/uploads/2013/08/MySQLShowGrants02.png)
  

*  La commande mysql fournit la possibilité d’utiliser directement du SQL en utilisant l’option -e (execute) de la sorte :

`mysql -u root -p -e "show databases;"`

 ![](http://www.it-connect.fr/wp-content-itc/uploads/2013/08/MySQLShowGrants02.png)

 Cela affiche le résultats brut de mysql. Pour l’utilisation simple dans un script on utilisera les options **-B** (qui enlève le formatage en colonne) et **-s** (qui enlève l’entête de colone). 

*  Ainsi la commande :

`mysql -u root --password=mot_de_passe_root -e "show databases;" -B -s`

_Elle affiche un résultat utilisable par un script sans demander de mot de passe, comme :_

* information_schema
* base1
* base2
* base3
* ...
***
**Ajouter des utilisateurs MySQL**

*  Dans un premier temps, on se connecte au serveur MySQL en root :
 
 `mysql -u root -p`

*  lancer la commande SQL de création d’utilisateur ("nouvel_user" avec un mot de passe "nouvel_user_mot_de_passe" auquel on donne tous les droits (uniquement depuis la machine, en localhost):

 `GRANT ALL PRIVILEGES ON *.* TO 'nouvel_user'@'localhost' IDENTIFIED BY 'nouvel_user_mot_de_passe' WITH GRANT OPTION;`

**Voir les utilisateurs disponibles**

 `select user,host from mysql.user;`

 ![](http://www.it-connect.fr/wp-content-itc/uploads/2013/08/MySQLShowGrants01.png)

**Voir les droits d’un utilisateur sur les bases de données**

       `show grants for "nom_du_user"@"localhost";`

   _ Nous voyons alors les différents droits de'un utilisateur ic par exemple “neoflow”, sur les bases de données du serveur._

 ![](http://www.it-connect.fr/wp-content-itc/uploads/2013/08/MySQLShowGrants03.png)

**Administration des utilisateurs**

* Exemple : ajouter un utilisateur 'toto' et lui donner accès uniquement à la base 'donnees_de_toto':

        `INSERT INTO user(host,user,password) VALUES('localhost','toto',PASSWORD('toto_pass'));`


        `INSERT INTO db VALUES('localhost','toto','donnees_de_toto','Y','Y','Y','Y','Y','Y','Y','Y','Y');`

      _N'oubliez pas que le mot de passe doit être encrypté._
      _Il est généré à l'aide de la fonction PASSWORD() de MySQL._

* Pour le changer :

   `UPDATE user SET password=password('nouveau_mot_de_passe')
       WHERE user='toto';`

**Droits des utilisateurs**
    
    Ajout de droits

* Exemple 1 : donner à l'utilisateur 'toto' tous les droits d'accès à toutes les bases à partir de n'importe quelle machine.

   _Sous UNIX_ 

   ` GRANT ALL PRIVILEGES ON *
      TO toto
    IDENTIFED BY 'password';`

* Exemple 2 : donner à tout le monde les droits de consultation de la base Fournisseurs.

   _Sous UNIX_
 
   `GRANT SELECT ON Fournisseurs
     TO PUBLIC;`

* Exemple 3 : donner à user1 et user2 le droit de mise à jour sur la base Fournisseurs.

   _Sous UNIX_
 
   `GRANT UPDATE ON Fournisseurs
     TO user1,user2;`

**Suppression de droits**

  _La commande de suppression est sensiblement la même que celle d'ajout._
 
* Exemple : supprimer à user1 le droit de mise à jour sur la base Fournisseurs.

 _Sous UNIX_
 
 `REVOKE UPDATE ON Fournisseurs
   TO user1;`





**IV - Conclusion**




***
