
### /data
Ce dossier contient toutes les armes,cellules,perk,lanternes,etc...
le tous dans des fichiers `.yml` aller y jeter un coup d'oeil, la syntaxe est simple à comprendre.

### /data/misc.yml

Ce fichier indique sous quelle version de Dauntless le dauntless-builder a était fait.
![](https://i.ibb.co/FHNDVbg/image.png)

N'oublier pas de mettre à jour ce fichier régulièrement en fonction de l’avancement du jeu et de votre projet.

### /.map/names.json
Tout les objets sont organiser pas id dans le fichier `.map/names.json`, l'ordre va servir a générer le "hachage" des url.
![](https://i.ibb.co/PMmRJ4r/image.png)

Ce fichier peut être consulter via le [web](https://dauntless-builder.fr/map/names.json) en ajoutant `/map/names.json` a la fin de l'url.

⚠️ Il est préférable de respecter l'ordre de référence du [site officiel](https://www.dauntless-builder.com/map/names.json) pour votre fichier `.map/names.json`

### /src

Dans ce dossier c'est l'architecture du site bouton,menu,etc...