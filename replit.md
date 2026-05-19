# SkillCircle

A peer-to-peer local skill sharing platform where users list skills to teach, discover and book sessions, message each other, and leave reviews.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/skillcircle run dev` — run the frontend (port 24064)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env (production): `SESSION_SECRET` — secret for session signing

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 (port 8080, path `/api`)
- Frontend: React 18 + Vite 7 + Tailwind CSS 4 (port 24064, path `/`)
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- UI: shadcn/ui + Radix UI primitives
- Routing: Wouter (client-side)
- Data fetching: TanStack Query v5
- API codegen: Orval (from OpenAPI spec)
- Auth: express-session + bcryptjs (session stored in `session` table)
- Logging: pino + pino-http (JSON in prod, pretty in dev)
- Build: esbuild (CJS bundle for API)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI 3.1 spec (source of truth for the API contract)
- `lib/api-client-react/src/` — Generated React Query hooks (do not edit manually)
- `lib/api-zod/src/` — Generated Zod schemas (do not edit manually)
- `lib/db/src/schema/` — Drizzle table definitions (`users`, `listings`, `reviews`, `bookings`, `conversations`, `categories`, `messages`)
- `artifacts/api-server/src/routes/` — Express route handlers (auth, users, listings, reviews, bookings, conversations, dashboard, health)
- `artifacts/api-server/src/middlewares/auth.ts` — `requireAuth` middleware + session type augmentation
- `artifacts/skillcircle/src/pages/` — React page components
- `artifacts/skillcircle/src/components/` — Shared UI components

## Architecture decisions

- **Contract-first API**: OpenAPI spec → Orval generates both React Query hooks (frontend) and Zod schemas (backend). Both sides are always in sync.
- **Session-based auth**: HTTP-only cookies via express-session + connect-pg-simple. No JWT complexity; sessions are stored in Postgres.
- **Monorepo shared libs**: `@workspace/db`, `@workspace/api-zod`, `@workspace/api-client-react` are shared across artifacts via pnpm workspace links.
- **Trust proxy = 1**: Set in app.ts so Express respects X-Forwarded-* headers from the Replit reverse proxy — required for secure cookies to work in production.
- **CORS disabled in production**: Frontend and API are served from the same domain through the shared proxy, so CORS headers are not needed and are turned off in production.

## Product

- **Landing page** — Hero, live stats (user count, categories, cities), featured listings, nearby mentors, how-it-works section.
- **Explore** — Search and filter skill listings by keyword, category, level, format (online/offline), and price (free/paid).
- **Listing detail** — Full listing info, teacher bio, star rating, reviews, and a "Request to Book" CTA.
- **Dashboard** — Personal stats, recent activity feed, and upcoming bookings (authenticated users only).
- **Create Listing** — Form to publish a new skill session with category, level, pricing, format, duration, and tags.
- **Auth** — Register and login with email/password; sessions persisted in Postgres.

## User preferences

- Keep all server logging through pino (`req.log` in handlers, `logger` elsewhere). Never use `console.log` in server code.
- Run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI spec change before touching frontend or backend code.
- Seeded demo accounts all use password `password`. Emails: maya@, carlos@, aiko@, james@, sofia@example.com.

## Gotchas

- `pnpm run build` requires `PORT` and `BASE_PATH` env vars (set by workflows). Use `pnpm --filter @workspace/<pkg> run typecheck` to check types without building.
- `connect-pg-simple` logs a warning about `table.sql` on startup — this is a non-critical pruning-only issue.
- The Vite config throws if `PORT` or `BASE_PATH` env vars are missing — always start the frontend through its workflow, not bare `pnpm dev`.
- In production, `SESSION_SECRET` **must** be set as a secret or the server will refuse to start.
- The `session` table is auto-created by `connect-pg-simple` (`createTableIfMissing: true`) — no manual migration needed.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
- DB schema: `lib/db/src/schema/index.ts`
- API contract: `lib/api-spec/openapi.yaml`
- Theme / design tokens: `artifacts/skillcircle/src/index.css`
