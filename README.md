# Restaurant Engine

Express + TypeScript backend for a WhatsApp-integrated restaurant menu PWA serving Nairobi restaurants. It takes a customer's cart, verifies it against the CMS, saves the order, and returns a pre-filled WhatsApp link addressed to the restaurant.

**Live:** `https://restaurant-engine-nine.vercel.app` (all API routes live under `/api/v1`)

## How the pieces fit together

| Piece              | Repo                       | Owns                                                            |
| ------------------ | -------------------------- | --------------------------------------------------------------- |
| Frontend (Next.js) | `restaurant-menu-frontend` | Customer-facing menu and cart                                   |
| CMS (Strapi)       | `restaurant-menu-cms`      | Menu content: categories, dishes, addons, images                |
| This service       | `restaurant-engine`        | Orders, customers, loyalty groundwork, WhatsApp link generation |

Menu content never lives in this database. Orders store a snapshot of what was ordered, and item names and prices are always resolved from the CMS at order time.

## Stack

- Express 5 + TypeScript (ESM, `"type": "module"`)
- Supabase (Postgres), accessed with the service role key
- Zod for request validation
- `tsx` for local development, `tsc` for production builds
- Deployed on Vercel
- pnpm

## API

Full request and response shapes are in the separately shared API reference. Summary:

| Method | Path                | Purpose                                                          |
| ------ | ------------------- | ---------------------------------------------------------------- |
| `GET`  | `/health`           | Liveness check (not under `/api/v1`)                             |
| `POST` | `/api/v1/orders`    | Create an order, returns the order and a `whatsapp_url`          |
| `POST` | `/api/v1/customers` | Create or update a loyalty profile (phone number, optional name) |

Errors are JSON. Validation failures return `400` with `error` as an array of Zod issues. Everything else returns `error` as a plain string.

### What happens on `POST /api/v1/orders`

