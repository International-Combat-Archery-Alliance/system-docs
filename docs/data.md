# Data

Most state lives in DynamoDB, one table per service, all in `us-east-1`. A couple of services keep their data in external systems (Stripe for donations, S3 for files). There is no SQL database and no shared microservice-to-microservice data store.

## DynamoDB conventions across services

- **Single-table design** with composite keys:
  - `PK` / `SK` (both strings) for the primary access pattern.
  - `GSI1PK` / `GSI1SK` (projection ALL) for time-ordered listings (nearly everything sorts newest-first), plus the circuit access patterns: `GSI1PK=CIRCUIT` (circuit list) and `GSI1PK=TEAM#<teamId>` (team-scoped contribution rows).
  - `GSI2PK` / `GSI2SK` (sparse) for the circuit member-event list: `GSI2PK=CIRCUIT#<circuitId>`, `GSI2SK=EVENT#<startTime>#<eventId>`. Only `EVENT` masters that belong to a circuit carry GSI2 keys.
- **Item discrimination** by attributes (e.g. `Type`, `status`, `Status`) rather than separate tables.
- **Optimistic locking**: metadata items carry a `Version`; conditional writes / `TransactWriteItems` enforce it (`409 VersionConflict` on mismatch).
- **TTL** for short-lived data (pending uploads, refresh tokens, idempotency records) so DynamoDB does the cleanup.
- **Transactions** (`TransactWriteItems`) are used where a request must atomically write several related items or keep folder/event stat counters consistent.
- Pagination is cursor-based (`ExclusiveStartKey` → base64 cursor in responses).

## Tables

### `articles-api` — created by SAM (articles-api)
| Item type | Keys | Notes |
|---|---|---|
| `ARTICLE` (draft/published) | `PK=ARTICLE#<slug>`, `SK=ARTICLE#<slug>` | `GSI1PK=ARTICLE`, `GSI1SK=STATUS#<p>#<status>#UPDATED_AT#…` for status-filtered, time-ordered listing. `Version` lock. `Content` = Editor.js blocks as JSON string. |

### `assets-api` — created by SAM (assets-api), TTL enabled
| Item type | Keys | Notes |
|---|---|---|
| `FILE` / `FOLDER` | `PK=PATH#<parent>`, `SK=NAME#<name>` | Root folder is a known `PATH#/`/`NAME#/` UUID. Folders hold `ContentCount`, bumped in the same transaction as child create/delete. `Version` lock. Pending uploads get a 1 h TTL until confirmed. |

### `event-registration` — created by SAM (event-registration), PITR + deletion protection
| Item type | Keys | Notes |
|---|---|---|
| `EVENT` | `PK=EVENT#<id>`, `SK=EVENT#<id>` | `GSI1PK=EVENT`, `GSI1SK=EVENT#<StartTime>#<id>` (list by start time). `CircuitID` (nil = not in a circuit) and optional `CircuitPointsOverride` (placement→points map); when `CircuitID` is set, `GSI2PK=CIRCUIT#<CircuitID>`, `GSI2SK=EVENT#<StartTime>#<id>` lists the circuit's member events in start-date order. Stores prices, team size range, TZ, rules/image refs, sign-up stats, `MailingListGroupID`. |
| `REGISTRATION` | `PK=EVENT#<eventId>`, `SK=REGISTRATION#<email>` | `Type` `BY_INDIVIDUAL`/`BY_TEAM` (team keyed by captain email), `Paid` flag, `Version`. |
| `REGISTRATION_INTENT` | `PK=EVENT#<eventId>`, `SK=REG_INTENT#<email>` | Links pending Stripe session; 30-min expiry. Registration + intent + event-stats update are written in **one transaction**; paying or expiry deletes the intent. |
| `CIRCUIT` (master) | `PK=CIRCUIT#<id>`, `SK=CIRCUIT#<id>` | `GSI1PK=CIRCUIT`, `GSI1SK=CIRCUIT#<startDate>#<id>` (circuit list by start date). `name`, `description`, `startDate`, `endDate`, `status` (`PLANNED`/`ACTIVE`/`COMPLETED`), `DefaultPoints` (placement→points map with string keys), `Version`. |
| `CIRCUIT` (contribution) | `PK=CIRCUIT#<id>`, `SK=EVENT#<eventId>#TEAM#<teamId>` | `GSI1PK=TEAM#<teamId>`, `GSI1SK=CIRCUIT#<id>#EVENT#<eventId>` (team-scoped look-back). `frozenTeamName`, `Placement` (nil for DNS/unplaced), `Points`, `PointsSource` (`DEFAULT`/`OVERRIDE`). Written in the event finalize transaction; standings sum these on read. |

