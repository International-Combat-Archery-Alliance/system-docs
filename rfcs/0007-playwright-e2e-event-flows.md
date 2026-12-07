# RFC-0007: Playwright E2E coverage for event/competition flows

> Status: **Draft** · Date: 2026-12-07
> Applies to: `icaa.world` (SPA), `event-registration` (API), `login` (JWKS/session contract), `middleware` (CORS)
> Depends on: ADR-0010 (phases/revisions/snapshots), RFC-0002 (games/schedules/standings), RFC-0003 (playoffs)
> Related: [../docs/frontend.md](../docs/frontend.md), [../docs/auth.md](../docs/auth.md), [../docs/infrastructure.md](../docs/infrastructure.md)
> Branch context: the spike ran against `icaa.world` `feat/playoffs-ui-int65` and `event-registration` PR #157
> (INT-65). File/line references are from those branches and will drift as the code lands.

## 0. Executive summary

The event/competition flow is a good candidate for a small Playwright suite, but the
suite should **not** try to run the real login service, SAM, or the whole seven-service
stack.

Recommended shape:

- **Plain Go HTTP server** (`go build ./cmd` + run the binary) instead of
  `sam local start-api`. The event API is already a normal `net/http` server
  (`api/api.go:85` → `ListenAndServe`), and it starts in under a second. The only
  blocker is a hard-coded DynamoDB hostname in local mode.
- **DynamoDB Local** only (one container / one CI action), with the existing
  `event-registration` table schema.
- **A tiny test-only auth stub** (Bun) that serves:
  - `/login/.well-known/jwks.json`
  - `/login/session`
  - `/login/refresh`
  - `/test-token` (mints an admin user token)

  This replaces the real login service for event E2E. No production code changes and no
  weakening of production auth are required: the event API already supports
  `LOGIN_JWKS_URL` as an environment override (`event-registration/cmd/config.go:183-190`).
- **`vite build --mode e2e` + `vite preview`** on `http://localhost:4173`
  (allowed by CORS), with `VITE_ENABLE_NEW_EVENT_UI=true`.
- **Three specs**:
  1. Full admin golden path through the UI (create event → teams → qualifying →
     schedule → results → playoffs → results → finalize).
  2. Public event page (schedule / standings / bracket / final placement) from an
     API-seeded finalized event.
  3. API contract regression spec (no browser) for phase enum, required playoff field
     size, and playoff side override.
