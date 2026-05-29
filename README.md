# O'Recipes

Application web de gestion de recettes de cuisine, développée avec Svelte 5 et Vite,
dans le cadre de la formation Concepteur Développeur d'Applications (O'clock).

L'application permet de consulter, ajouter, modifier, supprimer et filtrer des recettes.
Les données sont stockées via une API REST **PocketBase**.

## Stack technique

- **Svelte 5** — framework de composants (runes : `$props`, `$state`)
- **Vite** — serveur de développement et build
- **@iconify/svelte** — icônes
- **svelte-exmarkdown** — rendu Markdown
- **PocketBase** — back-end / API REST (source de données)

## Architecture

```
.
├── index.html
├── vite.config.js
├── public/                 Images des recettes (.webp)
└── src/
    ├── main.js             Point d'entrée
    ├── App.svelte          Composant racine (état + logique API)
    ├── app.css             Styles globaux
    └── components/
        ├── Header.svelte        En-tête + barre de recherche
        ├── RecipeList.svelte    Liste des recettes
        ├── RecipeCard.svelte    Carte d'une recette (réutilisable)
        ├── RecipeForm.svelte    Formulaire d'ajout / d'édition
        └── ConfirmModal.svelte  Modale de confirmation de suppression
```

## Fonctionnalités

- Affichage de la liste des recettes (chargées depuis l'API au montage)
- Ajout d'une recette via un formulaire
- Modification d'une recette existante
- Suppression d'une recette **après confirmation** (modale dédiée)
- Filtrage des recettes en temps réel par nom
- Composants réutilisables, communication parent ↔ enfant via props et callbacks
- Accessibilité : `aria-label` sur les boutons, texte alternatif sur les images

## Prérequis

- Node.js (version 20 ou supérieure recommandée)
- Un serveur **PocketBase** exposant une collection `recipes`, accessible sur
  `http://localhost:8090`

## Installation

### 1. Installer les dépendances

```bash
npm install
```

### 2. Démarrer PocketBase

Téléchargement depuis le site officiel : https://pocketbase.io/
Lancement du serveur : ./pocketbase serve

Lancer le serveur PocketBase (port `8090`) avec une collection `recipes`
contenant les champs `title`, `image`, `description`.

### 3. Lancer l'application

```bash
npm run dev       # serveur de développement
npm run build     # build de production (dossier dist/)
npm run preview   # prévisualisation du build
```

Le serveur de développement est accessible sur `http://localhost:5173`.

## Scripts npm

| Script | Description |
|--------|-------------|
| `npm run dev` | Serveur de développement Vite |
| `npm run build` | Build de production (`dist/`) |
| `npm run preview` | Prévisualisation du build |

## Auteur

Nathalie Leduc — formation CDA, O'clock.
