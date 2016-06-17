# **Description:**

La commande _find_ permet de retrouver des fichier dans l'arborescence ainsi que d'effectuer des opérations surs les fichiers trouvés.

# **Fonctionnement:**

La commande s'utilise de la façon suivante :
  
 _find_ "où" "quoi" "que faire avec" 

  **où:** C'est le nom du dossier dans lequel la commande va faire la recherche. Tous les sous-dossiers seront analysés. Si ce paramètre n'est pas renseigné, la recherche s'effectuera dans le répertoire actuel.

  **quoi:** Paramètre obligatoire, c'est le nom du fichier, son type, sa taille ect ... que l'on souhaite rechercher.
  
  **quoi faire avec**: Paramètre optionnel, indique quoi faire avec les fichiers trouvés.

## **Utilisation de base:** 

 **Recherche par nom:**

On utilise le paramètre _-name_

ex: _find -name "nom_du_fichier"_ ---> Le terminal va indiquer le chemin du fichier.

Pour rechercher dans un dossier: _find /Documents/ -name "nom_du_fichier"_

sur tout le disque : _find / -name " "_


**Recherche par taille:** _-size_


ex: _find -size +10M_  ---> recherche tout les fichiers de plus de 10M.

On peut également utiliser k (ko), G (Go) ... Ainsi que le signe "-" à la place de "+".

### **Autres paramètres pour utilisation basique:**

**Chercher par date d'accès:** _-atime_

ex: _find -name "*.odt" -atime -7_  ---> permet de rechercher tous les fichier .odt ouverts durant les 7 derniers jours.

**Chercher uniquement des fichier ou dossier:**

_-type d_ : chercher uniquement des dossier.

_-type f_ : chercher uniquement des fichiers.

## **Utilisation avancée:**

L'utilisation avancée permet d'effectuer une action avec les fichiers trouvés.

**Suprimmer les fichier trouvés:** _-delete_

ex: _find -name "*.jpg" -delete_  ---> Supprime tous les fichiers jpg trouvés par _find_

**Appeler une commande**

_-exec_ appelle une commande qui effectuera une action sur les fichiers trouvés

Imaginons que je souhaite mettre un chmod à 600 pour chacun de mes fichiers « jpg », pour que je sois le seul à pouvoir les lire :

_find   -name "*.jpg" -exec chmod 600 {} \;_

----> Remplacer {} par le nom du fichier.

----> \; indique la fin de la commande, obligatoire.

----------------------------------------------------------------------------------------------------------------------


Réalisé par Etienne.

Une erreure ? Une suggestion ? N'hesitez pas à modifier le wiki ou [contactez moi](etdhennin@gmail.com).

Source et information complémentaire sur [OpenClassrooms](https://openclassrooms.com/courses/reprenez-le-controle-a-l-aide-de-linux/rechercher-des-fichiers).













