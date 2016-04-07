*****************************EN COURS DE REDACTION*******************************

# ÉTAPE NUMÉRO 1


1. Se rendre sur son espace client OVH et configurer son vps en drupal.

2. Une fois le serveur configurer et le mail recu, on se connecte sur le serveur : `ssh root@vps000000.ovh.net`
Lancer un navigateur internet et entrer l'adresse ipv4 de votre vps.

3. Vous voila sur l'interface de drupal, cliquer sur créer un nouveau compte ,choisissez votre pseudo et renseignez  votre adresse mail.

4. Ensuite on se connecte a l'interface drupal avec les id recu dans la mail.

5. Une fois connecter, cliquez sur “personnes” dans la barre du haut.

6. Un pop up s'ouvre, regardez tout en bas, le compte que vous venez de creer doit etre visible. Cliquer sur modifier.

7. Choisissez alors un mot de passe pour votre compte, changez le status en tant que “actif” , ajouter le roles “administrateur”  et selectionnez votre fuseau horraire. Puis enregistrer tout sa.

8. Votre compte etant maintenant actif et ayant tout les droits, déconnectez vous de la session admin et connectez vous sur votre compte.

9. Rendez vous dans l'onglet “configuration” si voyer le message suivant : “Un ou plusieurs problèmes ont été détectés dans votre installation Drupal. Vérifiez le tableau de bord d'administration pour plus d'information.”

10. Jetez donc un coup d'oeil sur le tableau de bord d'administration, si votre version de drupal n'est pas a jour allez a la rubrique "mise a jour drupal du corp drupal" ci dessous. Sinon allez a l'étape suivante.

# MISE A JOUR DU CORP DE DRUPAL : 

1. On se rend donc sur le site officiel : https://www.drupal.org/project/drupal ,  choisissez la derniére version stable de drupal, puis télécharger la.

2. Une fois telecharger, decompresser drupal dans un coin de votre ordinateur, nous allons en avoir besoin par la suite.

3. Nous allons avoir besoin de filezilla, si il n'est pas installer sur votre machine rendez vous sur :
 https://github.com/Skill-Code/skillcode/wiki/Comment-configurer-un-serveur-VPS-OVH-Debian-8-Jessie , et descender a l'etape numéro 8.

4. Avant toute manipulation nous allons mettre notre sites en mode maintenance, pour ce faire rendez vous sur l'interface drupal, cliquez sur l'onglet "configuration" et dans la rubrique développement cliquez sur "mode maintenance", cochez la case et enregistrer les modifications.

5. Sur filezilla entrer dans la case host l'adresse ipv4 de votre vps. Sur le mail que vous avez recu vous devriez avoir les id suivante : Utilisateur FTP et Mot de passe FTP. Entrez donc dans username sur filezilla l'username FTP et le mot de passe FTP dans password.

6. Vous voici connecter a votre serveur, a gauche vous avez access au dossier et fichier sur votre machine. A droite les fichiers et dossiers de votre VPS. Choisissez donc en local le dossier drupal que nous avons télécharger et decompresser tout a l'heure.

7. Sur la fenêtres basse de gauche vous voyer maintenant le contenu du dossier drupal ( en local ). Selectionner donc tout les fichiers et glisser les sur la fenêtres basse de droite a la place des anciens dossiers et fichiers de drupal sur le vps.

8. Aprés quelques secondes les fichiers sont donc remplacer par la nouvelle version de drupal. Votre VPS posséde désormais la bonne version de drupal.

9. Enfin n'oublier pas de remettre votre site en ligne, rappelez vous "configuration => mode maintenance, puis décocher la case et enregistrez.

### Drupal et maintenant prêt a l'emploi ! Félicitation !

# BONUS

### Une fois Drupal pret a l'emploi, vous aurais surement besoin par la suite d'utiliser certain module, voici comment les installer et les mettre a jour.

# MISE A JOUR DES MODULES

1. Mettre le site en mode maintenance.

2. Effacer l'ancien dossier du module.

3. Mettre le nouveau dossier du module.

4. Lancer les scripts d'update en allant sur http://votresite.com/update.php (le lien est sur la page listant les modules).

5. Remettre le site en ligne avant de se déconnecter.