- **Separate `e2e.yml` workflow**, initially manual + nightly, then path-filtered PRs.
  Do not make it a required PR check until the INT-65 backend PR (#157) is merged and
  the suite has a couple of weeks of green nightly runs.

**Clear recommendation:** implement the API contract spec first (cheap, high value),
then the public-view spec, then the golden-path UI spec. Treat the UI golden path as a
non-blocking check until it proves stable.

---

## 1. What was actually verified in the spike

A prototype stack was run locally:

- Built a static Go binary:
  `CGO_ENABLED=0 go build -o /tmp/opencode/playwright-poc/event-api ./cmd` (~0.6 s).
- Ran it in an `alpine` container on the existing `icaa-shared` Docker network, with
  `AWS_SAM_LOCAL=true`, `DYNAMO_TABLE_NAME=event-registration-e2e`, and
  `LOGIN_JWKS_URL=http://host.docker.internal:3101/login/.well-known/jwks.json`.
- Ran a Bun auth stub (`/tmp/opencode/playwright-poc/auth-stub.ts`) that generated an
  RSA key at startup, served the JWKS and session, and minted an admin JWT.
- Drove the **entire event lifecycle over HTTP** with that token:
  create event → create 4 teams → seed CONFIRMED participations → PATCH `QUALIFYING` →
  generate 6 round-robin games → record results → set `playoffFieldSize=4` →
  generate 4 playoff games (2 semis + final + third place) → record results →
  PATCH `FINALIZED`.
- Verified the final `GET /bracket` returned the champion and placements `1..4`, and
  `GET /standings` returned the frozen final placements.

A production `vite build` with e2e env overrides also succeeded and `vite preview`
served `/`, `/admin`, and `/events/:id/event-details` with SPA fallback.

Notable gotchas found during the spike (important for the specs):

1. **PATCH requires the writable Event shape only.** The OpenAPI validator rejects
   `id`, `version`, and `signUpStats` in the request body with
   `InputValidationError`. A helper must strip those fields (and `championTeamId`)
   before PATCHing. The frontend already does this in
   `AdminScheduleConsole.tsx` (`eventWriteBody`), but API fixtures must do it too.
2. **CORS only allows `http://localhost:4173` and `http://localhost:5173`**, not
   `127.0.0.1` (`middleware@v0.5.0/cors.go:17-26`). Use `localhost` everywhere:
   frontend, event API, auth stub. A cookie set for `localhost` is then sent to the
   API on another port (cookies are port-agnostic).
3. **A hard reload of `/admin` bounces to `/` while the login session is loading.**
   `AdminOnlyRoute` passes `isSuccess && roles` straight into `ProtectedRoute`
   (`src/components/auth/AdminOnlyRoute.tsx:16-23`, `ProtectedRoute.tsx:14`), so a
   fresh page load has `isSuccess === false` and immediately redirects. Workaround for
   E2E: seed `userInfoV2` + `authStatusV2` in `localStorage` before navigating to
   `/admin`, or load `/` first, wait for the session and the Admin nav link, then
   navigate client-side. The localStorage values persist for later `page.goto` calls.
4. **`GET /events/v1` and the event detail page are public**, so no auth is needed for
   the public-view spec.
5. **The generate response counts** for 4 teams: 6 qualifying games, and 4 playoff
   games (including the third-place game). Do not assume 3 playoff games.

---

## 2. Minimal stack for the event flow

### Required

| Service | Why | Notes |
| --- | --- | --- |
| DynamoDB Local | Event/team/game persistence | Existing table schema from `docker-compose.yml` / `dynamo/db_test.go:makeTable` |
| Event API (plain binary) | All event/competition routes | `go build ./cmd`; runs as `net/http` server |
| Auth stub (Bun) | JWKS for the API + login session for the frontend | Test-only, never deployed |
| Frontend static build + preview | UI under test | `vite build --mode e2e` + `vite preview` |
| Playwright + Chromium | Browser test runner | Browser only for UI specs |

### Not required

- `assets-api`, `articles-api`, `donation-api`, `mailing-list-api`, `voting-api`.
  The golden path never opens those admin tabs and creates no event media/logo/images.
- The real `login` service. It generates ephemeral RSA keys at startup
  (`login/cmd/config.go:120-138`), so a pre-minted token cannot survive a restart;
  its Google validator also needs a real Google token. The stub replaces it.
- Stripe. Event creation only stores a price; payment/registration is not exercised.
- Turnstile / captcha. Admin seeding uses the MVP admin bypass, not public registration.
- Email/MailerSend/MailerLite. Local mode returns logging senders
  (`cmd/clients.go:78-135`).
- Jaeger/MinIO. The OTLP exporter is non-blocking; MinIO is only needed for assets.
- SAM / Docker Lambda emulation. See §3.

### Optional small enabler

`cmd/clients.go:29-47` hard-codes `http://dynamodb:8000` for local mode. That hostname
only resolves inside the `icaa-shared` Docker network. Two ways to handle it:

1. **Recommended one-line backend change (local-only):**
   ```go
   endpoint := getEnvOrDefault("DYNAMO_ENDPOINT", "http://dynamodb:8000")
   o.BaseEndpoint = aws.String(endpoint)
   ```
   Then the API binary can run directly on the CI runner with
   `DYNAMO_ENDPOINT=http://localhost:8000`. This is gated by `AWS_SAM_LOCAL=true`
   (`cmd/config.go:210-212`) and does not affect production.
   A PR would be tiny and is useful for local development too.
2. **No-backend-change fallback:** run the Go binary in a container on the
   `icaa-shared` network, exactly as the spike did. The image can be `alpine:3.22`
   (the binary is built with `CGO_ENABLED=0`) and the port mapped to `3000`.
   The auth stub then needs to be reachable at `host.docker.internal`.

Recommendation: do the one-line `DYNAMO_ENDPOINT` change as Phase 0. It removes a
Docker networking dependency from the e2e job and simplifies local runs.

---

## 3. Cheapest way to run the event API in CI

### Plain binary (recommended)

The API is not Lambda-specific. `cmd/main.go` calls:

```go
eventAPI.ListenAndServe(serverSettings.Host, serverSettings.Port)
```

and `api/api.go:85` builds a `net/http.Server` with the generated mux
(`HandlerFromMux`, `api/api.go:97`) plus CORS, OpenAPI validation, logging, and OTel
middleware. `AWS_SAM_LOCAL=true` switches it to local config:

- local DB endpoint (`cmd/clients.go:29-47`),
- local JWKS URL (`cmd/config.go:121-131`, overridable via `LOGIN_JWKS_URL`),
- logging email/subscriber adapters,
- non-production CORS.

CI command (with the `DYNAMO_ENDPOINT` change):

```bash
CGO_ENABLED=0 go build -o .e2e/event-api ./cmd
AWS_SAM_LOCAL=true \
HOST=0.0.0.0 PORT=3000 \
DYNAMO_ENDPOINT=http://localhost:8000 \
DYNAMO_TABLE_NAME=event-registration \
AWS_REGION=us-east-1 \
AWS_ACCESS_KEY_ID=local AWS_SECRET_ACCESS_KEY=local \
LOGIN_JWKS_URL=http://localhost:3001/login/.well-known/jwks.json \
OTEL_EXPORTER_OTLP_ENDPOINT=localhost:4317 \
.e2e/event-api
```

Without the `DYNAMO_ENDPOINT` change, use Docker:

```bash
docker run --rm --network icaa-shared \
  --add-host=host.docker.internal:host-gateway \
  -p 3000:3000 \
  -e AWS_SAM_LOCAL=true -e PORT=3000 \
  -e DYNAMO_TABLE_NAME=event-registration \
  -e LOGIN_JWKS_URL=http://host.docker.internal:3001/login/.well-known/jwks.json \
  -v "$PWD/.e2e/event-api:/app/bootstrap:ro" \
  alpine:3.22 /app/bootstrap
```

### Compared with `sam local start-api`

| | Plain binary | SAM |
| --- | --- | --- |
| Docker required | No (only DynamoDB) | Yes |
| Startup | < 1 s | tens of seconds to minutes |
| Build | `go build`, cacheable | `sam build` container image, heavier |
| Debuggability | Normal process/logs | Lambda container logs |
| Production fidelity | Handlers + mux + middleware | Adds API Gateway/Lambda adapter/base path |
| CI cost | Low | High and flakier |

Use SAM for a separate, optional smoke job only if API Gateway mapping is a concern.
The local plain binary already serves the same `/events/v1/...` paths the frontend
calls; in production `middleware.BaseNamePrefix` adds the `/events` prefix because
API Gateway strips the mapping key (`api/api.go:121`).

---

## 4. Auth strategy

### Why the current local flow cannot be used as-is

- The login service generates **ephemeral** RSA keys at startup:
  `login/cmd/config.go:120-138` (`token.GenerateUserDevKeypair`,
  `token.GenerateMachineDevKeypair`, kids `user-local` / `machine-local`).
- It exposes only the public JWKS (`login/cmd/jwks.go`), so a test runner cannot mint a
  matching token.
- Driving the real login flow requires a valid Google ID token
  (`login/api/google.go:31-49`), which needs a Google IdP mock or a real account.
- Machine tokens are rejected by the event API structurally: user-token validation
  requires `token_type=access` and a `user-*` kid
  (`auth@v0.5.0/token/user_validator.go:29-60`), so the m2m client-credentials endpoint
  is not a shortcut.

### Recommended: test-only auth stub + existing JWKS override

The event API validates user tokens through `token.NewKeyCache(cfg.JWKSURL)`
(`event-registration/cmd/main.go:149`). The JWKS URL is already configurable:

- `cmd/config.go:121-131` — `localAppConfig()` uses `jwksURLForEnv(api.LOCAL)`.
- `cmd/config.go:183-190` — `LOGIN_JWKS_URL` overrides both local and production.
- Production default remains `https://api.icaa.world/login/.well-known/jwks.json`.

The auth stub:

- generates a 2048-bit RSA keypair at process start (no committed private key),
- serves a JWKS with `kid: "user-e2e"` (must start with `user-`),
- exposes `GET /test-token` returning an RS256 JWT with:
  - `iss: "icaa.world"`, `aud: ["icaa-api"]` (the auth library defaults),
  - `token_type: "access"`,
  - `email: "e2e-admin@icaa.world"`,
  - `roles: ["ADMIN"]`,
  - `exp` ~1 hour in the future,
- serves `GET /login/session` returning the `UserInfo` shape
  (`expiresAt`, `profilePicURL`, `roles: ["ADMIN"]`, `userEmail`),
- serves `POST /login/refresh` with a fresh cookie (defensive; tests use a valid token),
- sets CORS headers for `http://localhost:4173` / `http://localhost:5173` with
  `Access-Control-Allow-Credentials: true` (the frontend calls the login client with
  `credentials: 'include'`, `src/lib/apiClient.ts:105-107`).

Playwright can either:

- set the cookie explicitly:
  ```ts
  await context.addCookies([{
    name: 'ICAA_ACCESS_TOKEN',
    value: token,
    domain: 'localhost',
    path: '/',
    sameSite: 'Lax',
    expires: Math.floor(Date.now() / 1000) + 3600,
  }]);
  ```
- or call the stub’s `/test-token` from the test fixture and then add the cookie.

The event API accepts the cookie (`api/openapivalidate.go:22`, `:59-64`) or a bearer
token (`:65-73`). Bearer is convenient for API-only specs; the cookie is required for
the UI because the generated client uses `credentials: 'include'`.

### Why this does not weaken production

- No production code path changes. The stub lives under `e2e/`, is not imported by
  `src/`, and is not bundled or deployed.
- `LOGIN_JWKS_URL` is an existing operational override. Production continues to use
  the real login JWKS.
- The stub key is generated per run, not committed. The token is short-lived. In the
  recommended host-run setup the stub binds to `127.0.0.1`; the Docker fallback must
  bind `0.0.0.0` so the API container can reach it via `host.docker.internal`, but that
  is still an ephemeral CI-only process.
- Do **not** add a dev mint endpoint to the real login service; that would be a new
  production attack surface for little benefit.

### Alternative (not recommended for now)

Add a local-only dev key path to the event API itself:
`token.NewKeyCache(cfg.JWKSURL, token.WithLocalMode(), token.WithDevKeys(...))`
(the auth library supports this at `auth@v0.5.0/token/keycache.go:99-124`; dev keys are
consulted only when local mode is set, `keycache.go:249-265`). It works, but it requires
a fixed private key in an env var and more backend code/guards. The stub achieves the
same result without touching the service.

### Frontend session / admin redirect caveat

`AdminOnlyRoute` does not wait for the login session. On a fresh hard load of `/admin`,
it redirects to `/` before `useLoginSession` resolves
(`src/context/userInfoContext.tsx:66-115`, `AdminOnlyRoute.tsx:16-23`). For E2E:

- Seed `localStorage` before navigation:
  - `authStatusV2` = JSON string `"authenticated"`
  - `userInfoV2` = `{ userEmail, roles: ["ADMIN"], expiresAt: <future ISO>, profilePicURL: "" }`
- Or load `/` first, wait for the session and the visible Admin nav link, then navigate.

The first approach is deterministic and avoids depending on the stub session for every
admin page. Keep the session stub for a small smoke assertion (e.g., `/` shows the Admin
link) and as documentation of the expected session contract.

---

## 5. Data setup

### DynamoDB

Use **DynamoDB Local** only.

CI (simplest): the same action the backend already uses:

```yaml
- uses: rrainn/dynamodb-action@v4.0.0
```

Local: the existing `docker-compose.yml` service:

```bash
docker compose up -d dynamodb
docker compose run --rm dynamo-setup-event-registration
```

Table schema (copy from `docker-compose.yml` / `dynamo/db_test.go:makeTable`):

- Table `event-registration`
- PK (`S`) / SK (`S`)
- GSI1: `GSI1PK` (`S`) / `GSI1SK` (`S`), projection ALL

CI table creation (AWS CLI is preinstalled on `ubuntu-latest`):

```bash
AWS_ACCESS_KEY_ID=local AWS_SECRET_ACCESS_KEY=local \
aws dynamodb create-table \
  --endpoint-url http://localhost:8000 \
  --region us-east-1 \
  --table-name event-registration \
  --billing-mode PAY_PER_REQUEST \
  --attribute-definitions \
    AttributeName=PK,AttributeType=S \
    AttributeName=SK,AttributeType=S \
    AttributeName=GSI1PK,AttributeType=S \
    AttributeName=GSI1SK,AttributeType=S \
  --key-schema \
    AttributeName=PK,KeyType=HASH \
    AttributeName=SK,KeyType=RANGE \
  --global-secondary-indexes '[
    {"IndexName":"GSI1","KeySchema":[
      {"AttributeName":"GSI1PK","KeyType":"HASH"},
      {"AttributeName":"GSI1SK","KeyType":"RANGE"}
    ],"Projection":{"ProjectionType":"ALL"}}
  ]'
```

No login table is needed. No assets/articles/etc. tables are needed.

### Seeding approach

Seed through the real event API, not by writing DynamoDB rows directly. This exercises
the same contract as the UI and keeps the fixtures honest.

Useful admin endpoints:

- `POST /events/v1` — create event (defaults to phase `SETUP`).
- `POST /events/v1/teams` — create team.
- `POST /events/v1/{eventId}/teams/{teamId}/seed` — create a `CONFIRMED`
  participation without payment (MVP admin bypass; see `spec/api.yaml:509-568`).
- `PATCH /events/v1/{id}` — phase/field-size changes (strip read-only fields).
- `POST /events/v1/{eventId}/games/generate` — round robin/Swiss.
- `PUT /events/v1/{eventId}/games/{gameNo}/result` — full result + version.
- `POST /events/v1/{eventId}/playoffs/generate` — requires `playoffFieldSize`.
- `PUT /events/v1/{eventId}/games/{gameNo}` — playoff side override (same round/seq).
- `GET /events/v1/{eventId}/bracket`, `/standings`, `/games` — assertions.

The backend has Go integration tests (`dynamo/*_test.go`, `TEST_IN_CI=true`) that create
the same table and use testcontainers. They are not directly reusable from Playwright,
but they are the source of truth for the table schema and are already run in backend CI.
For E2E, the HTTP seeding helper is the right abstraction.

### Event dates

Generation/playoff gates compare `time.Now()` against `registrationCloseTime`
(`api/games.go:263-268`, `api/playoffs.go:46-50`). Fixtures must set:

- `registrationCloseTime` in the past (e.g. 2 days ago),
- `startTime` in the past (e.g. 1 day ago),
- `endTime` in the future (e.g. +1 day).

Use `timeZone: "UTC"` in API fixtures. The UI form can use UTC and dynamic dates.

---

## 6. Frontend serving

### Build + preview (recommended)

`bun run dev` works, but preview is deterministic and avoids HMR. The production build
in this repo is fast (Vite 8/Rolldown; the spike build completed in <1 s).

Add `.env.e2e`:

```dotenv
VITE_EVENT_API_URL="http://localhost:3000"
VITE_LOGIN_API_URL="http://localhost:3001"
VITE_ASSETS_API_URL="http://localhost:3001"
VITE_ARTICLES_API_URL="http://localhost:3001"
VITE_DONATION_API_URL="http://localhost:3001"
VITE_MAILING_LIST_API_URL="http://localhost:3001"
VITE_VOTING_API_URL="http://localhost:3001"
VITE_ENABLE_NEW_EVENT_UI="true"
```

Key points:

- `VITE_ENABLE_NEW_EVENT_UI` must be `true`. The event detail page branches on it at
  `src/components/EventPageTemplate.tsx:512-535`; with the production default (`false`)
  it renders the legacy layout and never renders the new schedule/standings/bracket.
- Vite loads only `.env.[mode]`; a `--mode e2e` build does **not** load
  `.env.production`, so production URLs cannot leak in.
- Set the unused service URLs to the auth stub rather than leaving them undefined. If a
  hidden call happens, it fails fast with a 404 instead of accidentally hitting
  production or the preview origin.
- Use `localhost`, not `127.0.0.1`, because CORS allows only the former
  (`middleware@v0.5.0/cors.go:17-26`).
- `vite preview` serves SPA fallback for `/admin` and `/events/:id/event-details`
  (verified in the spike).

Commands:

```bash
bun run build:e2e    # vite build --mode e2e --outDir dist-e2e
bun run preview:e2e  # vite preview --host localhost --port 4173 --strictPort --outDir dist-e2e
```

`package.json` additions (sketch):

```json
{
  "scripts": {
    "build:e2e": "vite build --mode e2e --outDir dist-e2e",
    "preview:e2e": "vite preview --host localhost --port 4173 --strictPort --outDir dist-e2e",
    "test:e2e": "playwright test",
    "test:e2e:api": "playwright test --project=api",
    "test:e2e:ui": "playwright test --ui",
    "e2e:auth": "bun e2e/support/auth-stub.ts",
    "e2e:api": "bash scripts/e2e/run-api.sh"
  },
  "devDependencies": {
    "@playwright/test": "^1.x"
  }
}
```

### Dev server alternative

`bun run dev` uses `.env.development` (already has the right URLs and
`VITE_ENABLE_NEW_EVENT_UI=true`) and runs on `localhost:5173`, also CORS-allowed. It is
fine for local debugging but slower and less deterministic; use preview in CI.

### Third-party noise

- New Relic is disabled in production builds unless config is present
  (`src/lib/newrelic.ts`); OTel is disabled when `import.meta.env.PROD`
  (`src/lib/otel.ts`). A `vite build` has `PROD=true`, so neither runs.
- The Google OAuth provider/Sidebar login button may still load
  `accounts.google.com`. Block third-party requests in Playwright if they cause noise:
  `context.route('https://accounts.google.com/**', r => r.abort())`.

---

## 7. Proposed Playwright specs

### Shared fixtures / helpers

Suggested layout:

```
e2e/
  support/auth-stub.ts        # Bun test-only JWKS + session + /test-token
  support/api.ts              # APIRequestContext helpers + seedFinalizedEvent()
  support/fixtures.ts         # admin token, cookie, localStorage seed
  specs/event-contract.api.spec.ts
  specs/public-event-view.spec.ts
  specs/admin-golden-path.spec.ts
playwright.config.ts
.env.e2e
scripts/e2e/{build-api.sh,run-api.sh,create-table.sh}
```

`e2e/support/api.ts` should expose:

- `createEvent`, `createTeam`, `seedTeam`, `patchEvent`
- `startQualifying`, `generateSchedule`, `completeQualifying`
- `setPlayoffFieldSize`, `generatePlayoffs`, `completePlayoffs`
- `finalizeEvent`, `getBracket`, `getStandings`, `getGames`
- `seedFinalizedEvent()` returning `{ eventId, eventName, teams, championName }`

Important helper detail: `patchEvent` must build the body from the current event and
delete `id`, `version`, `signUpStats`, and `championTeamId` (OpenAPI readOnly rejection).
This is the same shape the frontend uses in `AdminScheduleConsole.tsx`
(`eventWriteBody`).

Use a per-run prefix for all names: `E2E ${Date.now()}-${random}`. This keeps local
reruns from colliding with existing teams/events and makes assertions unambiguous.

### Spec 1 — `admin-golden-path.spec.ts` (UI, browser)

Purpose: exercise the real admin UI for the whole competition lifecycle and catch
phase/schedule/playoff regressions.

Steps:

1. **Load the app once to establish the session.**
   - `page.goto('/')`
   - Wait for `getByRole('link', { name: 'Admin' })` (proves the session stub and
     `UserInfoContext` work).
   - For determinism on later hard loads, also seed localStorage via
     `page.addInitScript` (see §4) or rely on the session being cached after this load.

2. **Create the event via the UI.**
   - `page.goto('/admin#create-event')`
   - Fill by label:
     - `Event Name`
     - `Event Date` (yesterday, `YYYY-MM-DD`)
     - `Registration Close Date` (two days ago)
     - `Registration Close Time` = `00:00`
     - `Event Start Time` = `00:00`
     - `Event End Time` = `23:59`
     - `Timezone` → option `UTC`
     - `Location Name (Venue)`, `Street Address`, `City`, `State/Prov`, `Country`,
       `Zip Code`
     - `Team Price` = `50`
     - `Currency` → option `USD`
     - `Min Team Size` = `2`, `Max Team Size` = `8`
   - Intercept the create response:
     ```ts
     const responsePromise = page.waitForResponse(
       r => r.url().endsWith('/events/v1') && r.request().method() === 'POST',
     );
     await page.getByRole('button', { name: 'Submit' }).click();
     const created = await (await responsePromise).json();
     const eventId = created.id;
     ```
   - Assert the dialog `Event Creation Successful!` and click `OK`.

3. **Create four teams via the Teams tab.**
   - `page.goto('/admin#teams')`
   - For each name:
     - Fill `Team name`, `Home city`.
     - Click `Create team`.
     - Assert the team name is visible in the list.
   - Use names like `E2E <run> Alpha`, `... Bravo`, `... Charlie`, `... Delta`.

4. **Add the teams to the event.**
   - `page.goto('/admin?event=${eventId}#event-teams')`
   - Scope to the “Add a team” card:
     ```ts
     const addCard = page.locator('[data-slot="card"]', { hasText: 'Add a team' });
     await addCard.getByRole('combobox').click();
     await page.getByRole('option', { name: teamName }).click();
     await addCard.getByRole('button', { name: 'Add team' }).click();
     await expect(page.getByText('Team added to the event.')).toBeVisible();
     ```
   - Repeat for all four teams. The options list excludes already-added teams.

5. **Start qualifying and generate the schedule.**
   - `page.goto('/admin?event=${eventId}#schedule')`
   - Click `Start qualifying`.
   - Assert the status shows `Qualifying` and the `Generate` button becomes enabled.
   - Click `Generate` (round robin is the default).
   - Assert `Generated 6 games.` and the games table has rows.

6. **Enter qualifying results.**
   - Locate rows with number inputs:
     ```ts
     const rows = page.locator('tbody tr').filter({
       has: page.locator('input[type="number"]'),
     });
     ```
   - For each row:
     - Read the game number from the first cell (used for the response wait).
     - Fill the two `spinbutton`s with `7` and `5`.
     - Click `Save` in that row and wait for
       `PUT /events/v1/{eventId}/games/{gameNo}/result` with status 200.
     - Assert the row shows `Completed`.
   - This is where adding `aria-label`s would improve resilience; see §9.

7. **Set the playoff field size and generate the bracket.**
   - Fill `getByLabel('Playoff field size')` with `4`.
   - Click `Save field size`; assert `Playoff field size saved: 4 teams.`
   - Click `Generate playoff bracket`.
   - Assert `Generated 4 playoff games.` (not 3: 2 semis + final + third place).

8. **Enter playoff results until every playoff game is resolved.**
   - Repeat a few passes:
     - Re-query the rows with number inputs.
     - Skip rows containing `TBD` (unfed bracket slots) or already `Completed`.
     - Fill scores (`7` / `3`) and save, waiting for the `PUT` response.
     - After each pass, wait for the bracket refetch (e.g. no `TBD` left).
   - The third-place game also needs a result before finalization.
   - Suggested stabilization: add `data-game-no` and `data-status` to the `ScoreRow`
     `<TableRow>` and `aria-label="Home score for game N"` / `"Away score for game N"`
     to the inputs. Then the loop can select rows by `data-status="SCHEDULED"` and
     `data-phase="PLAYOFF"` deterministically.

9. **Finalize.**
   - Click `Finalize event`.
   - In the alert dialog (`getByRole('alertdialog')`), assert the title
     `Finalize event?` and click `Finalize event`.
   - Assert `Event finalized. Schedule and results are now locked.`
   - Assert the status badge shows `Finalized` and score inputs are disabled.

10. **Assert the public page.**
    - `page.goto('/events/${eventId}/event-details')`
    - Assert `Event Name`.
    - Assert `Qualifying Standings` and the four team names.
    - Assert `Playoffs`, `Champion`, and the expected champion name.
    - Assert `Final placement` and entries like `1. <champion>`, `2. <runner-up>`.
    - Assert a qualifying score appears (e.g. `7 – 5`).

Assertions use labels/roles/text, not CSS classes. The only unavoidable scoping is the
per-row score inputs; adding aria-labels removes that ambiguity.

### Spec 2 — `public-event-view.spec.ts` (UI, browser)

Purpose: verify the public event detail page renders the API-backed new UI correctly
without going through the admin flow.

Steps:

1. `const fixture = await seedFinalizedEvent(request)` via the API helper.
2. `page.goto('/events/${fixture.eventId}/event-details')`.
3. Assert:
   - event name visible,
   - `Qualifying Standings` visible,
   - all four team names visible in standings,
   - schedule scores visible,
   - `Playoffs` visible,
   - `Champion` visible and champion name visible,
   - `Final placement` visible with `1. <champion>` / `2. <runner-up>`.
4. Optionally assert `Registration has closed` (registration close is in the past).

This spec is fast and stable and directly guards the `VITE_ENABLE_NEW_EVENT_UI` branch.

### What “API contract regression spec” means

“Spec” here is a Playwright test file (`*.api.spec.ts`), not the OpenAPI specification.
The test treats the HTTP API as a black box and pins the externally visible contract
other code depends on: routes, auth requirements, status codes, error `code`/`message`
values, request/response shapes, enum values, lifecycle rules, and invariants OpenAPI
cannot express.

These tests **actually call the API over HTTP**. Playwright’s `request` fixture
(`APIRequestContext`) sends real requests to the running `event-registration` server
(locally `http://localhost:3000`) backed by DynamoDB Local. They exercise routing,
OpenAPI validation, auth middleware, handlers, domain logic, and persistence. Nothing
is mocked and they do not call Go handlers directly. The only test-only dependency is
the auth stub that mints the admin token and serves JWKS; the tests never call
production.

They are *regression* tests: they record behavior that is correct after INT-65 so a
future change that breaks it fails with a precise API-level error rather than a
confusing UI failure. They are not:

- **unit tests** — those mock repositories and call handlers directly;
- **Pact-style consumer-driven contract tests** — there are no pact files or broker;
  the test calls a real running service;
- **UI tests** — they assert HTTP behavior, not rendering.

Example shape:

```ts
test('rejects a direct PLAYOFFS transition', async ({ request }) => {
  const event = await createEvent(request);

  const res = await patchEvent(request, event.id, { status: 'PLAYOFFS' });

  expect(res.status()).toBe(400);
  expect(await res.json()).toMatchObject({
    message: 'Invalid event phase transition',
  });
});
```

### Spec 3 — `event-contract.api.spec.ts` (API only, no browser)

Purpose: catch backend contract breaks that the UI might mask or that only appear at
the HTTP boundary. Run with `--project=api`; no Chromium needed.

Test A — **phase enum and transitions**

1. Create an event via API; assert `status === "SETUP"`.
2. `PATCH` the full writable event body with `status: "QUALIFYING"`; expect 200 and
   `status === "QUALIFYING"`.
3. `PATCH` with `status: "PLAYOFFS"` directly; expect 400 with
   `Invalid event phase transition` (the only legal path to `PLAYOFFS` is a successful
   bracket commit; see `events/eventphase.go:63-73`).
4. `PATCH` with `status: "NOT_A_PHASE"`; expect 400 (OpenAPI enum validation).
5. This catches enum renaming/drift (`SETUP`/`QUALIFYING`/`PLAYOFFS`/`FINALIZED`).

Test B — **playoff field size is required**

1. Create an event, create 4 teams, seed all 4 as CONFIRMED.
2. `PATCH` to `QUALIFYING`.
3. Generate the round-robin schedule; complete all 6 games.
4. `POST /playoffs/generate` **before** setting a field size; expect **409** with
   `Playoff field size must be set before generating the bracket`
   (`api/playoffs.go:76-82`).
5. `PATCH` `playoffFieldSize: 4`; retry generation; expect 200 and 4 games; event
   status becomes `PLAYOFFS`.

Test C — **playoff side override**

1. From the generated bracket, choose a scheduled semifinal.
2. `PUT /games/{gameNo}` with the game’s `version`, the same `round`/`seq`, the same
   other side, and a replacement side from the frozen qualifying field; expect 200 and
   the new `sideA.teamId`, with `seed` equal to that team’s qualifying rank
   (`applyPlayoffSideOverride`, `api/games.go:1047-1115`).
3. Repeat with a random/non-participant UUID; expect 400 with
   `Replacement team is not in the frozen qualifying field`.
4. Attempt to change `round` or `seq`; expect 409 with
   `Playoff round and position are fixed by the bracket` (`api/games.go:959-965`).
5. This catches the escape-hatch contract without the UI.

These three tests are the highest-value regressions and can run in ~20–30 s total
without a browser.

---

## 8. Playwright config sketch

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

const FRONTEND = 'http://localhost:4173';
const API = 'http://localhost:3000';
const AUTH = 'http://localhost:3001';

export default defineConfig({
  testDir: './e2e/specs',
  fullyParallel: false,
  workers: 1,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 1 : 0,
  timeout: 90_000,
  expect: { timeout: 10_000 },
  reporter: process.env.CI
    ? [['list'], ['html', { open: 'never' }]]
    : [['list']],
  use: {
    baseURL: FRONTEND,
    trace: 'on-first-retry',
    video: 'retain-on-failure',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'api',
      testMatch: /.*\.api\.spec\.ts/,
      use: { baseURL: API },
    },
    {
      name: 'chromium',
      testIgnore: /.*\.api\.spec\.ts/,
      use: { ...devices['Desktop Chrome'] },
    },
  ],
  webServer: process.env.E2E_MANAGE_STACK
    ? [
        { command: 'bun run e2e:auth', url: `${AUTH}/health`, reuseExistingServer: !process.env.CI, timeout: 30_000 },
        { command: 'bun run e2e:api', url: `${API}/events/v1`, reuseExistingServer: !process.env.CI, timeout: 60_000 },
        { command: 'bun run preview:e2e', url: FRONTEND, reuseExistingServer: !process.env.CI, timeout: 60_000 },
      ]
    : undefined,
});
```

Notes:

- `fullyParallel: false` and `workers: 1` because all specs share one DynamoDB table and
  the admin UI lists all events. Isolation is by unique names, not by database.
- `webServer` is optional; CI may start the services in explicit steps for clearer
  logs. Local development can use `E2E_MANAGE_STACK=1`.
- The API-only project needs no browser install. Run `bunx playwright test --project=api`
  in cheap CI jobs.

---

## 9. Selector / testability recommendations (small, safe changes)

The existing UI is mostly accessible. A few additions make the golden path much less
brittle:

1. In `AdminScheduleConsole.tsx` `ScoreRow` (around lines 1562–1581), add
   `aria-label={`Home score for game ${game.gameNo}`}` and
   `aria-label={`Away score for game ${game.gameNo}`}` to the two number inputs.
2. Add `aria-label="Game status"` to the status `SelectTrigger` and
   `aria-label="Forfeit side"` to the forfeit `SelectTrigger`.
3. Add `data-game-no={game.gameNo}`, `data-phase={game.phase}`, and
   `data-status={game.status}` to the `ScoreRow` `<TableRow>`. This lets the playoff
   result loop select scheduled rows without parsing visible text.
4. Optionally add a `data-testid="games-table"` to the games table.

These are accessibility/testability improvements, not behavior changes. They replace
fragile nth-child/innerText parsing with stable attributes.

Event form and team form already have proper `<label>`/`FormLabel>` associations; use
`getByLabel`. Buttons have clear names (`Start qualifying`, `Generate`, `Save field
size`, `Generate playoff bracket`, `Finalize event`, `Add team`, `Create team`).

Card titles are `<div>`, not headings (`src/components/ui/card.tsx`), so assert card
titles with `getByText`, not `getByRole('heading')`. Dialog/AlertDialog titles are
Radix headings and can use `getByRole('heading')`.

---

## 10. CI design

### Separate workflow (recommended)

Do **not** extend `.github/workflows/ci.yml`. That workflow is fast (install, lint,
`bun test`, build) and should stay fast. E2E needs Docker, Go, the backend repo, and a
browser; it should be isolated, path-filtered, and initially non-blocking.

### `.github/workflows/e2e.yml` sketch

```yaml
name: E2E
permissions:
  contents: read

