# Virinchhi

Static marketing & portfolio website for Virinchhi Studio, built with React 19, TypeScript, Vite 8, and Tailwind CSS v4, deployed to GitHub Pages.

## Local Development

```bash
yarn install --frozen-lockfile
yarn dev
```

## Scripts

- `yarn dev` — start the Vite dev server
- `yarn lint` — run `oxlint`
- `yarn build` — run TypeScript project build (`tsc -b`) and Vite production bundle
- `yarn preview` — preview the production build locally

## Deployment

Pushes to `main` automatically run `yarn lint` and `yarn build` and deploy `./dist` to GitHub Pages via `.github/workflows/deploy.yml`.

## Contact Form

The contact form opens a pre-filled `mailto:` draft to the studio email address (`CONTACT.email` in `src/data.ts`), since this is a static site with no backend server.
