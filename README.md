# Abdelrahman Mostafa | Portfolio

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

## Run locally

```bash
npm install
npm run dev
```

## Build check

```bash
npm ci --ignore-scripts
npm run build
```

A GitHub Actions build workflow is included. The production build was checked locally with Node.js 22.
