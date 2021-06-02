## Installation de MariaDB 10.5.x

1) En tout premier, nous allons installer un outils qui nous sera utile pour la suite de l'installation avec la commande : 

> sudo apt install wget

Si le paquet est déjà installé vous devriez avoir un message similaire :

>   Reading package lists... Done<br/>
    Building dependency tree<br/>
    Reading state information... Done<br/>
    wget is already the newest version (1.20.1-1.1).<br/>
    0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.


Si le paquet n'est pas installé, vous devrez répondre **Y** pour confirmer l'installation de **wget**

2. Nous allons ensuite télécharger le fichier de mise en place du nouveau repository avec la commande suivante : 

> wget  https://downloads.mariadb.com/MariaDB/mariadb_repo_setup

3. Ensuite nous allons rendre le fichier que nous venons de télécharger avec la commande suivante : 

> chmod +x mariadb_repo_setup

On peut vérifier que la commande a bien fonctionné avec la commande suivante : 

> ls -la

Les droits devraient donc ressembler à ceci : 

> -rwxr-xr-x 1 admin admin 24931 May 21 17:48 mariadb_repo_setup

4. Nous allons ensuite lancé le programme avec la commande suivante : 

> sudo ./mariadb_repo_setup \ --mariadb-server-version="mariadb-10.5"

Pressez `Enter` après avoir entré la commande puis exécutez la commande suivante : 

> sudo apt update

5. Maintenant que nous avons ajouté le nouveau repository, nous allons installer mariaDB avec la commande suivante : 

> sudo apt install mariadb-server

Répondez par **Y** à la question suivante puis attendez la fin de l'installation : 

> Do you want to continue? [Y/n]

