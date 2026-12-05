# Alea — Tirage de dés

Logiciel de tirage aléatoire façon loto : une boule contenant les dés tourne, puis les dés en sortent un à un et se rangent dans la grille avec leur numéro.

## Fonctionnalités

- **Nombre de dés** : sans limite (testé jusqu'à 20 millions ; au-delà, la limite est la mémoire de l'ordinateur).
- **Nombre de faces** : sans limite (faces numérotées de 1 à n), jusqu'à 9 007 199 254 740 991, le plus grand entier exact en JavaScript.
- Avec beaucoup de faces, le diagramme regroupe les valeurs en classes ; un clic sur une classe allume tous les dés de cet intervalle.
- **Animation** : la boule tourne, puis les dés sortent par la goulotte et viennent se poser dans la grille.
- **Combien de fois est sorti un nombre ?** : on saisit un nombre et les dés correspondants **s'allument en rouge**, avec l'effectif et la fréquence (comparée à la fréquence théorique).
- Un clic sur un dé ou sur une barre du diagramme allume tous les dés de cette valeur.
- **Statistiques** : somme, moyenne (et moyenne théorique), plus petite et plus grande valeur, valeur la plus fréquente.
- **Diagramme** de répartition avec la ligne de l'effectif théorique.
- Option **tirage instantané** (sans animation) pour enchaîner les simulations.

Le hasard utilise `crypto.getRandomValues` avec un tirage par rejet, ce qui garantit que chaque face a exactement la même probabilité.

## Utilisation

Ouvrir `index.html` dans un navigateur, ou activer GitHub Pages sur la branche `main`.