on:
  workflow_dispatch:
    inputs:
      backend_ref:
        description: Backend branch/tag to test against
        required: false
        default: main
  schedule:
    - cron: '0 6 * * *'
  pull_request:
    paths:
      - 'src/**'
      - 'e2e/**'
      - 'scripts/e2e/**'
      - 'playwright.config.ts'
      - '.env.e2e'
      - 'package.json'
      - 'bun.lock'
      - '.github/workflows/e2e.yml'

concurrency:
  group: e2e-${{ github.ref }}
  cancel-in-progress: true

jobs:
  e2e:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - uses: actions/checkout@v4

      - name: Use Bun
        uses: oven-sh/setup-bun@v1
        with:
          bun-version: 1.4.5

      - name: Cache Bun
        uses: actions/cache@v4
        with:
          path: ~/.bun/install/cache
          key: bun-${{ runner.os }}-${{ hashFiles('bun.lock') }}

      - run: bun install --frozen-lockfile

      # Cross-repo read. If the backend repo is public, the default token may
      # suffice; otherwise use a fine-grained read-only PAT.
      - name: Checkout backend
        uses: actions/checkout@v4
        with:
          repository: International-Combat-Archery-Alliance/event-registration
          ref: ${{ inputs.backend_ref || 'main' }}
          path: backend
          token: ${{ secrets.BACKEND_READ_TOKEN }}

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.27'
          cache-dependency-path: backend/go.sum

      - name: Start DynamoDB Local
        uses: rrainn/dynamodb-action@v4.0.0

      - name: Create event table
        run: ./scripts/e2e/create-table.sh

      - name: Build event API
        run: |
          mkdir -p .e2e
          CGO_ENABLED=0 go -C backend build -o "$GITHUB_WORKSPACE/.e2e/event-api" ./cmd

      - name: Build frontend (e2e mode)
        run: bun run build:e2e

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        with:
          path: ~/.cache/ms-playwright
          key: pw-${{ runner.os }}-${{ hashFiles('bun.lock') }}

      - name: Install Playwright Chromium
        run: bunx playwright install --with-deps chromium

      - name: Run Playwright
        env:
          CI: true
          E2E_MANAGE_STACK: '1' # webServer starts auth stub + API + preview
        run: bunx playwright test

      - name: Upload Playwright artifacts
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-artifacts
          path: |
            playwright-report/
            test-results/
          retention-days: 7
