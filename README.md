# MerQato One

MerQato One is a multi-tenant business platform for Palawan resorts, hotels, restaurants, cafés, tours and service businesses. The React site, guest destinations and owner dashboard are served from one Cloudflare Worker with static assets.

## Stack

- React + TypeScript + Vite
- Cloudflare Workers for the same-origin API and static site
- Cloudflare D1 for users, sessions, businesses and workspace data
- Cloudflare R2 binding for future file uploads
- Secure cookie sessions and hashed invitation tokens

## Local development

```sh
npm install
npm run dev:worker
```

In another terminal:

```sh
npm run dev
```

The Vite server listens on port 8080 and proxies `/api` to the Worker on port 8787. The Worker uses local D1 and R2 simulations during development.

Apply the local schema once:

```sh
npm run db:migrate
```

## Production

1. Create a D1 database named `merqato-one` and an R2 bucket named `merqato-one-files`.
2. Replace `REPLACE_WITH_D1_DATABASE_ID` in `wrangler.toml` with the D1 database ID.
3. Build the static site and apply the schema to the remote database:

```sh
npm run build
npx wrangler d1 migrations apply merqato-one --remote
```

4. Deploy the Worker and static assets:

```sh
npx wrangler deploy
```

5. Add the production hostnames to the Cloudflare project and configure `go.merqato.digital` for guest destinations. Private administration can additionally be protected with Cloudflare Access.

Set `MASTER_ADMIN_EMAILS` as a comma-separated list of administrator email addresses in the Worker environment, or seed the `master_admins` table directly. Keep secrets in Cloudflare environment secrets, never in the browser or Git repository.

## Routes

- `/` — platform marketing site
- `/onboarding` — template-based business creation
- `/dashboard` — owner and staff workspace
- `/master-admin` — platform administration
- `/g/{slug}` — guest destination on the main host
- `go.merqato.digital/{slug}` — permanent guest destination

## Verification

```sh
npm run typecheck
npm test
npm run build
npx wrangler deploy --dry-run
```

The API uses server-side membership checks for every owner mutation. Public guest endpoints are limited to published businesses and never expose owner-only tables.
