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

Nous entrons dans le prompt de mariadb où vous pouvez créer votre base de donnée, et voilà, l'installation est finie.

Si vous avez un problème pour le mot de passe root, je vous redirige sur cette page : 
https://www.dsfc.net/bdd/mysql/perte-mot-de-passe-root-mysql-mariadb/

## DBConnector

Nous allons maintenant créer l'utilisateur 'DBConnector', tout d'abord, il faut vous connecter avec le compte root de mariaDB. 

Nous allons créer l'utilisateur via la commande suivante en remplaçant "Mot de passe" par le mot de passe que vous souhaitez : 

 > CREATE USER DBConnector@'localhost' IDENTIFIED BY 'Mot de passe'

Vous pourrez ensuite vous y connecter via : 

 > sudo mariadb -u DBConnector -p

En entrant votre mot de passe, maintenant nous allons devoir lui donner les privilège sur votre base de donnée.
SI vous avez déjà votre base de données sur votre serveur, je vous invite à passer à la suite, sinon vous pouvez exécuter votre script sur votre serveur. Vous pouvez l'importer par le moyen de votre choix, je recommande FileZila. 

Une fois votre script importé nous allons l'exécuter, nous allons dans le répértoire qui contient ce script : 

 > 

## naviguer dans mariaDB
Voir les information de mariadb 
> sudo mariadb

Se connecter sur mariadb 
> do mariadb -u DBConnector -p

Voir les databases existantes 
> SHOW DATABASES;

Voir les privilèges existants
> SHOW GRANTS;

_Remarque : Il est possible de faire un SOW GRANTS FOR '...'@'...' pour voir les privilèges d'autres personnes._

Voir les moteurs de base de donnée existants
> SHOW ENGINES;

se connecter à une database 
> use databaseNom;

voir les tables 
> show tables;






