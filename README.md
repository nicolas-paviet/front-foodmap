# OhMyFood Front-End

## English

### Overview
This repository contains the front-end for the **OhMyFood** experience: a static website that promotes four curated restaurants through an animated landing page and dedicated menu pages. The interface is written in semantic HTML and styled with Sass-generated CSS, highlighting smooth loading animations, responsive cards, and Font Awesome icons.

### Features
- Landing page showcasing restaurant discovery, step-by-step ordering guidance, and interactive cards that link to each menu.
- Individual restaurant pages presenting starters, mains, and desserts with staggered reveal animations and pricing.
- Global loader animation and reusable utility classes for consistent transitions across pages.

### Project Structure
- `index.html` – Home page featuring the restaurant list and primary call-to-action.
- `*.html` – Restaurant-specific menu pages (`la_palette_du_gout.html`, `la_note_enchantee.html`, `a_la_francaise.html`, `le_delice_des_sens.html`).
- `sass/` – Modular Sass sources split into base, layout, page, and utility partials, compiled into the production stylesheet.
- `css/style.css` – Generated CSS served by every page.
- `images/` – Assets for logos and restaurant photography.

### Getting Started
1. **Install dependencies** – Ensure Node.js is available, then install the Sass compiler (recommended as a dev dependency):
   ```bash
   npm install --save-dev sass
   ```
2. **Compile Sass** – Run the watcher to compile `sass/main.scss` into `css/style.css` during development:
   ```bash
   npm run sass
   ```
3. **Preview the site** – Open `index.html` directly in a browser or serve the folder with any static HTTP server:
   ```bash
   npx serve .
   ```

### Development Notes
- The project relies on Font Awesome 6 via CDN for icons.
- Google Fonts (Roboto and Shrikhand) are imported in the stylesheet for consistent typography.
- Animations use utility classes (`menuAppear`, `delay-*`) defined in the generated CSS to stagger menu item reveals.

---

## Français

### Aperçu
Ce dépôt regroupe l'interface **OhMyFood** : un site statique qui met en avant quatre restaurants sélectionnés à travers une page d'accueil animée et des pages menus dédiées. L'interface est réalisée en HTML sémantique et stylisée avec du CSS généré par Sass, offrant un chargement fluide, des cartes responsives et des icônes Font Awesome.

### Fonctionnalités
- Page d'accueil présentant la découverte des restaurants, les étapes de commande et des cartes interactives vers chaque menu.
- Pages restaurants détaillant entrées, plats et desserts avec animations progressives et indication des prix.
- Animation de chargement globale et classes utilitaires réutilisables pour des transitions cohérentes entre les pages.

### Structure du projet
- `index.html` – Page d'accueil avec la liste des restaurants et l'appel à l'action principal.
- `*.html` – Pages menus des restaurants (`la_palette_du_gout.html`, `la_note_enchantee.html`, `a_la_francaise.html`, `le_delice_des_sens.html`).
- `sass/` – Sources Sass modulaires réparties en partials de base, layout, pages et utilitaires, compilées en feuille de style finale.
- `css/style.css` – CSS généré consommé par l'ensemble des pages.
- `images/` – Ressources graphiques : logo et photographies des restaurants.

### Prise en main
1. **Installer les dépendances** – Assurez-vous de disposer de Node.js, puis installez le compilateur Sass (de préférence en dépendance de développement) :
   ```bash
   npm install --save-dev sass
   ```
2. **Compiler le Sass** – Lancez le watcher pour compiler `sass/main.scss` vers `css/style.css` pendant le développement :
   ```bash
   npm run sass
   ```
3. **Visualiser le site** – Ouvrez `index.html` directement dans un navigateur ou servez le dossier avec un serveur HTTP statique :
   ```bash
   npx serve .
   ```

### Notes de développement
- Le projet s'appuie sur Font Awesome 6 via CDN pour les icônes.
- Les polices Google (Roboto et Shrikhand) sont importées dans la feuille de style pour garantir une typographie homogène.
- Les animations utilisent des classes utilitaires (`menuAppear`, `delay-*`) définies dans le CSS généré pour dévoiler progressivement les éléments du menu. 
