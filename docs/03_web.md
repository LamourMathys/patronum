# Qualité Web et Transversal

### 1. Quelles sont les balises HTML sémantiques principales et comment hiérarchiser les titres h1 à h6 ?

* **Balises :** `<header>` (en-tête), `<nav>` (navigation), `<main>` (contenu principal), `<article>` (contenu autonome), `<section>` (section thématique), `<footer>` (pied de page).

* **Hiérarchie :** Un seul `<h1>` par page (le titre principal). Les niveaux de titres doivent se suivre logiquement (`<h1>` -> `<h2>` -> `<h3>`) sans sauter d'étape pour garantir une bonne accessibilité (lecteurs d'écran) et un meilleur référencement SEO.

```html
<main>
  <h1>Titre Principal de la Page</h1>
  <section>
    <h2>Sous-titre de section</h2>
  </section>
</main>
```

### 2. Quels formats d'image utiliser sur le web ? Comment nommer, dimensionner et charger une image ?

* **Formats :** WebP et AVIF (modernes, excellentes compressions), JPEG (photos), PNG (transparence), SVG (logos/icônes vectoriels).

* **Bonnes pratiques :** Noms explicites sans espaces (`mon-super-logo.webp`), dimensions adaptées au rendu réel (éviter d'afficher une image de 4000px en 300px), et attribut `loading="lazy"` pour le chargement différé hors écran.

```html
<img src="photo.webp" alt="Description de l'image" width="600" height="400" loading="lazy">
```

### 3. Qu'est-ce qu'un slug ? Pourquoi générer les pages depuis des données plutôt que créer une page par contenu ?

* **Slug :** La partie propre et lisible d'une URL représentant une ressource (ex: `/articles/mon-premier-article`).

* **Génération depuis des données :** Au lieu de créer un fichier HTML physique par contenu (ce qui est ingérable à grande échelle), on utilise un modèle de page unique (template) qui va chercher dynamiquement les données dans une base de données en fonction du slug. Cela garantit une maintenabilité et une évolutivité maximales.

```typescript
// Exemple d'URL dynamique utilisant un slug
// URL : /produits/casque-audio-sans-fil
```