1. Validate the body with Zod. A `dine_in` order needs `table_number`, a `delivery` order needs `delivery_address`.
2. Look up the branch and its parent restaurant (for the restaurant's WhatsApp number). Unknown branch returns `404`.
3. Resolve every item against the CMS. The client sends only `cms_item_id` and `qty`. Name and price come from the CMS, and each item must belong to the same restaurant as the branch, otherwise `400`.
4. Calculate the total server-side from the CMS prices.
5. If `customer_phone` was sent, find or create the customer. Ordering without a phone number always works.
6. Build the WhatsApp message and `wa.me` link.
7. Insert the order and return `201` with `{ order, whatsapp_url }`.

The frontend redirects the customer to `whatsapp_url`. After that, control leaves this system entirely: WhatsApp gives no callback, so the server never learns whether the message was actually sent.

## Data model

Defined by SQL migrations applied in order in the Supabase SQL editor:

1. `001_init_schema.sql`: `restaurants`, `branches`, `customers`, `loyalty_stamps`, `orders`, plus RLS policies
2. `002_add_order_type_and_delivery.sql`: adds `order_type`, `table_number`, `delivery_address` to `orders`, with a check constraint that exactly one of table or address is set to match the order type
3. `003_loyalty_restaurant_scope.sql`: re-scopes `loyalty_stamps` from branch to restaurant

Key decisions:

- **Every restaurant has at least one branch**, even single-location ones, so multi-branch support needs no later migration.
- **Loyalty is per restaurant, not per branch.** Stamps carry across all of a restaurant's branches.
- **`orders.customer_id` is nullable.** Anonymous ordering is the default, loyalty is opt-in.
- **`orders.items` is a snapshot** (cms_item_id, name, price, qty), so history stays accurate if a CMS item is later renamed, repriced, or deleted.
- **RLS is enabled** on `restaurants`, `branches`, `orders` and `loyalty_stamps`, scoped by `restaurants.owner_id = auth.uid()`. Customer-facing writes go through this server using the service role key, which bypasses RLS by design, because customers never authenticate. `customers` has no RLS and is only written by the server.
- **Menu content is not stored here.** `restaurant_id` values in the CMS are plain UUID strings pointing at `restaurants.id`, with no cross-database foreign key.

## Project structure

```
src/
  server.ts                 App entry point, mounts /health and /api/v1
  routes/
    index.ts                Groups routers under /api/v1
    orders.ts               POST /orders
    customers.ts            POST /customers
  schemas/
    orderSchemas.ts         Zod schemas and inferred types for orders
    customerSchemas.ts      Zod schema for customer profile requests
  services/
    cmsMenu.ts              Fetches and verifies items against the CMS
    customers.ts            findOrCreateCustomer, updateCustomerName
    whatsappPayload.ts      Builds the message text and wa.me link
  lib/
    supabaseClient.ts       Service-role Supabase client (server only)
  middleware/
    errorHandler.ts         Central JSON error handler, registered last
```

## Environment variables

| Variable                    | Purpose                                                                   |
| --------------------------- | ------------------------------------------------------------------------- |
| `SUPABASE_URL`              | Supabase project URL                                                      |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key. Bypasses RLS, never expose it to a browser or commit it |
| `CMS_BASE_URL`              | CMS API base, e.g. `https://restaurant-menu-cms-s0ac.onrender.com/api`    |

## Local development

```bash
pnpm install
cp .env.example .env   # then fill in the values above
pnpm dev               # tsx watch src/server.ts, listens on port 4000
```

Local requests go to `http://localhost:4000/api/v1/...`.

## Build and deploy

```bash
pnpm run build   # tsc, outputs to dist/
pnpm run start   # node dist/server.js
```

Deployed on Vercel with no `vercel.json` and no `api/` wrapper. Vercel's Express support recognises `src/server.ts` as an entrypoint and accepts either a default-exported app or the `app.listen()` port-listener pattern used here (see [Express on Vercel](https://vercel.com/docs/frameworks/backend/express)). Older guides that describe a `vercel.json` or an `api/` wrapper predate this. Things that matter for the deploy:

- Set the three environment variables above in the Vercel dashboard. `.env` is gitignored and never deployed.
- `packageManager` in `package.json` pins pnpm, and `ENABLE_EXPERIMENTAL_COREPACK=1` is set in Vercel, because Vercel's default pnpm version could not parse a pnpm 11 lockfile.
- `typescript` is pinned to the 6.x line. TypeScript 7.0's native `tsc` crashed inside Vercel's build environment.
- Expected errors are returned directly by the routes (`400` for validation and bad CMS items, `404` for an unknown branch). `errorHandler` is only the safety net for unexpected failures: Express 5 forwards an error thrown or a promise rejected inside an async handler to it, so a CMS outage or database error returns clean JSON with a `500` instead of Express's default HTML page with a stack trace. It is registered last so it sits behind every route.

## Conventions and gotchas

- **Relative imports need a `.js` extension** (`import x from "./lib/supabaseClient.js"`), even though the files are `.ts`. This is required by `nodenext` module resolution.
- **`cms_item_id` is the CMS item's `documentId`**, an alphanumeric string, not a UUID. Do not validate it with `.uuid()`.
- **Never trust prices from the client.** The only client inputs used for items are `cms_item_id` and `qty`.
- **Order latency depends on the CMS.** `POST /orders` calls the CMS, which runs on a free tier that sleeps when idle, so the first order after a quiet period can be slow.

## Not built yet

- **Staff order status updates** (`sent` to `confirmed` to `completed`). Designed as an owner-only, strictly sequential `PATCH`, authenticated with Supabase Auth, using the existing `restaurants.owner_id`. Not implemented.
- **Loyalty stamp awarding.** Nothing writes to `loyalty_stamps` yet. Auto-award versus staff-confirmed is undecided.
- **Phone OTP verification.** Deferred. Africa's Talking is the likely SMS provider.
- **Delivery fees.** Intentionally not modelled, the restaurant negotiates them over WhatsApp.
- **Possible migration to Neon + Better Auth** to consolidate with the CMS database. Treated as its own future project.
