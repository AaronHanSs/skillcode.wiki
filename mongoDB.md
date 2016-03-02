#Installation
1. Importer la clé publique utilisée par le système de gestion des paquets:
`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927`

2. Créer un fichier list pour MongoDB (version 3.2.3): 
`cho "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list`

3. Télécharger les mises à jour :
`sudo apt-get update`

4. Installer la dernière version stable de MongoDB:
`sudo apt-get install -y mongodb-org`

**Messages d'avertissements/erreurs possibles et solutions :**

**message d'erreur:**

*2015-03-06T21:01:15.526-0800 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2015-03-06T21:01:15.526-0800 I CONTROL  [initandlisten] **        We suggest setting it to 'never'*

**SOLUTION :**

*sudo nano /etc/init/mongod.conf*

*entre 
chown $DEAMONUSER /var/run/mongodb.pid
et
end script*

**copier**

*if test -f /sys/kernel/mm/transparent_hugepage/enabled; then
   echo never > /sys/kernel/mm/transparent_hugepage/enabled
fi
if test -f /sys/kernel/mm/transparent_hugepage/defrag; then
   echo never > /sys/kernel/mm/transparent_hugepage/defrag
fi*

#Utilisation