The circuit partition (`PK=CIRCUIT#<id>`) holds the master and its contributions, so the standings
read is one strongly-consistent `Query` over that partition. The convention is now **EVENT masters,
TEAM masters, and CIRCUIT masters + contribution `TEAM#` rows** on GSI1; participation, game,
roster-membership, and team-history rows still carry none, and the adapter test proves they cannot
leak into the events or teams listings. GSI2 carries circuit-associated `EVENT` items only
(`GSI2PK=CIRCUIT#<id>`), so the circuit member-event list is one sparse-index `Query` in start-date
order. GSI2 is greenfield; there is no backfill.

The tournament write model — event phases, one event version, revision-staged qualifying schedules,
bracket seed snapshots, and final standings snapshots — is described in
[ADR-0010](../adr/0010-tournament-write-model.md). Game rows keep their own `Version`; `LastGameNo`
remains the monotonic public game-number allocator.

### `login-api` — created by SAM (login), TTL enabled
| Item type | Keys | Notes |
|---|---|---|
| `REFRESH_TOKEN` | `PK=REFRESH_TOKEN#<id>`, `SK=REFRESH_TOKEN#<id>` | Stores `userEmail`, `picture`, `roles`, `expiresAt` (30 d), `ttl`. Deleted on rotation/logout. |
| `CLIENT#` | `PK=CLIENT#<clientId>`, `SK=CLIENT#<clientId>` | Machine-client record: bcrypt `secretRounds[]`, `audiences` (audience → exact scopes), `active`. `GSI1PK=M2M_CLIENTS`, `GSI1SK=CLIENT#<id>` backs the admin list. Managed via the admin API (INT-42); secrets never stored in plaintext. |
| `RATE#` | `PK=RATE#<clientId>`, `SK=RATE#<clientId>` | m2m exchange fixed-window counter (`windowCount`, `windowEnd`, `ttl`). |

### `voting-api` — created by SAM (voting-api), TTL enabled
| Item type | Keys | Notes |
|---|---|---|
| `POLL` | `PK=POLL#<id>`, `SK=#METADATA` | `GSI1PK=POLL`, `GSI1SK=POLL#<StartTime>#<id>`. Groups/options embedded; `Version`. |
| `RESULTS` | `PK=POLL#<id>`, `SK=RESULTS` | `{TotalVotes, Counts{optionId: int}}` — created atomically with the poll; incremented per vote with retries. |
| `VOTE_RECORD` | `PK=POLL#<id>`, `SK=IDEMPOTENCY#<key>` | Ballot replay guard, TTL 24 h. Checked **before** captcha so retries are cheap. |

## S3 — `assets.icaa.world`

- Public-read bucket with CORS for `https://icaa.world` and `https://*.icaa.world`.
- Object keys are flat: `<uuid>.<ext>` (no folders); the folder hierarchy lives only in DynamoDB.
- Writes are browser-direct via **presigned POST** (from `POST /assets/v1/upload-url`); the API confirms via `HeadObject`.
- CDN base URL for the API is `ASSETS_CDN_BASE_URL` (server-side env var in `assets-api`, default `https://assets.icaa.world`). The API returns full CDN URLs on asset objects, and all `<img>`/PDF URLs on the site point there.

## Stripe as a store

- **Donations** have no local record — money, metadata, and aggregate queries all live in Stripe (PaymentIntent metadata `item_type=donation` makes them searchable for the admin dashboard).
- **Registrations** are multi-writer: the source of truth for "paid" is the DynamoDB `REGISTRATION` row, updated from the verified webhook — but the payment itself is a Stripe Checkout session (`PaymentSessionId` stored on the intent).

## SSM Parameter Store (secrets/config, per service)

| Parameter | Used by |
|---|---|
| `/userJwtSigningKeys` | login (user-token RS256 signing, `user-*` kids, login-only IAM) |
| `/machineJwtSigningKeys` | login (machine-token RS256 signing, `machine-*` kids, login-only IAM) |
| `/jwtSigningKeys` | retired — the pre-RS256 symmetric secret, tombstoned after cutover ([ADR-0007](../adr/0007-user-jwts-rs256.md)) |
| `/adminEmails` | login (role assignment) |
| `/m2m/<clientId>/secret` | caller services (machine secret, read at startup; written manually by the operator — INT-42) |
| `/newrelic-license-key` | all services (OTLP export) |
| `/stripeSecretKey`, `/stripeEndpointSecret` | donation-api, event-registration |
| `/cfTurnstileSecretKey` | event-registration, mailing-list-api, voting-api |
| `/mailerLiteApiKey` | mailing-list-api, event-registration |
| `/mailerSendApiKey` | event-registration |