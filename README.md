# Immeuble R+3 en 3D : Ouislane, Meknès

Présentation 3D interactive d'un immeuble de 12 appartements (54 et 59 m²) avec commerces au rez-de-chaussée.

- Présentation guidée de 10 scènes avec légendes
- Exploration libre : quartier, façades, terrasse, jour et nuit
- Fiche, plan, vue en coupe et visite des pièces pour chaque appartement

## Ouvrir

Ouvrir `index.html` dans un navigateur récent. Une connexion internet est nécessaire (Three.js et la police sont chargés en ligne).

Pendant la présentation : flèches gauche et droite pour changer de scène, espace pour la pause, Échap pour quitter.

## Mettre en ligne avec GitHub Pages

Settings → Pages → Source : *Deploy from a branch* → `main` / `/ (root)` → Save.

Lien direct vers un appartement : ajouter `#apt-201` à la fin de l'adresse.

## Personnaliser

Dans `index.html`, chercher `À PERSONNALISER` :

```js
const PROJET='Immeuble R+3',LIEU='Ouislane, Meknès',CONTACT='';
const STATUS={};
```

- `CONTACT` : numéro de téléphone affiché sur l'écran d'accueil
- `STATUS` : disponibilités réelles, par exemple `{102:'vendu',203:'reserve'}`. Vide : aucune mention.

## À savoir

- Mobilier, couleurs, revêtements et bâtiments voisins sont illustratifs.
- Les hauteurs sont estimées à partir des façades. Maquette non contractuelle.
- Rues et îlots : © les contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright), licence ODbL.
