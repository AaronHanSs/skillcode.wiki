![logo postgresql](https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcSD-YGVJJlJPpezsRMmqZOwXXgXN_8nlFgNVKwJH2zvh-TsjMn8)
#PostgreSQL

PostgreSQL est un systèmes de gestion de bases de données relationnelles (SGDBR), OpenSource, développé à l'origine par l'université de Berkeley. Successeur du projet de base de données Ingres développé par Michael Stonebraker, PostgreSQL résulte de la contraction de POST-INGRES.
Il a longtemps été mis de côté par les développeurs car non compatible avec Windows, ce qui a été corrigé depuis la version 8.0.
A l'écriture de ce wiki, la version stable la plus récente est la 9.5

##PostgreSQL fournit :

- un langage d'administration (création de base, d'utilisateurs)

- un langage d'interrogation de données basé conforme à SQL

- des extensions C, C++, perl, php, python, Ruby, etc.

##Comparaison postgresql/mysql

- Mysql est plus rapide pour les petits volumes de données (inférieur à 1G environ)

- Mysql est plus jeune

- Postgresql est plus ancien, a plus de fonctionnalités, est plus respecte ieux les normes SQL, a une meilleure cohérence

- Postgresql est plus complexe à configurer

- Communauté postgresql est plus active

  
##Installation Mac  
  
Si vous êtes sous mac, consultez le lien suivant :  
https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-ruby-on-rails-application-on-ubuntu-14-04  
*(très peu de différences avec l'installation Linux)*  


##Installation Linux  
  
   
- `sudo apt-get update`  

- `sudo apt-get install postgresql`  

- `sudo apt-get install postgresql postgresql-contrib`  *<=  installe des fonctionnalités et utilitaires supplémentaires*  

- `sudo apt-get install postgresql-(version)` *<= pour choisir sa version*  

###Connexion / Création & suppression de Rôle  
Le rôle par défaut est “postgres”  
####En local:  
- Pour se connecter sous ce rôle:  
`sudo -i -u postgres`   
- Une fois connecté, pour créer un nouveau rôle:  

`createuser –interactive` (choix du nom, superuser ou non, créateur de DB ou non, créateur de nouveaux rôles ou non)  
- Pour afficher tous les rôles:  

`psql` <= pour entrer dans l'invite de commande postgres  
`\du`   
`\q` <= pour quitter l'invite de commandes  
`exit` pour revenir sous l'utilisateur principal  

####Sur serveur:  
- `Ssh example@vps233000.ovh.net` <= pour se connecter au serveur  
Même procédure:  
- Pour se connecter sous ce rôle:  
`sudo -i -u postgres`  
- Une fois connecté, pour créer un nouveau rôle:  
`createuser –interactive` (choix du nom, superuser ou non, créateur de DB ou non, créateur de nouveaux rôles ou non)  
- Pour afficher tous les rôles:  
`psql`  <= pour entrer dans l'invite de commande postgres  
`\du`  
`\q` <= pour quitter l'invite de commandes  
`exit` pour revenir sous l'utilisateur principal  

####Dans l'invite de commande psql, on peut également créer des rôles en leur spécifiant des attributs/des permissions  
- `CREATE ROLE name LOGIN;`  
- `CREATE USER name ;`  
(CREATE USER est équivalent à CREATE ROLE sauf que CREATE USER intègre LOGIN par défaut, alors que CREATE ROLE non.)  

- `CREATE ROLE name SUPERUSER;`  <= pour créer un super-utilisateur  
- `CREATE ROLE name CREATEDB;`   <= pour lui permettre de créer des DB  
- `CREATE ROLE name CREATEROLE;` <= pour lui permettre de créer d'autres rôles  

- Supprimer un rôle:  
`DROP ROLE name;`  

##Gestion de Database  
#####Créer une Database  

- Depuis le shell:  
`createdb dbname`  
`createdb -O rolename dbname`  Pour créer une DB pour un autre rôle  
- Depuis les commandes SQL:  
`CREATE DATABASE dbname;`  
`CREATE DATABASE dbname OWNER rolename;`  

#####Supprimer une Database  
- Depuis le shell:  

`dropdb dbname`  

- Depuis l'invite de commande SQL:  

`DROP DATABASE dbname;`  

#####Lister les Database  
- Depuis l'invite de commande SQL:  

`\l`  

`:q` pour sortir  
####Accéder à une Database  
`psql dbname`  


###Gestion des tables  
####Créer une nouvelle Table  
Exemples:  
`CREATE TABLE weather (`  
    `city            varchar(80),`  
    `temp_lo         int,           -- low temperature`  
    `temp_hi         int,           -- high temperature`  
    `prcp            real,          -- precipitation`  
    `date            date`
`);`  
   
`CREATE TABLE cities (`  
    `name            varchar(80),`   
    `location        point`  
`);`
####Updates  
`UPDATE weather`  
    `SET temp_hi = temp_hi - 2,  temp_lo = temp_lo – 2`  
    `WHERE date > '1994-11-28';`  
####Suppression de données  

`DELETE FROM weather WHERE city = 'Hayward';` <= supprimera toutes les valeurs de la ligne  

`DELETE FROM tablename;` <= supprimera toutes les données de la table  
###Modifier une Table  
####Ajouter une colonne  
`ALTER TABLE products ADD COLUMN description text;`  
Où products est le nom de la table, description le nom de la colonne et text le type de data  
####Supprimer une colonne  
`ALTER TABLE products DROP COLUMN description;`  
####Changer la valeur par défaut d'une colonne  
`ALTER TABLE products ALTER COLUMN price SET DEFAULT 7.77;`  
Cette commande n'affectera pas les valeurs déjà présentes, seulement les futures valeurs.  

Pour supprimer les valeurs par défaut:  
`ALTER TABLE products ALTER COLUMN price DROP DEFAULT;`  

####Changer le type de Data d'une colonne  
`ALTER TABLE products ALTER COLUMN price TYPE numeric(10,2);`  

####Renommer une colonne  
`ALTER TABLE products RENAME COLUMN product_no TO product_number;`  

####Renommer une Table  
`ALTER TABLE products RENAME TO items;`  

####Supprimer une Table  

`DROP TABLE tablename`  

###Les DATAS  
####Insérer des DATAS

Pour insérer une ligne dans le tableau :  

`INSERT INTO products (product_no, name, price) VALUES (1, 'Cheese', 9.99);  
`  
Si il manque des valeurs pour certaines colonnes, il est possible de les omettre :  
`INSERT INTO products VALUES (1, 'Cheese');  
`
Il est possible d'insérer de multiples lignes en une seule commande :  
`INSERT INTO products (product_no, name, price) VALUES`  
    `(1, 'Cheese', 9.99),`  
    `(2, 'Bread', 1.99),`  
    `(3, 'Milk', 2.99);` 

####Afficher les DATAS
 
`SELECT * FROM tablename;`  : pour afficher la table et ses valeurs  
 `\c dbname;` : pour changer de DATABASE  
`\d` : lister les relations  

####Type de Data  
http://www.postgresql.org/docs/9.4/static/datatype.html  

*Sources: http://www.postgresql.org/docs/9.4/static/index.html*  