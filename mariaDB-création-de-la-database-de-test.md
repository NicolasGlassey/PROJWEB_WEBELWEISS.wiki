# database pour test
## création de la database 
En premier nous nous sommes connecter sur l'utilisateur root de mariadb car nous ne pouvons pas crée de database sur l'utilisateur dbConector.
> $ sudo mariadb -u root -p

Ensuite nous avons crée une database de test 
> CREATE DATABASE test;

Ensuite on s'y connecte 
> USE test; 

suite à cella nous créons une table users et une table photos
> CREATE TABLE users (name varchar(100), email varchar(312));
> CREATE TABLE photos (`name` varchar(100), `Ddescription` varchar(312));

notes : les deux marche même avec les guillemet, les guillemet simple '' ne marche pas. 

finalement nous ajoutons des données dans users 
> INSERT INTO users (users.name, users.email) VALUES ('test', 'test@test.com');

