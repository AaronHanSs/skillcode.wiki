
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

10. Jetez donc un coup d'oeil sur le tableau de bord d'administration, si votre version de drupal n'est pas a jour allez a la rubrique "mise a jour drupal ci dessous. Sinon sautez allez a l'étape suivante.

# MISE A JOUR DRUPAL : 

1. On se rend donc sur le site officiel : https://www.drupal.org/project/drupal ,  choisissez la derniére version stable de drupal, puis télécharger la.

2. Une fois telecharger decompresser drupal dans un coin de votre ordinateur, nous allons en avoir besoin par la suite.

3. Nous allons avoir besoin de filezilla, si il n'est pas installer sur votre machine rendez vous sur :
 https://github.com/Skill-Code/skillcode/wiki/Comment-configurer-un-serveur-VPS-OVH-Debian-8-Jessie , et descender a l'etape numéro 8.