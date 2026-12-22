# Orbite Péi

Starship, l'ISS, 14 923 satellites actifs, les étoiles et les galaxies, vus depuis La Réunion.

## Mettre en ligne

Dépose tous les fichiers à la racine du dépôt, puis Settings → Pages → branche `main`. `satellites.txt` doit rester à côté de `index.html`.

## Fichiers

- `index.html` : toute l'appli
- `satellites.txt` : orbites de tous les satellites (CelesTrak, 22 décembre 2026). Fiables une à deux semaines, ensuite les positions dérivent. L'ISS et les satellites brillants se mettent à jour tout seuls.
- `manifest.webmanifest`, `*.png` : installation sur téléphone

## À mettre à jour dans index.html

- `SHIP` et `EXTRA_OMM` : orbite du prochain vol Starship
- `CREW` : équipages (22 décembre 2026)
- `CAMS` : adresses des directs vidéo

## Sources

CelesTrak, SpaceX (vecteur d'état du vol 16), NASA/JPL Horizons, The Space Devs, Open-Meteo, Natural Earth, Wikipédia.

## Voyage 3D

`img/` (cartes des planètes, Voie lactée) et `ciel.json` (étoiles, constellations) doivent rester à côté de `index.html`.
Images : Terre et Lune NASA ; Vénus USGS/NASA Magellan ; Soleil et autres planètes Solar System Scope (CC BY 4.0) ; Voie lactée Kevinmloch d'après ESA/Gaia/DPAC (CC BY-SA 4.0, réduite) ; étoiles d3-celestial (BSD-3).
