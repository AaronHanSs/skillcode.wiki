![logo mongodb](http://tapainc.com/images/MongoDB.png)


#Présentation

MongoDB est un système moderne de gestion de base de données NoSQL, en open source (licence GNU Affero).

Particularités de MongoDB :
 
* moteur NoSQL : il gère différemment les données, il n'y a pas de relation entre elles, à l'instar de MySQL, les données sont indépendantes.

* moteur orienté document : la manipulation se fait directement sur les documents.

* moteur élastique : conçut pour fonctionner sur le cloud, il a de large capacités et est élastique (ajout/suppression de machines aisément selon les capacités nécessaires).

* les documents sont crées en format JSON (JavaScript Object Notation) qui ont une structure spécifique des données.

#Installation

### Sous Debian/Ubuntu   
1. Importer la clé publique utilisée par le système de gestion des paquets:
`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927`

2. Créer un fichier list pour MongoDB (version 3.2.3): 
`echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list`

3. Télécharger les mises à jour :
`sudo apt-get update`

4. Installer la dernière version stable de MongoDB:
`sudo apt-get install -y mongodb-org`

**Messages d'erreurs possibles et résolutions :**

**Message d'erreur:**

`2015-03-06T21:01:15.526-0800 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2015-03-06T21:01:15.526-0800 I CONTROL  [initandlisten] **        We suggest setting it to 'never'`

**Résolution :**

`sudo nano /etc/init/mongod.conf`

entre 
`chown $DEAMONUSER /var/run/mongodb.pid`
et
`end script`

*Copier :*

`if test -f /sys/kernel/mm/transparent_hugepage/enabled; then
   echo never > /sys/kernel/mm/transparent_hugepage/enabled
fi
if test -f /sys/kernel/mm/transparent_hugepage/defrag; then
   echo never > /sys/kernel/mm/transparent_hugepage/defrag
fi`

**Message d'erreur:**

`MongoDB shell version: 3.2.3
   connecting to: test
   xXxXxXxXxX warning: Failed to connect to 127.0.0.1:27017, reason: errno:111 Connection refused
   xXxXxXxXxX Error: couldn't connect to server 127.0.0.1:27017 (127.0.0.1), connection attempt failed at src/mongo/shell/mongo.js:xXx
   exception: connect failed`

L'erreur est apparue car un processus fantôme était utilisait le port 27017, donc impossible de le réutiliser pour lancer un nouveau shell mongo. Exécuter la commande shell : `netstat -na | grep 27017` 

**résolution :**

*Reboot l'ordinateur* : `sudo reboot`


###Sous Mac/OS :   

**Install MongoDB Community Edition with Homebrew**

	brew update

	brew install mongodb

**Install MongoDB Community Edition Manually**

	Download the binaries from https://www.mongodb.org/downloads

#Utilisation
**Pour start MongoDB dans un terminal:**
`sudo service mongod start`
puis taper `mongo`

**Pour stop MongoDB:**
`sudo service mongod stop`

**Pour restart MongoDB:**
`sudo service mongod restart`


**Création user admin dans mongo:**

Création db admin : `use admin`

Création userAdmin : `db.createUser(
   {
     user: "<myUserAdmin>",
    pwd: "<password>",
     roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
   }
 )`

**Création ou sélection d'une db :**

`use <nomdatabase>`

**Création de l'user d'une db**

Création de l'user:
`db.createUser(
     {
       user: "<nameUser>",
       pwd: "<password>",
       roles: [
          { role: "read", db: "<collection name>" },
          { role: "read", db: "<collection name>" },
          { role: "read", db: "<collection name>" },
          { role: "readWrite", db: "<collection name>" }
       ]
     }
 )`

**Lister les users d'une db:**

`use <nomdatabase>` puis `db.getUsers()`


**Suppression d'une db:**

`use <nomdatabase>`

`db.runCommand( { dropDatabase: 1 } )` ou `db.dropDatabase()`


**Création de collections et de documents dans une db donnée:**

`use <nomdatabase>`

`db.<nomdelacollection>.insert({<infos du document>})`

ex. de syntaxe d'infos du document : `({name: "Johansson", prenom: "Scarlett"})` 

ex. de syntaxe avec insertion de tableau : `({name: "Johansson", prenom: "Scarlett", "couleurs_preferees: ["vert", "gris", "rose"]})`

**Lister les collections d'une db:**

`use <nomdatabase>`

`db.getCollectionNames()`

**Lister les documents d'une collection d'une db:**

`use <nomdatabase>`

`db.<nomdelacollection>.find()`

**Suppression de collection (et de ses documents associés):**

`db.<nomdelacollection>.drop()`

**Suppression de document:**

`db.<nomdelacollection>.remove({name:"Johansson"})`

**Vérifier qu'il est bien supprimé:**

`db.<nomedelacollection>.find()`



#Les opérations CRUD 

####Insérer un document dans une collection:

>`db.<nomdelacollection>.insertOne(`  
>  `{`   
>      `name: "Pierre",`   
>     `age: 20,`   
>      `status: "etudiant"`   
>   `})`   

**Insérer plusieurs documents :**

> `    db.<nomdelacollection>.insertMany(`   
> `    [`   
>       `    { name: "Pierre", age: 20, status: "etudiant" },`   
>       `    { name: "Romain", age: 40, status: "salarié" },`   
>       `    { name: "David", age: 65, status: "retraité" }`   
>    `])`   

**Insérer un document ou un tableau contenant plusieurs documents :**

> `db.<nomdelacollection>.insert(`
>      `{`   
>         `name: "Pierre",`
>         `age: 20,`
>         `status: "etudiant"`   
>      `})`
 
**Insérer un document contenant un array :**

> `db.<nomdelacollection>.insert (`   
> `{acteur: { "nom": "Phoenix", "prenom" : "Joaquim" }, `   
>  `  roles: [ `   
>  `            {"personnage": "Theodore", "film" : "her"}, `   
>  `            {"personnage": "Leonard Kraditor","film" : "Two Lovers "} `   
>  `           ] `   
> `})`


####Rechercher une donnée:

**Rechercher tous les documents d'une collection:**

>` db.produits.find()`

Les opérateurs de recherche:

> `db.inventory.find( { cle1:"val", cle2:"val2" } )`

On peut ajouter des critères de recherches: 
 
   * $gt (plus grand), $lt (plus petit), $gte (plus grand ou égal), $lte

   * $or, $and

   * $in, $all, $exist, $type, $regex

   ex: >` db.produits.find({mill: {$gte:525 }, cent:{$lt:90}})   `
       >  `db.inventory.find( { type: { $in: [ 'food', 'snacks' ] } } )`


***Filtrer les résultats***
la methode find() accepte un second paramètre qui filtre les résultats affichés:

  > `db.produits.find({dixmill: 525} , {compteur:1})`   # affiche compteur et l'id   
  > `db.produits.find({dixmill: 525} , {_id:0, compteur:1})`  # _id:0 ne pas afficher l'id   

***Trier les résultats:***
> `db.produits.find({mill : {$in: [500, 600, 700]}}).sort({mill:1})`      # mill:-1 tri décroissant

On peut compter les résultats filtrés avec la méthode `db.<nomdelacollection>.find().count()`

   ex: > `db.<nomdelacollection>.find( { ord_dt: { $gt: new Date('01/01/2012') } } ).count()`   
Même commande que :    
   ex: > `db.<nomdelacollection>.count( { ord_dt: { $gt: new Date('01/01/2012') } } )`   

Cette commande va compter le nombre de documents dans la collection avec le champ "ord_dt" plus grand que new Date('01/01/2012')   


####Update d'un document :

> `db.<nomdelacollection>.updateOne()`    # update unique,   
> `db.<nomdelacollection>.update()` 	
 
   par défaut, le premier élément trouvé est mis à jour,
   utiliser {multi:true} pour tout modifier:

>`db.<nomdelacollection>.update({status:"etudiant"}, {$set : {status:"salarié"}}, {multi:true})`

Le premier paramètre sélectionne les documents, le second contient la valeur a insérer.


**Suppression d'une propriété :**

*$unset permet de supprimer une propriété :*

> `db.<nomdelacollection>.update({name:"Pierre"}, {$unset : {status:1}}, {multi:true})`

**mise à jour des tableaux:**  
 
- inserer un tableau dans un document:   
> `db.<nomdelacollection>.insert({compteur:100001, tab:['a','b','c']})`   

- consulter :   
> `db.<nomdelacollection>.find({compteur:100001})`   

- ajouter un élément au tableau: **$push**   
>`db.<nomdelacollection>.update({compteur:100001}, {$push : {tab : 'd'}})`   
   $pushAll pour un ajout multiple   

- supprimer un élément du tableau: **$pop**     
> `db.<nomdecollection>.update({compteur:100001}, {$pop : {tab:1} })` # dernier élément   
> `db.<nomdecollection>.update({compteur:100001}, {$pop : {tab:-1} })` # premier élément   

- ajouter sans doublon: **$addToSet**   
> `db.<nomdecollection>.update({compteur:100001}, {$addToSet : {tab : 'b'}})`   
  la valeur est ajoutée si elle n'est pas déjà présente dans le tableau.


####Supprimer un document

**retirer tous les documents d'une collection:**

>`db.<nomdecollection>.remove( {} )`

**retirer tous les documents sous condition:**

>`db.<nomdecollection>.remove( {compteur:301} )`
tous les documents repondants au critère sont supprimés,

>`db.<nomdecollection>.remove( {compteur:301}, 1 )`
un seul document est supprimé.


   
   
   
   
***

   
   
   
By [Antoine](https://github.com/Antoine-SBK), [Bertrand](https://github.com/dupontbertrand), [Caroline](https://github.com/CarolineHe), [Didier](https://github.com/didierClin), [Naïma](https://github.com/anaima) et [Vincent](https://github.com/akvince)