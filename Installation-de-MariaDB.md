### Lien utiles
https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mariadb-php-lamp-stack-on-debian-10
### Installation
Pour installer MariaDB, Nous allons devoir nous connecter via ssh sur notre serveur.

Une fois connecté, nous allons effectué la commande suivante :

 > sudo apt install mariadb-server

Ensuite, nous allons executer le fichier avec la commande suivante : 

 > sudo mysql_secure_installation

Nous allons suivre les instructions, je vous conseil de choisir un mot de passe fort pour le compte root. 

ensuite nous allons entrer la commande suivante pour exécuter mariaDB : 

 > sudo mariadb

Nous entrons dans le prompt de mariadb où vous pouvez créer votre base de donnée, et voilà, l'installation est finie