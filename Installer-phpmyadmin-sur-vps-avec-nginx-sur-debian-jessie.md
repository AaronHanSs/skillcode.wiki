###Installer phpmyadmin sur vps avec nginx sur debian jessie

Vérification que l'on a pas phpmyadmin sur site => **` adresse du site.fr/phpmyadmin`** => si message d'erreur, il faut le créer : 

Dans le terminal, 

   **`sudo apt-get update`**    
   **`sudo apt-get install phpmyadmin`**  

Il va vous demander quel serveur reconfigurer automatiquement. Il ne propose que apache2 ou lighttpd donc on ne coche rien et on valide.

Ensuite il va vous demander si il doit configurer ou non la baéque vous avez crée de données pour phpmyadmin, mettez "oui" ou "yes", tapez le mot de passe MySQL de l’utilisateur root. Validez, il va vous demander un second mot de passe. Pour celui-là vous n’êtes pas obligés de rentrer quelque chose, le mot de passe sera généré automatiquement.

À présent, on va devoir configurer un vhost pour pouvoir accéder à phpMyAdmin depuis un navigateur. 
Ouvrez le fichier :
  **`/etc/nginx/sites-available/default`**
  coller ceci à la fin juste avant la dernière accolade ( } ) : 
  
    location /phpmyadmin {
        root /usr/share/;
        index index.php index.html index.htm;
        
        location ~ ^/phpmyadmin/(.+\.php)$ {
            try_files $uri =404;
            root /usr/share/;
            fastcgi_pass unix:/var/run/php5-fpm.sock;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include /etc/nginx/fastcgi_params;
        }

        location ~* ^/phpmyadmin/(.+\.(jpg|jpeg|gif|css|png|js|ico|html|xml|txt))$ {
            root /usr/share/;
        }
    }

    location /phpMyAdmin {
        rewrite ^/* /phpmyadmin last;
    }

  
Ensuite restart nginx : 
  **`sudo service nginx restart`** 

Enfin accédez depuis votre navigateur à http://adresse du site.fr/phpmyadmin. 
Si phpMyAdmin s’affiche, bravo. 
Connectez-vous avec les identifiants MySQL root que vous avez crées au début.
