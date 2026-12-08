# Exotic Cars

A car rental catalog for exotic cars, built with Next.js and TypeScript. The home page lists the fleet with brand, model and daily price, and each car has its own page where you can switch between color options in a carousel.

## Features

- Car list generated at build time with `getStaticProps` and incremental static regeneration
- Dynamic route per car and color (`/selected/[id]/[color]`)
- Color carousel with arrow navigation, keeping the selected color in the center
- Selected car state managed with Redux Toolkit
- Car data served by a Next.js API route (`/api/cars`)

## Tech stack

Next.js 12 · React 17 · TypeScript · Redux Toolkit · styled-components · React Bootstrap · Axios

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:3000.

The pages fetch the car list from the API route through Axios. Before running, set `baseURL` in `src/shared/services/api.ts` to your local address, for example `http://localhost:3000/api`.
