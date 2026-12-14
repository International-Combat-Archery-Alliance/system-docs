# Frontend — `icaa.world`

The website is a **React + TypeScript SPA** built with **Vite**, **TailwindCSS** and **shadcn/ui**, deployed as static assets on **Cloudflare Pages** with SPA fallback (client-side routing). No SSR.

## Key stack

- Routing: `react-router-dom` (`<BrowserRouter>`)
- Data fetching: TanStack Query with clients generated per backend by `@hey-api/openapi-ts` (`bun run codegen`) into `src/api/<service>/` (e.g. `src/api/events/`) — a fetch client, types, an SDK, and TanStack Query option factories; codegen pulls each service's `openapi.json` from `api.icaa.world`
- Forms: React Hook Form + Zod; widgets: `@react-oauth/google`, `react-turnstile`, `@stripe/react-stripe-js`, EditorJS (article content), maplibre/react-map-gl
- Observability: New Relic browser agent + OpenTelemetry web SDK (dev traces to local OTLP endpoint)
- Tooling: `bun` (install/lint/build/dev)

## Pages

The SPA covers: home and static info pages, events (listing, details, free-agent/team registration, payment + confirmation), circuits (public `/circuits` list and `/circuits/:circuitId` detail + standings), articles, newsletter signup, donations (embedded checkout + thank-you), the admin console (including the circuits console: create/edit circuit + points table, assign member events), MVP voting, ESPN pages, and a contact page that posts to Formspree (endpoint in `src/pages/Contact.tsx`). Exact paths are declared in `src/App.tsx`.

## API wiring

- One context provider per backend in `src/context/` (`*QueryClientContext.tsx`). All clients set `credentials: 'include'` and wrap requests with `createAuthMiddleware()` (`src/lib/authMiddleware.ts`).
- Base URLs come from Vite env vars, all `https://api.icaa.world` in prod; `.env.development` points at local SAM ports (`localhost:3000`–`3006`).
- **Auth middleware**: on any 401 (except `/login/refresh` itself), single-flight `POST /login/refresh` (cookie-based token rotation), then retry the failed request. See [auth.md](auth.md).
- Session state: `userInfo` + `AuthStatus` in localStorage (`src/context/userInfoContext.tsx`); hydrated via `GET /login/session` on boot. Route guards: `ProtectedRoute` and `AdminOnlyRoute` (checks `userInfo.roles` includes `ADMIN`).

## Production env vars

| Var | Purpose |
|---|---|
| `VITE_{EVENT,LOGIN,ASSETS,DONATION,ARTICLES,MAILING_LIST,VOTING}_API_URL` | API base URLs (all `https://api.icaa.world`) |
| `VITE_TURNSTILE_SITE_KEY` | Turnstile widget site key |
| `VITE_STRIPE_PUBLISHABLE_KEY` | Stripe embedded checkout |
| `VITE_NEW_RELIC_{ACCOUNT_ID,BROWSER_KEY,APPLICATION_ID}` | New Relic browser monitoring |
| `VITE_ENABLE_VOTE_TIMELOCK` | Feature flag for voting timelock |

(Debug/trace env vars like `VITE_OTEL_EXPORTER_OTLP_ENDPOINT` are dev-only — see Dev below.)

The Google OAuth `clientId` (`1008624351875-q36btbijttq83bogn9f8a4srgji0g3qg.apps.googleusercontent.com`) is hardcoded in `App.tsx` — it must match the audience `login` validates against.

## Payment flows

- **Donation**: `POST /donations/v1` → `clientSecret` → `<StripeEmbeddedCheckout>`; success page is `/donation/success`.
- **Event payment**: `POST /events/v1/{id}/registrations` → `clientSecret` → embedded checkout; success via `/events/:eventId/success`.

## Building / deploying

- `bun run build` → `dist/`; `wrangler.jsonc` serves `./dist` as static assets with single-page-application 404 handling (project `icaa-world`).
- Dev: `bun run full-dev` starts frontend + all backends via docker compose / `make local`; Turnstile uses Cloudflare's always-pass test keys locally, and `VITE_OTEL_EXPORTER_OTLP_ENDPOINT` points the web SDK at the local Jaeger OTLP endpoint.