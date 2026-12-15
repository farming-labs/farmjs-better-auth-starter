# Farm.js Better Auth Starter

A standalone authentication starter built with Farm.js, Better Auth, React, and Neon Postgres.

Current starter baseline: Farm.js `0.1.0`, the Farm Better Auth integration
`0.1.0`, and Better Auth `1.6.25`.

Requires Node.js 22.13 or newer.

## Included

- email and password sign-up and sign-in
- Better Auth session cookies
- a server-middleware-protected `/dashboard`
- pooled Postgres persistence and explicit Better Auth migrations
- pending, error, unauthorized, loading, and not-found states
- responsive starter UI
- exact Farm.js dependencies for reproducible installs

## Quick start

```bash
git clone https://github.com/farming-labs/farmjs-better-auth-starter.git
cd farmjs-better-auth-starter
cp .env.example .env.local
```

Generate a secret and place it in `BETTER_AUTH_SECRET`:

```bash
openssl rand -base64 32
```

Then install and start the app:

```bash
pnpm install
pnpm auth:migrate
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000), create an account, and continue to the protected dashboard.

## How it is wired

- [`src/lib/auth.ts`](./src/lib/auth.ts) creates the Better Auth instance and configures the pooled
  Postgres connection without touching the database during a build.
- [`src/lib/migrate-auth.ts`](./src/lib/migrate-auth.ts) runs schema migrations only when requested.
- [`farm.config.ts`](./farm.config.ts) mounts that instance through `@farm.js/better-auth`.
- [`src/lib/auth-client.ts`](./src/lib/auth-client.ts) exposes the browser client.
- [`src/lib/session.ts`](./src/lib/session.ts) resolves the current request session on the server.
- [`src/app/dashboard/middleware.ts`](./src/app/dashboard/middleware.ts) redirects unauthenticated requests before the dashboard route runs.
- [`src/app/dashboard/page.tsx`](./src/app/dashboard/page.tsx) reads the already-authorized session and renders the account UI.

Farm owns the catch-all integration route, so the starter does not need a manual API route:

```text
/api/auth/[...auth]
```

## Environment

| Variable | Purpose |
| --- | --- |
| `BETTER_AUTH_URL` | Public origin used by Better Auth |
| `BETTER_AUTH_SECRET` | Secret used to sign and encrypt auth data |
| `DATABASE_URL` | Pooled Postgres connection string |

Never commit `.env.local` or expose the database connection string.

## Deployment note

The starter uses `pg` with a small connection pool suitable for a pooled Neon endpoint. Add
`DATABASE_URL`, `BETTER_AUTH_SECRET`, and the production `BETTER_AUTH_URL` to your deployment
environment before building.

Run `pnpm auth:migrate` (or `farm migrate`) as an explicit deployment step before serving traffic.
The production build itself never runs database migrations.

The Farm deployment target is configured in [`farm.config.ts`](./farm.config.ts) for Vercel.

## Commands

```bash
pnpm dev         # start the development server
pnpm auth:migrate # apply Better Auth database migrations
pnpm type-check  # run TypeScript checks
pnpm build       # create the production build
pnpm check       # type-check and build
pnpm run deploy -- --prod  # deploy the prebuilt Farm output to Vercel
```

## License

MIT

<!-- Infra staging live deploy test (throwaway branch) -->
