# Rapport d'intervention

---

* Projet : Infoweb
* Date   : 24-MAR-2021
* Auteur : Nicolas Glasse
* Sujet  : La fonction de login (avec des paramètres correctes ou non) affiche une page blanche
* Detail : -le log d'erreur de php ne mentionne rien

---

## Etape 01

Mettre de l'ordre dans le répertoire de publication de l'application web.

* Stopper apache

```bash
    sudo systemctl stop apache2
```

* Isoler les fichiers existants

Note : les commandes s'effectuent dans le répertoire de publication du site (/var/www/)

```bash
    sudo mv webelweiss.diduno.education/ webelweiss.diduno.education_bak
```

* Publier le code

```
    sudo git clone https://github.com/NicolasGlassey/PROJWEB_WEBELWEISS.git
    sudo mkdir webelweiss.diduno.education
    sudo mv PROJWEB_WEBELWEISS/.[!.]* webelweiss.diduno.education
    cd webelweiss.diduno.education
    sudo git checkout develop
```

* Replacer le fichier utilisateurs

```bash
    sudo mv ../webelweiss.diduno.education_bak/Data/ ./Site_Web/
```

---
## Etape 02

* Modifier la configuration de l'application web pour faciliter les prochaines publication

Note : ajouter le répertoire "Site_Web" au path existant

```
   sudo vi /etc/apache2/sites-available/webelweiss.diduno.education.conf
   ***
   DocumentRoot /var/www/webelweiss.diduno.education/Site_Web
   ***
```

---
## Etape 03 - Test

* Relancer Apache et tester

```bash
    sudo systemctl restart apache2
```

## Etape 04 - nettoyer l'installation

* Supprimer les anciens fichiers

```
    sudo rm -rf webelweiss.diduno.education_bak
```

Fin du document