```

This sketch assumes the Phase 0 `DYNAMO_ENDPOINT` change. Without it, replace the
“Run Playwright” step with the Docker-network fallback from §3 (and expose the auth stub
at `host.docker.internal`). The `E2E_MANAGE_STACK=1` setting makes Playwright’s
`webServer` own the auth stub, API, and preview processes, so no background process has
to survive between GitHub Actions steps; DynamoDB is the only service started outside
Playwright.

### Path filters vs cross-repo changes

A frontend workflow cannot see backend PR changes. Two complementary triggers:

- **Nightly** run against backend `main` (the sketch above).
- **Manual `workflow_dispatch`** with `backend_ref` for the active backend branch
  (e.g. the INT-65 backend branch / PR #157).
- Later, add a `repository_dispatch` from the backend deploy/main workflow to trigger
  the frontend E2E run. Do not rely on path filters for cross-repo contract changes.

### Gating policy

- Start with **manual + nightly**, non-blocking.
- Once the INT-65 backend PR (#157) is merged and the suite has ~2 weeks of green
  nightlies, enable the `pull_request` path filter as a **required** check.
- Keep the API-only project (`--project=api`) as a cheaper required check earlier if
  desired; it needs no browser and runs in seconds.

### Expected runtime

| Step | Cold | Warm cache |
| --- | --- | --- |
| `bun install` | 20–30 s | 5–10 s |
| Backend checkout + `go build` | 60–120 s | 20–40 s |
| DynamoDB action + table | 10–20 s | 10 s |
| Auth stub + event API start | 5–10 s | 5 s |
| Frontend `build:e2e` | 5–10 s | 5 s |
| Playwright browser install | 30–60 s | 5 s (cache) |
| Tests (API + UI) | 60–120 s | 60–120 s |
| **Total** | **~4–6 min** | **~2.5–3.5 min** |

Compare with a SAM-based job: image build + `sam local` warm containers typically add
several minutes and more flakiness.

### Artifacts

- `playwright-report/` (HTML)
- `test-results/` (trace, video, screenshots)
- Upload only on failure, 7-day retention.
- Configure `trace: 'on-first-retry'`, `video: 'retain-on-failure'`,
  `screenshot: 'only-on-failure'`.

---

## 11. Trade-offs

| Decision | Pros | Cons | Recommendation |
| --- | --- | --- | --- |
| Auth stub vs real login | Deterministic, no Google/captcha/email mocks, no ephemeral key problem, no prod changes | Does not cover real Google login or JWKS rotation | Use stub for event E2E; test login separately if needed |
| Plain Go binary vs SAM | Fast, simple, cacheable, easy logs | Does not exercise API Gateway/Lambda adapter | Use plain binary; optional SAM smoke job later |
| DynamoDB action vs testcontainers | Simple in CI, mirrors backend CI | Less programmatic control in Node | Use action/CLI; reuse backend schema |
| Full UI golden path vs API-only | Real user flow, catches UI/contract drift | Slower, more brittle | Keep one long UI test; put contract assertions in API spec |
| Separate workflow vs `ci.yml` | Keeps fast CI fast; path filters; separate artifacts | Another workflow to maintain | Separate `e2e.yml` |
| Run on every PR vs nightly | Early signal | Cost/flake blocks PRs | Nightly/manual first, then path-filtered PRs |
| Seed via admin UI vs API | Highest fidelity | Slower, more selectors | UI for event lifecycle; API for public-view fixture |

### When "don't do this yet" is the right call

If the team cannot own flake triage and a 3–5 minute CI job, stop after the API contract
spec. The Go unit/integration tests already cover phase transitions, field-size
requirements, and playoff advancement (`api/eventphase_test.go`, `api/playoffs_test.go`,
`events/eventphase_test.go`). The incremental value of the UI golden path is real but
not free; it should be adopted only with an owner.

Given the current work (INT-65 phase/revision/snapshot write model), the **API contract spec is
worth doing now** even if the UI spec waits.

---

## 12. Phased implementation order

### Phase 0 — enablers (small PRs, can be separate)

1. Backend: add `DYNAMO_ENDPOINT` support in `cmd/clients.go` local mode (one line,
   default preserves current behavior). Optional but recommended.
2. Frontend: add aria-labels / data attributes to `ScoreRow` in
   `AdminScheduleConsole.tsx` (accessibility + deterministic tests).
3. Frontend: add `.env.e2e`, `build:e2e`, `preview:e2e` scripts, and
   `@playwright/test` dev dependency.

### Phase 1 — API contract suite (cheap, no browser)

1. Add `playwright.config.ts`, `e2e/support/api.ts`, `e2e/support/auth-stub.ts`.
2. Add `e2e/specs/event-contract.api.spec.ts` (phase enum, field size, side override).
3. Add `scripts/e2e/{create-table.sh,run-api.sh}`. Playwright’s `webServer` handles the
   auth stub, API, and preview lifecycle; DynamoDB is started by Docker/CI.
4. Run locally against the `event-registration` INT-65 branch / PR #157.
5. Add a CI job (manual/nightly) running `playwright test --project=api`; no browser
   install. This can become a required check early.

### Phase 2 — public event view

1. Add `seedFinalizedEvent()` helper.
2. Add `e2e/specs/public-event-view.spec.ts`.
3. Add Chromium install and run the `chromium` project in the nightly/manual job.
4. Assert schedule, standings, bracket, champion, final placement.

### Phase 3 — admin golden path

1. Add `e2e/specs/admin-golden-path.spec.ts`.
2. Use the UI for event creation, teams, qualifying, results, playoffs, finalize.
3. Add the localStorage session seed or the `/` → Admin link flow.
4. Stabilize the playoff result loop using the new `data-*` attributes.
5. Run nightly for 1–2 weeks; collect traces and flake rate.

### Phase 4 — PR gating

1. Enable the `pull_request` path filter on `e2e.yml`.
2. Make the API contract project required; keep the UI project required only after it
   is stable.
3. Add a `repository_dispatch` or nightly cross-repo trigger so backend contract
   changes are covered without relying on frontend path filters.

### Phase 5 — optional

- SAM smoke job for API Gateway/base-path fidelity.
- A real login-service test with a local-only Google validator fake (only if login
  coverage becomes a priority; keep it fail-closed and separate from production).
- Visual snapshots (not recommended yet; high maintenance).

---

## 13. Risks and maintenance

| Risk | Mitigation |
| --- | --- |
| Radix Select portals / timing | Use `getByRole('option', ...)` and `expect` auto-wait; avoid fixed sleeps |
| Games table row ambiguity | Add `data-game-no`/`data-status`/aria-labels; scope to `tbody tr` with inputs |
| Event/team name collisions on local reruns | Unique per-run prefix; ephemeral DynamoDB in CI |
| Admin `/admin` hard-load redirect | Seed `localStorage` or load `/` first and wait for the Admin link |
| Token expiry | 1-hour token; suite < 5 min; stub mints per run |
| JWKS stub restart / key rotation | Keep the stub alive for the whole run; API lazy-refetches on unknown kid |
| Backend contract drift in another repo | API contract spec + nightly/cross-repo trigger |
| Date-dependent gates | Fixtures use past registration close and start; dynamic dates in UI test |
| UI copy/label changes | Prefer roles/labels; keep the golden path to one test; use `test.step` |
| Service startup races | `webServer`/health-check polling with explicit timeouts |
| CI cost | API-only project for most PRs; UI project nightly/path-filtered |
| Local data accumulation | DynamoDB Local is `-inMemory`; restart the container to reset |

---

## 14. Appendix — exact file references used

Auth / API:

- `event-registration/cmd/config.go:121-131` — local app config, JWKS URL.
- `event-registration/cmd/config.go:183-190` — `LOGIN_JWKS_URL` override.
- `event-registration/cmd/config.go:210-212` — `AWS_SAM_LOCAL` local switch.
- `event-registration/cmd/main.go:149-152` — `token.NewKeyCache` + startup fetch.
- `event-registration/cmd/clients.go:29-47` — local DynamoDB, hard-coded
  `http://dynamodb:8000` at line 44.
