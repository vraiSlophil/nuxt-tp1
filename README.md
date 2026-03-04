# TP1 - Premier projet Nuxt

Projet Nuxt realise pour le TD "Premier projet Nuxt".

Réalisé par Nathan OUDER.

## Lancer le projet

```bash
npm install
npm run dev
```

Serveur local par defaut: `http://localhost:3000`

## Fichiers du template Nuxt et utilite

- `package.json`: scripts (`dev`, `build`, `preview`) et dependances du projet.
- `nuxt.config.ts`: configuration globale Nuxt (compatibility date, devtools, CSS global).
- `tsconfig.json`: configuration TypeScript du projet (s'appuie sur les types Nuxt generes).
- `app/app.vue`: composant racine de l'application (layout global + `NuxtPage`).
- `public/`: fichiers statiques servis tels quels (`/robots.txt`, favicon, logo public).
- `app/assets/`: ressources traitees par le bundler (CSS global, image importee dans une page).

## TD realise

### 1) Pages

- `app/pages/bonjour.vue`
- `app/pages/a-propos.vue`
- Navigation avec `NuxtLink` ajoutee dans `app/app.vue`
- Remplacement de `NuxtWelcome` par `NuxtPage`

### 2) Page dynamique

- `app/pages/posts/[id].vue`
- Lecture de `route.params.id` et affichage d'un titre selon l'ID:
  - `1` -> `C'est l'heure du duel`
  - `2` -> `En avant Pikachu`
- Navigation entre articles (`/posts/1`, `/posts/2`, `/posts/3`)

### 3) Ressources + styles

- Logo via `public/logo-public.svg` (accessible avec `/logo-public.svg`)
- Logo via `app/assets/images/logo-assets.svg` (importe dans Vue)
- CSS global dans `app/assets/css/main.css`, charge via `nuxt.config.ts`

## Routes principales

- `/`
- `/bonjour`
- `/a-propos`
- `/posts/1`
- `/posts/2`
- `/posts/3`
