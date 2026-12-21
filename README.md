# animation

Expérimentation d'animation web : mon nom animé en SVG avec la bibliothèque Anime.js.

## Contenu

- `animacion.html` : page de démonstration (SVG animé, polices Google Fonts)
- `css/style.css` : styles de la page
- `js/index.js` : timeline d'animation Anime.js (bandes, caractères et lignes animés en boucle, en alternance)
- `js/ymlarg.js` : script JavaScript complémentaire
- `babel/index.babel` : version Babel du script d'animation
- `assets/animation.gif` et `assets/animation.mp4` : aperçus de l'animation

## Stack technique

- HTML / CSS / JavaScript vanilla
- SVG
- Anime.js (chargé dans la page)
- Aucun outil de build : projet 100 % statique

## Lancer le projet

Ouvrir simplement `animacion.html` dans un navigateur, ou servir le dossier avec un serveur statique, par exemple :

```bash
npx serve .
```

puis ouvrir l'adresse indiquée et la page `animacion.html`. Une connexion internet est nécessaire pour charger les polices et les feuilles de style externes (Google Fonts, reset CSS via CDN).

## État du projet

Petite expérimentation personnelle (2023) autour des bibliothèques d'animation JavaScript et du SVG. Le code est conservé tel quel comme archive d'apprentissage ; les aperçus GIF/MP4 dans `assets/` montrent le rendu sans avoir à lancer la page.