- `event-registration/api/openapivalidate.go:22` — `ICAA_ACCESS_TOKEN` cookie.
- `event-registration/api/openapivalidate.go:59-88` — cookie/bearer auth and
  admin scope.
- `event-registration/api/api.go:85-121` — plain HTTP server, CORS, middleware.
- `middleware@v0.5.0/cors.go:17-26` — allowed local origins
  `http://localhost:4173`, `http://localhost:5173`.
- `auth@v0.5.0/token/user_validator.go:29-60` — RS256/user-* kid/access-token rules.
- `auth@v0.5.0/token/keycache.go:99-124` — `WithLocalMode` / `WithDevKeys` (the
  alternative, not used).
- `login/cmd/config.go:120-138` — ephemeral local signing keys.
- `login/cmd/jwks.go:15-35` — static JWKS derived from those keys.

Frontend:

- `src/lib/apiClient.ts:27-63,105-107` — auth fetch, refresh, `credentials: include`.
- `src/context/eventQueryClientContext.tsx:5-8` — `VITE_EVENT_API_URL` /
  `VITE_LOGIN_API_URL`.
- `src/context/loginQueryClientContext.tsx:5-8` — login base URL.
- `src/context/userInfoContext.tsx:47-115` — localStorage keys, session fetch,
  `isSuccess`.
