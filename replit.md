# Zahara Online Market (ዛህራ ኦንላይን)

An Ethiopian e-commerce platform selling women's fashion, men's clothing, shoes, bags, home goods, and mobile accessories. Amharic-language UI throughout with pink/purple brand identity.

## Run & Operate

- `pnpm --filter @workspace/zahra-shop run dev` — run the frontend (port assigned by workflow)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS + shadcn/ui + wouter routing
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/zahra-shop/` — React frontend (client shop + admin panel)
- `artifacts/zahra-shop/public/product/` — Product images (set1.jpg–set39.jpg)
- `artifacts/api-server/src/routes/` — Backend route handlers (products, orders, admin)
- `lib/db/src/schema/` — Drizzle DB schema (products, orders, order_items tables)
- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth)
- `lib/api-client-react/src/generated/` — Generated React Query hooks
- `lib/api-zod/src/generated/` — Generated Zod validation schemas

## Architecture decisions

- Admin and client share the same PostgreSQL database via the same Express API
- Admin authentication is simple credential check (admin/zahra123) — state stored in localStorage
- Product images served from `public/product/` at `/product/setN.jpg`
- Orders generate sequential refs like `#ZHR-0001`
- On order placement, a Telegram notification link opens to @zhara_mustefa

## Product

- **Client shop**: Browse 31+ products by category (women, men, shoes, bags, goods, mobile), add to cart, checkout with name/phone/address
- **Admin panel** (`/admin`): Login → stats dashboard → product catalog CRUD → orders list
- Both admin and client see the same live product catalog and order history from the database

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After OpenAPI spec changes, always run codegen before implementing routes or frontend code
- Product img field stores relative paths like `product/set1.jpg` — frontend prefixes with `import.meta.env.BASE_URL`
- Admin credentials hardcoded: username `admin`, password `zahra123`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
