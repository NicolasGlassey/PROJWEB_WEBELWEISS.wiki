# Utilisation rapide
Pour vérifier une correspondance / une inscription : ../Model/imagesManager.php
> ATTENTION : Le fichier de sauvegarde sous ../Data/images.json qui gère les images des utilisateurs (contenu : url,nom d'image) ne doit pas être sauvegardé sous GitHub.
***
## getImagesWithProfile(profileID)
### retour
plusieurs tableaux (person,name,url,description...)
### erreurs
* ImageManagerExeption - code 0 : User not exists