- `src/components/auth/AdminOnlyRoute.tsx:16-23` and
  `src/components/auth/ProtectedRoute.tsx:14` — immediate redirect while loading.
- `src/components/EventPageTemplate.tsx:512-535` — `VITE_ENABLE_NEW_EVENT_UI` branch.
- `src/components/AdminEventForm.tsx` — form labels and submit button (line ~1090).
- `src/components/AdminScheduleConsole.tsx:431-450` — start qualifying;
  `:452-486` — generate; `:490-535` — field size; `:537-580` — generate playoffs;
  `:382-425` — finalize; `:1415-1660` — ScoreRow; `:1664-1810` — GameEditorDialog.
- `src/components/AdminTeamsManager.tsx:203-283` — create team.
- `src/components/AdminEventTeams.tsx:136-167` — add/seed team.
- `.env.development:1-12`, `.env.production:1-14` — API URLs and new-UI flag.
- `src/App.tsx` — `/admin`, `/events/:eventId/event-details` routes.

CI:

- `icaa.world/.github/workflows/ci.yml` — fast frontend CI.
- `event-registration/.github/workflows/go.yml` — Go tests with
  `TEST_IN_CI=true` and `rrainn/dynamodb-action@v4.0.0`.
- `event-registration/.github/workflows/deploy.yml` — deploy (not relevant to
  E2E except as a cross-repo trigger candidate).
