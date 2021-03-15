# Création du serveur web
## Introduction 
Pour crée le serveur web, il est nécessaire d'installer plusieurs éléments différents.

Premièrement il est indispensable d'avoir une machine sur la quel installer le serveur (Debian 10), en second il est important de mettre é jour le Firewall et installer apache2.
 
En troisième il est possible d'installer une base de donnée (MariaDB) or dans le projet de webelweiss il n'est pas utile, donc pas expliquer ci-dessous ample information sur https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mariadb-php-lamp-stack-on-debian-10. 

En quatrième il faut installer PHP8, afin de pouvoir lire correctement les fichiers.

En cinquième point il faut installer un Virtual Host pour notre serveur.

En dernier point il faut effectuer les tests. 

### Liens utiles
Installation de Apache et autres installation: https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mariadb-php-lamp-stack-on-debian-10

Mise à jour du Firewall : https://www.digitalocean.com/community/tutorials/initial-server-setup-with-debian-10#step-4-%E2%80%94-setting-up-a-basic-firewall

Installation de PHP8 : https://www.itzgeek.com/post/how-to-install-php-8-0-on-debian-10-debian-9.html

## Installation de Debian 10 

Pour installer de Debian 10 il nous faut aller chercher le fichier iso sur le site de Debian. 
> https://www.debian.org/ 

Une fois le fichier télécharger, il faut aller VMware Workstation et installer Debian 10, garder les installation par défaut et installer les option nécessaire au serveur. 

## Mettre a jour le Firewall et installer apache2
Apache est un logiciel de server HTTP, utiliser principalement sur linux. 

1. Installez Apache à l'aide du gestionnaire de paquets Debian, APT:
> $ sudo apt update

> $ sudo apt install apache2

2. Mettre à jour le Firewall  

Vous retrouvez toutes les commande utiliser ici pour le Firewall:
https://www.digitalocean.com/community/tutorials/initial-server-setup-with-debian-10#step-4-%E2%80%94-setting-up-a-basic-firewall

> $ sudo apt update

> $ sudo apt install ufw

Il est possible de voir la liste des élément télécharger avec cette commande: 
> $ sudo ufw app list

Vous devriez voir : OpenSSH, WWW, WWW Cache, WWW Full, WWW Secure

Il est important de s'assurer que le pare-feu autorise les connexions SSH afin que nous puissions nous reconnecter la prochaine fois.
> $ sudo ufw allow OpenSSH

Ensuite il faut activer le Firewall.
> $ sudo ufw enable

Il est possible de vérifier que les connexions SSH sont toujours autorisées en tapant:
> $ sudo ufw status

3. Suite Apache2

Inspectez le profil WWW Full, il montre qu'il autorise le trafic vers les ports 80 et 443:
> $ sudo ufw app info "WWW Full"

Autoriser le trafic HTTP et HTTPS entrant pour ce profil:
> $ sudo ufw allow in "WWW Full"

Tester si votre installation est correct en vous connectant sur le navigateur, dans la barre de navigation taper votre adresse IP vous dévrillez voir la page par défaut de Apache.

## Installation de PHP8 

Vous retrouvez toutes les commande utiliser ici pour PHP8:
https://www.itzgeek.com/post/how-to-install-php-8-0-on-debian-10-debian-9.html

> $ sudo apt update

Installez les packages
> $ sudo apt install -y curl wget gnupg2 ca-certificates lsb-release apt-transport-https

> $ sudo wget https://packages.sury.org/php/apt.gpg

> $ sudo apt-key add apt.gpg

Ajoutez le référentiel SURY à votre système.

> $ echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php8.list

> $ sudo apt update

Installez PHP8. 
> $ sudo apt install -y php8.0 php8.0-cli php8.0-common

Vérifiez la version de PHP. 
> $ php -v

Installez le package ci-dessous avec le serveur Web Apache pour prendre en charge PHP.
> $ sudo apt install -y apache2 libapache2-mod-php8.0




