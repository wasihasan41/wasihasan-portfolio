# Syed Wasi Hasan — Portfolio

Built with [Astro](https://astro.build). Single-page portfolio: about, skills, projects, contact.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:4321 in your browser.

## Build for production

```bash
npm run build
npm run preview   # preview the production build locally
```

The static site is generated into the `dist/` folder.

## Deploy for free (Vercel — recommended)

1. Push this folder to a new GitHub repo (e.g. `portfolio`).
2. Go to https://vercel.com, sign in with GitHub, click "New Project", and select the repo.
3. Vercel auto-detects Astro — just click Deploy.
4. You'll get a live link like `wasihasan-portfolio.vercel.app`. Add that link to your resume and LinkedIn.

(Netlify works the same way if you prefer that instead.)

## Editing content

All content lives in `src/pages/index.astro`:
- `skills` array — add/remove skill tags
- `projects` array — add new projects here (path, name, year, stack, desc, href)
- Contact links are near the bottom of the file

Colors and fonts are defined as CSS variables in `src/styles/global.css`.
