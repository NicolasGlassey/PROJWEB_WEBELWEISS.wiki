# Utilisation rapide
Pour vérifier une correspondance / une inscription : ../Model/userAccountManager.php
> ATTENTION : Le fichier de sauvegarde sous ../Data/users.json qui gère l'authentification des utilisateurs (contenu : email, mot de passe, id...)  ne doit pas être sauvegardé sous GitHub.
## login(email,pwd)
### retour
array("email"=>mail,"password"=>mot de passe hashé,"id"=>id de l'utilisateur dans le JSON)
### erreurs
* AccountExeption - code 0 : PWD-NOT-CORRESPOND
* AccountExeption - code 1 : EMAIL_NOT_FOUND
* AccountExeption - code 2 : EMAIL_IS_NOT_CORRECT
* AccountExeption - code 3 : USERFORMINFOS_NOT_FOUND

## register(email,pwd)
### retour
array("email"=>mail,"password"=>mot de passe hashé,"id"=>id de l'utilisateur dans le JSON)
### erreurs
* AccountExeption - code 4 : PWD_POLICY
* AccountExeption - code 5 : EMAIL_ALREADY_TAKEN
* AccountExeption - code 2 : EMAIL_IS_NOT_CORRECT
* AccountExeption - code 3 : USERFORMINFOS_NOT_FOUND
### 
# Recherches
## Mot de passe
Utilisation de password_hash() avec la méthode PASSWORD_DEFAULT (pour l'instant ~60 caractères mais le 'PASSWORD_DEFAULT' peut changer par la suite donc prévoir au moins 255 caractères pour le mot de passe haché). Le BCRYPT n'a pas été retenu à cause de sa vulnérabilité aux bytes nuls ainsi qu'à tronquer un mot de passe à 72 caractères. L'utilisation de password_hash() a été retenue pour avoir un code sécurisé (le sel n'apparaît pas) + les méthodes utilisables à côté (password_needs_rehash, password_get_info...)
***
Utilisation de password_verify() pour vérifier si le mot de passe correspond (Pas besoin de connaître le type de hachage car l'indication est stockée dans le mot de passe haché)