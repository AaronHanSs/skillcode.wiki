- Mywebsql ( mySQL, Postgres, SQLight )
- Phpmyadmin ( mySQL )
- Adminer ( mySQL, Postgres, SQLight )


***

# Mywebsql
  
  
  
- Télécharger le package sur http://mywebsql.net/
  
  
  
Extraire le fichier compressé dans votre dossier root (Où se situe les fichiers html ==> /var/www)
  
(vérifier que vous avez les droits d'utilisation des fichiers @vince ;) )
  
  
  
Coller le contenu du fichier suivant ==> 
  
  
https://gist.github.com/GuillaumeM59/9773153166d024642908
  
  
dans le fichier /etc/nginx/sites-available/default 
  
  
  
- Dans votre navigateur, aller sur votre_ip:81
  
  
Vous tomberez sur la page d'accueil de mywebsql.
  
  
  
***
  
![](http://blog.benjaminperrin.fr/wp-content/uploads/2013/04/phpmyadmin_mysql.jpg)
  
# Phpmyadmin
  
  
  
- Installer Phpmyadmin via le terminal
  
  
`sudo apt-get install phpmyadmin`
  
  
lors de l'installation, une question vous demandera de choisir entre 2 modules,
appuyez sur tab pour se diriger directement sur ok sans selectionner de module.
  
  
Choisir "non" lorsqu'il demande de choisir la configuration "common-default"
  
  
  
- Configurer vos fichiers
  
  
Coller le contenu du fichier suivant ==>
  
  
https://gist.github.com/GuillaumeM59/c0751c86fc06eb8c628e
  
  
dans le fichier /etc/nginx/sites-available/default
  
  
  
- Dans votre navigateur, aller sur votre_ip:81
  
  
Vous tomberez sur la page d'accueil de Phpmyadmin.
  
  


***
  
![](http://www.sylvainlasnier.fr/sites/default/files/styles/large-853/public/328x52xlogo-adminer.png,qitok=oAKWNB5r.pagespeed.ic.PNJNEDIBzB.png)
  
# Adminer
  
  
  
- Installer Adminer via le terminal
  
  
`sudo apt-get install adminer`


- Configurer vos fichiers

Coller le contenu du fichier suivant ==>

https://gist.github.com/GuillaumeM59/5962857745a6b1401746

dans le fichier /etc/nginx/sites-available/default


- Dans votre navigateur, aller sur votre_ip:81
  
  
Vous tomberez sur la page d'accueil de Adminer.



***
  
***

  By Guillaume, Damien, Othman, Alexis