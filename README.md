# DamaxAuto

Simple website design for DamaxAuto mechanic workshop — live at <https://damaxbarrie.ca>.

Built with [Astro](https://astro.build) 5 and [Tailwind CSS](https://tailwindcss.com), hosted on Firebase Hosting.

## Local setup

Requirements: [Node.js](https://nodejs.org) 22 or newer (see `.nvmrc`; `nvm use` picks it up) and npm.

```sh
git clone https://github.com/c0balt60/damaxauto.git
cd damaxauto
npm ci            # install exact versions from package-lock.json
npm run dev       # dev server at http://localhost:4321
```

Other commands:

| Command           | What it does                         |
| ----------------- | ------------------------------------ |
| `npm run build`   | Production build into `dist/`        |
| `npm run preview` | Serve the `dist/` build locally      |

Use npm (not pnpm/yarn) — `package-lock.json` is the only lockfile and CI uses it.

## Project layout

- `src/pages/` — one file per route (`index`, `about`, `services`, `pricing`, `contact`, `404`)
- `src/components/` — shared sections (navbar, hero, footer, …)
- `src/layouts/` — page wrappers (`Layout.astro` holds SEO/meta tags)
- `src/content/` — Markdown content (collections defined in `src/content.config.ts`)
- `src/assets/` — images processed by Astro; `public/` — files served as-is

Icons use [astro-icon](https://www.astroicon.dev) with local Iconify sets (`@iconify-json/bx`, `ic`, `mdi`, `uil`).
To use an icon from another set, install `@iconify-json/<set>` first.

## Deployment

Pushing to `main` deploys to Firebase Hosting (project `damaxauto-d15e7`) via GitHub Actions; pull requests get a preview channel.
This needs the `FIREBASE_SERVICE_ACCOUNT_DAMAXAUTO_D15E7` repository secret.

Manual deploy (requires access to the Firebase project):

```sh
npm install -g firebase-tools
firebase login
firebase experiments:enable webframeworks
firebase deploy --only hosting
```
