# Alea — Tirage de dés

Logiciel de tirage aléatoire façon loto : une boule contenant les dés tourne, puis les dés en sortent un à un et se rangent dans la grille avec leur numéro.

## Fonctionnalités

- **Nombre de dés** : sans limite (testé jusqu'à 20 millions ; au-delà, la limite est la mémoire de l'ordinateur).
- **Nombre de faces** : sans limite (faces numérotées de 1 à n), jusqu'à 9 007 199 254 740 991, le plus grand entier exact en JavaScript.
- **Forme du dé** : sous le nombre de faces, le dé tourne en 3D, et les dés tirés gardent la forme de leur face :
  - 2 faces : pièce (cercle) ;
  - 4 faces : tétraèdre (triangle) ;
  - 6 faces : cube (carré) ;
  - 8 faces : octaèdre (triangle) ;
  - 12 faces : dodécaèdre (pentagone) ;
  - 20 faces : icosaèdre (triangle) ;
  - autre nombre pair jusqu'à 40 : trapézoèdre, comme le dé à 10 (cerf-volant) ;
  - nombre impair jusqu'à 39 : dé long (rectangle) ;
  - plus de 40 faces : boule (cercle).
- **Animation** : la boule tourne, puis les dés sortent par la goulotte et viennent se poser dans la grille.
- **Combien de fois est sorti un nombre ?** : on saisit un nombre et les dés correspondants **s'allument en rouge**, avec le nombre de fois où il est sorti.
- Le bouton « Allumer » (rouge pâle quand c'est éteint, rouge foncé quand c'est allumé) allume les dés, puis les éteint au clic suivant. Un clic sur un dé allume aussi tous les dés de cette valeur.
- Option **tirage instantané** pour enchaîner les tirages sans attendre l'animation.

Le hasard utilise `crypto.getRandomValues` avec un tirage par rejet, ce qui garantit que chaque face a exactement la même probabilité.

## Utilisation

Ouvrir `index.html` dans un navigateur, ou activer GitHub Pages sur la branche `main`.
