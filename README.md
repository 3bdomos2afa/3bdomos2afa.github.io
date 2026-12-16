# Abdelrahman Mostafa | Portfolio

[Open the live site](https://3bdomos2afa.github.io/) · [Project case study](https://github.com/3bdomos2afa/3bdomos2afa/blob/main/work/portfolio.md)

## Published implementation

The live site uses HTML, inline CSS and vanilla JavaScript from [`index.html`](index.html). The page combines an introduction, skills, selected projects and contact details with a typed headline, scrolling effects and a canvas particle background.

| Area | Where to look |
| :--- | :--- |
| Published markup, styles and motion | [`index.html`](index.html) |
| Build configuration | [`vite.config.ts`](vite.config.ts) |
| Deployment pipeline | [`pages.yml`](.github/workflows/pages.yml) |

GitHub Actions builds the Vite output and publishes it to GitHub Pages. Documentation-only changes do not trigger that deployment.

## Separate React implementation

The repo also contains [React and TypeScript components](src/pages/Index.tsx) using Tailwind CSS, shadcn/ui and Framer Motion. The root HTML entry does not mount that implementation. [Vitest configuration](vitest.config.ts) is present, but the Pages workflow does not run tests.

## Run locally

```bash
npm ci
npm run dev
```

To check the production build:

```bash
npm run build
npm run preview
```
