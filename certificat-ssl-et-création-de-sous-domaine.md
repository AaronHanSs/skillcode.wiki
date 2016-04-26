#Création d'un sous domaine avec certificat SSL
##Créer un sous domaine

1. Se connecter sur son espace **OVH**, cliquez sur "nom de domaine", aller dans l'onglet "zone DNS" et cliquez sur "+ ajouter sous domaine".Validez "ajouter une entrée dans la zone DNS" et "champ de pointage A". Changez "cible" en renseignant mon adresse IP. "suivant" "suivant".

2. Se connecter sur votre serveur `ssh toto@vps....ovh.net`

3. Aller dans "sites-available" `cd /etc/nginx/sites-available`

4. Créer un dossier avec le bon nom de sous-domaine `sudo touch sousdomaine.domaine.fr`  puis, pour modifier et configurer le sous-domaine, on entre dans le fichier `sudo nano sousdomaine.domaine.fr`, il faut coller le fichier toto.fr qu'Hachemi avait envoyé en message crypté quand on avait configuré nos serveurs. Dedans il faut modifier les adresse, au lieu de "toto.fr" et "www.toto.fr", on met juste "sousdomaine.domaine.fr", on change tous les "toto" par vos adresses.  On change aussi au niveau de root, on met le chemin de localisation de notre site sur le vps `root/home/domaine/sousdomaine` mon site sousdomaine se situe dans le dossier domaine qui se situe à la racine de mon vps.

5. Puis, créer un dossier à la racine du serveur `mkdir exemple` et un fichier `touch toto.html` dans lequel on écrit n'importe quoi pour tester `sudo nano toto.htlm` "est-ce que ce site fonctionne"

6. Aller dans `cd /etc/nginx/sites-enabled` et écrire `ln -s /etc/nginx/sites-available/sousdomaine.domaine.fr /etc/nginx/sites-enabled` pour créer un lien symbolique.

## Créer une certification SSL pour un sous-domaine

Ce wiki suppose que vous avez déjà un nom de domaine hébergé, que vous avez créé votre sous-domaine et que vous avez déjà créé un certificat SSL avec Letsencrypt.

Dans le cas contraire, consultez : https://github.com/Skill-Code/skillcode/wiki/Comment-configurer-un-serveur-VPS-OVH-Debian-8-Jessie


***


 **! _Ne pas re-générer de clef ssl_ !** 


***


1. Désactivez NGINX pour utiliser le port 80 : `sudo service nginx stop`

2. `cd /opt/letsencrypt`

3. `./letsencrypt-auto certonly --standalone`

4. Dans la boîte de dialogue de letsencrypt, entrez le nom de votre sous-domaine au format : `sousdomaine.domaine.fr` (donc **sans** http **ni** www).

5. Changer la config par le fichier donné (le Vhost) avec `sudo nano` (ou vim) `/etc/nginx/sites-available/sousdomaine.toto.fr` 
(disponible à l'adresse : https://gist.github.com/HachemiH/704e0efff107575694aaf33159c20d5a)


6. Revenez dans votre dossier personnel 

7. Redémarrez nginx (`sudo service nginx start`)

8. Testez votre sous-domaine en https !

## Etape finale

Maintenant quand vous tapez https://sousdomaine.domaine.fr, votre site s'affiche et https://sousdomaine.domaine.fr/index.html aussi ! Bravo
 