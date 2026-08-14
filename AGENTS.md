# Repo Guide

## Structure

This is a **git-submodule monorepo**. Each subdirectory is a separate git repository:

- `psychic-petals-novel/` — Markdown prose, outlines, story bible (standalone repo)
- `psychic-petals-platform/` — Full-stack web app (standalone repo)
  - `frontend/` — Next.js 16 + React 19 + Tailwind v4 + shadcn/ui + Firebase Auth
  - `backend/` — Express 5 + firebase-admin, ES modules (`"type": "module"`)

Changes in submodules do not auto-commit to the parent repo. Each must be committed/pushed independently.

## Commands

### Backend (`psychic-petals-platform/backend/`)

```bash
npm run dev          # nodemon dev server (port from .env, default 3000)
npm test             # vitest run (single pass)
npm run test:watch   # vitest in watch mode
```

Tests live in `scripts/**/*.test.js` and `utils/**/*.test.js` (see `vitest.config.js`).

### Frontend (`psychic-petals-platform/frontend/`)

```bash
npm run dev          # next dev
npm run build        # next build
npm run lint         # eslint (next core-web-vitals + typescript)
```

No separate typecheck script — run `npx tsc --noEmit` if needed.

## Key gotchas

- **Next.js 16 has breaking changes.** Before writing frontend code, check `node_modules/next/dist/docs/` for the current API surface. Do not rely on training-data knowledge of Next.js.
- **Backend is ES modules.** Use `import`/`export`, not `require`. All `.js` files are ESM.
- **Firebase service account** is Base64-encoded in `.env` (`FIREBASE_SERVICE_ACCOUNT_KEY`). See `backend/.env.example` for the encode command. Never commit the raw JSON or `.env` files.
- **Novel sync script** (`backend/scripts/sync-novel.js`) pushes markdown from the novel repo to Firestore. It expects `--novel-dir` and `--changed` args. Chapter paths must match `main/episode-NN/NN-slug.md`.
- **Frontend auth proxy** (`frontend/proxy.ts`) is a Next.js middleware that redirects unauthenticated users to `/auth`. It is not imported anywhere — Next.js picks it up by convention (or it may need to be moved to `middleware.ts`).
- **shadcn** components use the `base-nova` style with `@/components/ui` and `@/lib/utils` aliases. Run `npx shadcn add <component>` to add new ones.
- **Tailwind v4** — uses `@tailwindcss/postcss` plugin (not a `tailwind.config.js`). Configuration is in `app/globals.css`.

## Firebase data model

Firestore hierarchy: `novels/{id}` → `episodes/{num}` → `chapters/{num}`. See `backend/docs/DATABASE.md` for full schema. The novel ID is the constant `psychic_petals`.
