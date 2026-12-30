# Immeuble R+3 en 3D

Visite 3D interactive d'un immeuble de 12 appartements (59 et 54 m²) avec commerces au rez-de-chaussée.

## Ouvrir

Ouvrir `index.html` dans un navigateur récent. Une connexion internet est nécessaire (Three.js et la police sont chargés en ligne).

## Mettre en ligne avec GitHub Pages

Settings → Pages → Source : *Deploy from a branch* → `main` / `/ (root)` → Save.

Lien direct vers un appartement : ajouter `#apt-201` à la fin de l'adresse.

## Modifier les disponibilités

Dans `index.html`, chercher `DONNÉES À MODIFIER` et changer la ligne `STATUS` :

```js
const STATUS={102:'vendu',203:'reserve',301:'vendu',304:'reserve'};
```

Valeurs possibles : `libre`, `reserve`, `vendu`. Un appartement absent de la liste est `libre`.

## À savoir

- Les disponibilités, les numéros d'appartement, le mobilier, les couleurs et le quartier sont des exemples.
- Les hauteurs sont estimées à partir des façades (RDC 5 m, étages 3,20 m). Maquette non contractuelle.
