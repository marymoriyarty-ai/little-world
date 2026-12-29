# Little World

> Your personal universe. Your own little world.

Little World is a personal life-management and creative application: a dashboard for
everyday life, a fully customisable **Personal Room**, tasks, a journal, habits, a
bookshelf, visual collections and moodboards — one cohesive, dark-academia-meets-celestial
universe that works on desktop, the web and Android (installable PWA).

## Stack

| Layer | Technology |
| --- | --- |
| Front end | React 19 · Vite · TypeScript (strict) — no other runtime dependencies |
| Back end | Cloudflare Workers · Hono · Zod (shared validation) |
| Data | Cloudflare D1 (SQLite, versioned migrations) · Cloudflare R2 (images) |
| Offline | Service worker (shell, reads, images) + mutation outbox with replay |
| Auth | Email + password (PBKDF2-SHA256 via WebCrypto), HttpOnly session cookies |

## Quick start

```bash
npm install                 # installs all workspaces
npm run db:migrate:local    # applies migrations to the local D1 database
npm run dev                 # API on :8787 (wrangler, local D1/R2) + web on :5173 (Vite)
```

Open http://localhost:5173 and create an account. Everything runs locally — the local D1
and R2 simulators live in `.wrangler/state/`.

Production-style preview (built assets served by the Worker, service worker active):

```bash
npm run build               # typecheck + vite build → web/dist
npm run preview             # wrangler dev serving the built app on http://localhost:8787
```

### Scripts

| Script | Purpose |
| --- | --- |
| `npm run dev` | Worker API + Vite dev server together |
| `npm run build` | Typecheck every workspace, then build the web app |
| `npm run preview` | Serve the built app from the Worker (local D1/R2) |
| `npm run typecheck` | `tsc --noEmit` for shared, worker and web |
| `npm run db:migrate:local` | Apply new migrations locally |
| `npm run db:migrate` | Apply migrations to the remote database (requires Cloudflare auth) |
| `npm run deploy` | Build and deploy to Cloudflare (**run only when authorised**) |

## Project layout

```
shared/      Zod schemas, types and catalogs shared by the Worker and the web app
worker/      Cloudflare Worker API (Hono) — one route module per feature
web/         React app — design system (src/design, src/ui), libs (src/lib), modules (src/modules)
migrations/  Versioned D1 migrations (append-only)
docs/        Architecture, design system, module reference, conventions
scripts/     dev helper, API smoke tests
```

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Cloudflare architecture, data model, API, auth, offline sync
- [docs/DESIGN.md](docs/DESIGN.md) — the Little World design system
- [docs/MODULES.md](docs/MODULES.md) — every module: features, pages and endpoints
- [docs/CONVENTIONS.md](docs/CONVENTIONS.md) — how to add or change a module

## Deploying (requires your Cloudflare account)

1. `wrangler login`
2. `wrangler d1 create little-world-db` → put the returned `database_id` in `wrangler.jsonc`
3. `wrangler r2 bucket create little-world-media`
4. `npm run db:migrate` (applies `migrations/*.sql` to the remote database)
5. `npm run deploy`

No secrets are required: sessions are random tokens hashed in D1, and passwords are hashed
with PBKDF2 inside the Worker.