- `event-registration/dynamo/db_test.go:25-180` — testcontainers / CI table
  schema reference.
- `icaa.world/docker-compose.yml` — DynamoDB Local + table creation services.


---

## 15. Implementation progress

Tick these as the suite lands; this is the RFC's source of truth for what is built.

### Checklist — Phase 0 (enablers)

- [ ] `event-registration`: `DYNAMO_ENDPOINT` local override in `cmd/clients.go` (or accept the Docker-network fallback)
- [ ] `icaa.world`: aria-labels + `data-*` attributes on `ScoreRow` in `AdminScheduleConsole.tsx`
- [ ] `icaa.world`: `.env.e2e`, `build:e2e`, `preview:e2e`, `@playwright/test` dev dependency

### Checklist — Phase 1 (API contract suite, no browser)

- [ ] `e2e/support/auth-stub.ts` (JWKS + session + `/test-token`, CORS)
- [ ] `e2e/support/api.ts` (`seedFinalizedEvent`, phase/field-size/side-override helpers)
- [ ] `e2e/specs/event-contract.api.spec.ts`
- [ ] `scripts/e2e/create-table.sh`, `scripts/e2e/run-api.sh`
- [ ] CI manual/nightly job running `playwright test --project=api`

### Checklist — Phase 2 (public event view)

- [ ] `e2e/specs/public-event-view.spec.ts`
- [ ] Chromium install + `chromium` project in CI
- [ ] Assert schedule, standings, bracket, champion, final placement

### Checklist — Phase 3 (admin golden path)

- [ ] `e2e/specs/admin-golden-path.spec.ts`
- [ ] Session bootstrap (localStorage seed or `/` → Admin link)
- [ ] Playoff result loop stabilized with `data-*` attributes
- [ ] Nightly run for 1–2 weeks; collect flake rate/traces

### Checklist — Phase 4 (PR gating)

- [ ] `pull_request` path filter on `.github/workflows/e2e.yml`
- [ ] API contract project required; UI project required after stability
- [ ] `repository_dispatch`/nightly cross-repo trigger against backend `main`

### Checklist — docs

- [ ] Update [../docs/infrastructure.md](../docs/infrastructure.md) CI section when the suite is in place
- [ ] Add the suite to the frontend README/AGENTS commands if it becomes a required check
