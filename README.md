# Build a Responsive Photo Gallery — Projet HTML & CSS (Flexbox)

Ce projet consiste à créer une **galerie photo** responsive à l’aide de **CSS Flexbox**.
L’objectif est de comprendre et de mettre en pratique les **principes du modèle Flexbox**, ses propriétés principales et leur utilisation dans un layout moderne et adaptable à toutes les tailles d’écran.

---

## Description du projet

Le projet **Responsive Photo Gallery** est une page web statique affichant une collection d’images organisées en grille flexible.

Grâce à **CSS Flexbox**, la disposition des images s’adapte automatiquement à la taille de la fenêtre, garantissant un affichage harmonieux sur mobile, tablette et ordinateur.

Ce projet permet de pratiquer :

- les propriétés fondamentales du **modèle flexbox** (`display: flex`, `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, etc.) ;
- la gestion de **l’espacement et de l’alignement** des éléments dans un conteneur ;
- la **responsivité** sans media queries complexes ;
- la **structure HTML sémantique** pour organiser le contenu d’une galerie.

---

## Objectifs du projet

- Créer une **page HTML** structurée contenant un conteneur `.gallery` pour les images.
- Utiliser CSS Flexbox pour :
   - disposer les images en lignes et colonnes flexibles ;
   - gérer l’alignement et l’espacement entre les images ;
   - permettre aux éléments de **s’adapter** à la taille du conteneur.
- Expérimenter les propriétés :
   - `flex-direction`
   - `flex-wrap`
   - `justify-content`
   - `align-items`
   - `flex-flow`
   - `align-self`
- Rendre la galerie **responsive et esthétique** (bordures, object-fit, box-sizing, etc.).

---

## Aperçu du résultat

Une démo en direct est disponible ici :

https://idriss-enone.github.io/photo-gallery/

![Aperçu du projet](images/demo.PNG)

Vous pouvez également **voir le résultat en ligne sur CodePen** :
[https://codepen.io/idriss-enone/full/JoGeLMK](https://codepen.io/idriss-enone/full/JoGeLMK)

---

## Compétences acquises

- Compréhension du **modèle Flexbox** et de ses axes(axe principal et axe transversal).  
- Maîtriser les **propriétés clés** de Flexbox :
   - `display: flex;` pour créer un conteneur flexible ;
   - `flex-direction` pour définir l’orientation des éléments ;
   - `flex-wrap` pour gérer le retour à la ligne ;
   - `justify-content` pour aligner les éléments sur l’axe principal ;
   - `align-items` pour aligner les éléments sur l’axe transversal ;
   - `flex-flow` pour combiner direction et retour à la ligne.
- Créer une **mise en page fluide et adaptable** sans utiliser `float` ou `position`.
- Développer une galerie d’images responsive simple et esthétique.


---

## Technologies utilisées

| Technologie | Description |
|--------------|-------------|
| **HTML5** | Structure et contenu de la page |
| **CSS3 (Flexbox)** | Mise en forme et disposition flexible |
| **VS Code** | Éditeur de code utilisé |

---

##  Lancer le projet

1. **Cloner le dépôt GitHub :**
   ```bash
   git clone https://github.com/idriss-enone/photo-gallery.git 

2. **Ouvrir le projet :**

  - Ouvrir le dossier dans VS Code.
  - Lancer le fichier `index.html` dans votre navigateur.
