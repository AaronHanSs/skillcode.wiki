1.se connecter sur votre serveur

`sshjulierouet@vps....ovh.net`

2.aller dans "sites-available" `cd /etc/nginx/sites-available`

créer un dossier avec le bon nom de sous-domaine `sudo touch exemple.julierouet.fr`

puis, pour modifier et configurer le sous-domaine, on entre dans le fichier `sudo nano exemple.julierouet.fr`

il faut coller le fichier toto.fr qu'Hachemi avait envoyé en message crypté quand on avait configuré nos serveurs.

dedans il faut modifier les adresse, au lieu de "toto.fr" et "www.toto.fr", on met juste "exemple.julierouet.fr"

on change à chaque fois qu'il y a toto qui ramène sa gueule.

On change aussi au niveau de root, on met le chemin de localisation de notre site sur le vps `root/home/julierouet/exemple` mon site exemple se situe dans le dossier julierouet qui se situe à la racine de mon vps.

Puis, créer un dossier à la racine du serveur `mkdir exemple`

et un fichier `touch toto.html` dans lequel on écrit n'importe quoi pour tester `sudo nano toto.htlm` "est-ce que ce site fonctionne"

aller dans `cd /etc/nginx/sites-enabled`
et écrire `ln -s /etc/nginx/sites-available/exemple.julierouet.fr /etc/nginx/sites-enabled` pour créer un lien symbolique.

Stoper nginx `sudo service nginx stop`

aller dans `cd /opt/letsencrypt`

et tapez cette commande `./letsencrypt-auto certonly --standalone`

Entrer votre adresse e-mail, accepter la license, puis rentrer votre nom de domaine sous la forme exemple.julierouet.fr

Changer la config du fichier donné avec `sudo nano /etc/nginx/sites-available/exemple.julierouet.fr`

Enfin, se connecter sur son ecpace OVH, cliquez sur "nom de domaine", aller dans l'onglet "zone DNS" et cliquez sur "+ ajouter sous domaine".
validez "ajouter une entrée dans la zone DNS" et "champ de pointage A".
changez "cible" en renseignant mon adresse IP. "suivant" "suivant".

maintenant quand vous tapez https://exemple.julierouet.fr, votre site s'affiche et https://exemple.julierouet.fr/index.html aussi ! Bravo