# Immeuble R+3 en 3D : Ouislane, Meknès

Présentation 3D interactive d'un immeuble de 12 appartements (54 et 59 m²) avec commerces au rez-de-chaussée.

- Présentation guidée de 7 scènes avec légendes
- Exploration libre : quartier, façades, terrasse, jour et nuit
- Fiche et plan coté pour chaque appartement

## Ouvrir

Ouvrir `index.html` dans un navigateur récent. Une connexion internet est nécessaire (Three.js et la police sont chargés en ligne).

Pendant la présentation : flèches gauche et droite pour changer de scène, espace pour la pause, Échap pour quitter. Sur téléphone, balayer vers la gauche ou la droite.

## Mettre en ligne avec Vercel

vercel.com/new → importer ce dépôt → Framework Preset : *Other* → Deploy. Aucun réglage de build. Chaque push sur `main` met le site à jour.

## Mettre en ligne avec GitHub Pages

Settings → Pages → Source : *Deploy from a branch* → `main` / `/ (root)` → Save.

Lien direct vers un appartement : ajouter `#apt-201` à la fin de l'adresse.

## Personnaliser

Dans `index.html`, chercher `À PERSONNALISER` :

```js
const PROJET='Immeuble R+3',LIEU='Ouislane, Meknès',CONTACT='';
const STATUS={};
const INTERIEUR=false;
```

- `CONTACT` : numéro de téléphone affiché sur l'écran d'accueil
- `STATUS` : disponibilités réelles, par exemple `{102:'vendu',203:'reserve'}`. Vide : aucune mention.
- `INTERIEUR` : `true` pour réactiver la vue en coupe et la visite des pièces

## À savoir

- Mobilier, couleurs, revêtements et bâtiments voisins sont illustratifs.
- Les hauteurs sont estimées à partir des façades. Maquette non contractuelle.
- Rues et îlots : © les contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright), licence ODbL.
