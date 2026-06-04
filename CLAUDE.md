# CLAUDE.md

This file guides Claude Code (claude.ai/code) when working in this repository.

## Overview

`stackone-hub-demos` is a public showcase of the `@stackone/hub` web component mounted across
five frontend stacks (Vanilla HTML, Vue 3, Svelte 5, React 19, Angular 18). It deploys as a
single Vercel site with one path-based route per demo (`/vanilla/`, `/vue/`, `/svelte/`,
`/react/`, `/angular/`). Every demo consumes `@stackone/hub` from npm — there is no link to a
local hub checkout.

## Commands

Package manager: **npm** (each demo has its own `package-lock.json`; the root build orchestrates
per-demo `npm install`). Use only npm — do not introduce bun/pnpm/yarn. Node >= 20 required.

Root (what Vercel runs):
- `npm install` — install root deps (none beyond the build script).
- `npm run build` — runs `scripts/build-all.mjs`: builds every demo in isolation and assembles `dist/`.
- `npm run clean` — remove `dist/`, all `*/dist`, and all `*/node_modules`.

Per-demo dev (each subfolder is self-contained; `cd` in first, then `npm install`):
- `cd vue && npm run dev` — Vite dev server at http://localhost:5173/vue/
- `cd svelte && npm run dev` — Vite dev server at http://localhost:5173/svelte/
- `cd react && npm run dev` — Vite dev server at http://localhost:5173/react/
- `cd angular && npm start` — `ng serve` at http://localhost:4200/angular/
- `cd vanilla && npx serve .` — static server (no build, no package.json)

Per-demo build (invoked by the root build script):
- vue: `vue-tsc --noEmit && vite build`
- react: `tsc --noEmit && vite build`
- svelte: `vite build`
- angular: `ng build` (output at `angular/dist/stackone-hub-angular-demo/browser/`)

There is no separate lint command; the Vue/React builds typecheck via `*-tsc --noEmit`.

## Architecture

- **Root** — orchestration only. `scripts/build-all.mjs` builds each demo (`npm install` +
  `npm run build` in its folder), copies the output into `dist/<name>/`, and copies the landing
  `index.html` into `dist/index.html`. `vercel.json` pins `buildCommand`/`installCommand`/
  `outputDirectory: dist` with `trailingSlash: true`. Build failures abort the whole run.
- **Demos** — each subfolder is an independent project:
  - `vanilla/` — raw `index.html` + `main.js` + `style.css`, loads the web component from a CDN
    (unpkg) URL; `kind: 'static'`, copied verbatim.
  - `vue/`, `svelte/`, `react/` — Vite apps (`src/`, `index.html`, `vite.config.ts`). React uses
    the web component, not the React export. Vue registers it via `isCustomElement`; Angular uses
    `CUSTOM_ELEMENTS_SCHEMA`.
  - `angular/` — Angular standalone component; built with `ng build`, output under
    `dist/<project>/browser/`.
- **Token flow** — paste-only. A connect-session token is minted out of band and pasted into the
  demo's input; persisted to `localStorage` under `stackone-hub-token`. No in-browser auto-fetch
  (`POST /connect_sessions` only works against `localhost`).

## Conventions

- The `@stackone/hub` version is pinned per-demo in each `package.json` (and as a CDN URL in
  `vanilla/index.html`). To bump across the board, run `npm install @stackone/hub@latest` in each
  Vite/Angular demo and edit the unpkg URL in `vanilla/index.html`.
- `dist/` and all `*/dist` + `*/node_modules` are git-ignored; do not commit build output.
