# Abdelrahman Mostafa | Portfolio

> [Illustrated case study](https://github.com/3bdomos2afa/3bdomos2afa/blob/main/work/portfolio.md): what the project does, implementation choices and links into the source.

![React](https://img.shields.io/badge/React-61DAFB?style=flat) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

My personal portfolio website, at **https://3bdomos2afa.github.io**

> The live site is built and deployed from `main` by the GitHub Actions workflow in `.github/workflows/pages.yml` (GitHub Pages source: GitHub Actions). Pushes to `main` build and publish automatically; changes that only touch `README.md`, `LICENSE`, or `docs/**` do not trigger a deploy. The `gh-pages` branch remains as a fallback snapshot.

## Preview

![Local production build preview](docs/preview.svg)

## Tech stack

- React + TypeScript
- Vite
- Tailwind CSS + shadcn/ui
- Deployed with GitHub Pages

## What’s inside

- A single scrolling page with an introduction, skills overview, project showcase and contact section.
- Framer Motion for transitions and section animations, with visual effects kept in dedicated components.
- GitHub Actions builds and deploys the Vite output to GitHub Pages.

| Area | Where to look |
| :--- | :--- |
| Page composition and scrolling sections | [`src/pages/Index.tsx`](src/pages/Index.tsx) |
| Reusable sections and visual effects | [`src/components/`](src/components) |
| Deployment pipeline | [`pages.yml`](.github/workflows/pages.yml) |
| Test configuration | [`vitest.config.ts`](vitest.config.ts) |

## Run locally

```bash
npm install
npm run dev
```

## Tests and production build

```bash
npm ci
npm test
npm run build
```

A GitHub Actions build workflow is included. The production build was checked locally with Node.js 22.