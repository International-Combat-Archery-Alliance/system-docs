# ICAA team circuits: current-state implementation plan

> **Superseded (2026-12-13, INT-77).** This investigation predates the approved circuits MVP scope.
> Its proposed architecture — a separate recompute/publish run pipeline, explicit team entries with
> `joinedAt`, and a minimum-field rule — was **not adopted**. [RFC-0004](0004-circuits.md) is the
> design authority: standings-only, contribution rows written in the event finalize transaction,
> implicit entrants, aggregation on read. Kept as context for the pre-approval investigation.

**Orchestrator:** `ses_da1d3c164ffemCIoOO4P3zC7se`  
**Mode:** investigation and planning only; no implementation or issue mutations  
**Date:** 2026-12-09  

## 1. Executive recommendation

Build a **standings-first, team-only circuit MVP** in `event-registration`, then add admin and public UI in `icaa.world`.

The recommended first slice contains:

- circuit master data, member events, and explicit team entries;
- configurable placement points with a deterministic field-size rule;
- frozen, auditable per-team/per-event contribution rows;
- an admin-triggered, idempotent **circuit recompute** and an explicit **publish** action;
- public circuit list/detail/standings/contribution views;
- generated SDK, Go/API tests, and Playwright API/UI coverage.

Do **not** put circuit writes into the existing event-finalize transaction. Current finalize is an atomic two-item `EVENT + FINAL_STANDINGS` commit, not the older RFC stamping pipeline. Circuits should consume the frozen `FINAL_STANDINGS` record through a separate projection/recompute. A run-scoped projection with an atomic published-run pointer avoids exposing half-written standings after a failure.

Do **not** make INT-61 or Boston INT-53 a prerequisite for greenfield circuits. INT-61 still owns event recompute/unfinalize and history-stamping work; INT-53 still owns Boston reconstruction and identity/history wiring. Only a historical circuit that actually uses incomplete Boston data inherits that dependency.

Do **not** include qualification mutations, roster-eligibility enforcement, player/individual circuits, transfers, splits/merges, or wildcard automation in the first slice. Roster-free scoring and standings-only delivery are recommendations that need explicit product approval because they narrow RFC-0004.

### Recommended MVP rule packet — proposed, not user-approved

- Points by frozen official placement: `1:100, 2:80, 3:65, 4:55, 5:45, 6:35, 7:25, 8:15`; later placements and DNS/unplaced entries earn zero.
- Use `MIN_FIELD=5`, not an undefined scaling formula: fewer than five non-DNS entries in the frozen event record means zero points for that event. Keep the reason visible in the contribution audit.
- Equal placement integers receive equal points, although the current placement builder normally produces a total order.
- `dropLowest=0`; nonzero drop-lowest is deferred.
- A team earns from member events whose event-start value recorded on the circuit membership is on/after its circuit `joinedAt`. Membership captures that value from EVENT when added or explicitly refreshed, so later event-metadata edits cannot silently alter scoring. Admins may set `joinedAt` explicitly for a curated historical entry.
- Standings order: total points descending, best placement ascending, counted events descending, normalized team name ascending, then team ID for deterministic output.
- No main-event scoring or qualification settings in the MVP schema.

If the league prefers flat scoring regardless of field size, `MIN_FIELD` can be replaced with `NONE`; `SCALE` should not be implemented until a formula exists.

## 2. Verification baseline and limits

### Authoritative source revisions

| Repository | Authority inspected | SHA |
|---|---|---|
| `system-docs` | local `main`, exactly matching fetched `origin/main` | `c3e639398e2e91ee6f76b1e9cedda4d133e0f31a` |
| `event-registration` | fresh detached worktree at fetched `origin/main` | `c8ee860f44289d5919c731ef1c093b06a1329c7a` |
| `icaa.world` | fresh detached worktree at fetched `origin/main` | `a97e64d3c8af24bc4367110c52dda53c72ed5aa5` |
| `infra` | fresh detached worktree at fetched `origin/main`; supporting table-schema evidence only | `a834476c861d5e1ca9dd1fb20fe5898d5f9fc491` |

The stale `event-registration` checkout and non-main `icaa.world` checkout were not used as implementation baselines. Analysis worktrees are under `/tmp/opencode/circuit-event-registration`, `/tmp/opencode/circuit-icaa-world`, and `/tmp/opencode/circuit-infra`; all remained clean.

### Deployed contract verification

Fetched `https://api.icaa.world/events/openapi.json` and compared it semantically with `event-registration/spec/api.yaml` at `c8ee860f…`:

- both expose 22 paths;
- neither exposes circuit paths;
- current `EventStatus`, `Participation`, `PlayoffPlacement`, `Standing`, team, game, and finalize-via-PATCH contracts are present;
- the six differences were non-shape metadata/serialization differences: source server declarations are removed at runtime, explicit optional `required: false` values are omitted during JSON serialization, and two example/description fields differ. There was no competing operation or relevant schema-shape contract.

The deployed OpenAPI contract is therefore usable as the frontend generation authority after circuit endpoints are deployed.

### Verification not performed

This was static/read-only investigation plus HTTPS GETs and Linear reads. I did **not** run Go tests, frontend builds, Playwright, AWS calls, deployed writes, or production data queries. Consequently:

- production DynamoDB contents, historical snapshot completeness, IAM drift, transaction timing, and actual runtime latency are **UNKNOWN/RUNTIME-VALIDATION-NEEDED**;
- Playwright files and commands are verified present, but this investigation did not execute them;
- proposed scoring, storage, API, and UI shapes below are design recommendations, not existing behavior or user authorization.

## 3. Current-state findings

### 3.1 Actual DynamoDB items and write paths

All competitive data is co-located in the `event-registration` table. The table and local E2E table have `PK/SK` plus one `GSI1` on `GSI1PK/GSI1SK` (`infra/main.tf:1-43`; `icaa.world/scripts/e2e/lib.ts:305-347`). No new table or GSI is required for the recommended design.

| Current item | Actual keys and relevant fields | Current write/read significance |
|---|---|---|
| Event master | `PK=SK=EVENT#<eventID>`; `GSI1PK=EVENT`; `GSI1SK=EVENT#<startTime>#<eventID>`; fields include `Version`, `Phase`, `ActiveQualifyingRevision`, optional `PendingQualifyingWrite`, `LastGameNo`, champion/field-size/tiebreakers. `dynamo/events.go:26-62,90-139` | One event version guards competitive writes. Finalized competitive writes stop, but later body-only metadata updates can still bump `Version`. |
| Frozen final standings | `PK=EVENT#<eventID>`, `SK=FINAL_STANDINGS`, no GSI; `EventID` and `Entries[]`. Each entry has `TeamID`, frozen `TeamName`, optional `Placement`, `QualifyingRank`, stats, and `DNS`. `dynamo/finalstandings.go:19-67`; `games/finalstandings.go:10-36` | This is the correct circuit placement source. It has **no snapshot version, event version, roster snapshot, or roster size**. |
| Bracket snapshot | `PK=EVENT#<eventID>`, `SK=BRACKET_SNAPSHOT`; frozen qualifying rows and seeds. `dynamo/bracket.go:19-48` | Used to derive placement before finalization. It is not the official final placement source after finalization. |
| Participation | `PK=EVENT#<eventID>`, `SK=TEAM#<teamID>`; `Status`, `RosterSnapshot`, `RosterSizeAtEvent`, `Version`. `dynamo/participation.go:21-30,54-85` | Admin seed writes an empty snapshot and size zero. Domain validation requires size to equal snapshot length (`teams/participation.go:31-50`). |
| Team-history adjacency | `PK=TEAM#<teamID>`, `SK=EVENT#<eventID>`; `EventName/EventDate`, status, optional `Result`, version. `dynamo/participation.go:32-68` | Written with `Result=nil` at participation seed. There is no final result-stamping path or history read port. Do not use it as a circuit results source. |
| Team master | `PK=SK=TEAM#<teamID>`; `GSI1PK=TEAM`; `GSI1SK=NAME#<normalized>#<teamID>`; name/home city/colors/status/captain/version. `dynamo/teams.go:23-38,52-83` | Circuit team entries should reference this stable UUID, not match names. Team-name reservation is a separate two-item create/update concern. |

Other verified write behavior:

- `SeedParticipation` is a three-action transaction: conditional participation Put, conditional history Put, and conditional event Update. Remove is also three actions (`dynamo/participation.go:151-235,334-410`). There is no idempotency key.
- `CreateTeam` is a two-Put transaction for master plus name reservation (`dynamo/teams.go:111-175`).
- Existing game schedule writes explicitly chunk at 99 game actions plus one event `ConditionCheck`, demonstrating awareness of DynamoDB's 100-action transaction cap (`dynamo/games.go:420-444,507`).
- Only EVENT and TEAM masters currently carry GSI attributes (`dynamo/teams.go:20-22`; `dynamo/participation.go:19-20`). Adding `CIRCUIT` as another value on the existing GSI requires updating that convention and docs, but not adding infrastructure.

### 3.2 Event phases, finalization, and official placement

The actual phase graph is `SETUP → QUALIFYING → PLAYOFFS → FINALIZED`, with `QUALIFYING → FINALIZED` also allowed and no exit from `FINALIZED` (`events/eventphase.go:11-16,45-80`). Entering PLAYOFFS requires bracket commit. Public API calls this field `status` and exposes the same four enum values.

Finalization is a PATCH of the event to `FINALIZED`, not a dedicated finalize endpoint (`events/events.go:172-338`; `spec/api.yaml:105-209`). It:

1. reads games and participations consistently;
2. refuses zero/unresolved games and validates competitive names;
3. requires a bracket snapshot when finalizing from PLAYOFFS;
4. builds the official final record with `games.BuildFinalStandings`;
5. conditionally commits the next event version and the frozen record.

`dynamo.FinalizeEvent` performs exactly two transaction actions (`dynamo/finalstandings.go:135-198`):

- Put EVENT conditioned on expected version and phase;
- Put FINAL_STANDINGS conditioned on `attribute_not_exists(PK)`.

Thus the frozen record cannot be overwritten through this path. Retry is not a general idempotent finalize operation; after success, the old expected phase/version no longer applies.

Official public standings and bracket placement read only `FINAL_STANDINGS` after finalization (`api/games.go:87-153`; `api/playoffs.go:226-255`). A missing record returns an error; there is no live recomputation fallback. `BuildFinalStandings` gives every non-DNS participant a placement and leaves DNS/unplaced placement nil. With no bracket, placement is qualifying rank; with a bracket, it is bracket-adjusted placement from frozen qualifying ranks (`games/finalstandings.go:38-80` and subsequent placement logic). Circuit playoff-depth points therefore need only the frozen placement integer, not a second bracket algorithm.

Two important nuances:

- “FINALIZED locks every competitive write” does **not** mean all event metadata is immutable. A body-only update after FINALIZED can bump the event version while leaving the final record unchanged. Circuit provenance must not treat current event `Version` as the final-snapshot identity.
- Direct creation of an already-FINALIZED event is a backfill path that writes an **empty** final record (`dynamo/events.go:320-384`; `events/eventphase.go:29-34`). Such an event is not ready for circuit scoring.

### 3.3 Missing recompute/history/circuit seams

Verified absent in current code and deployed spec:

- event `/recompute` and `/unfinalize` endpoints or domain transitions;
- circuit domain types, `CIRCUIT#` items, contribution rows, API operations, SDK types, and generic circuit UI;
- final team-history result stamping and player-history read methods;
- a roster-adjustment endpoint or meaningful current roster snapshots;
- automatic event-to-circuit notifications or async projection infrastructure.

The useful existing seam is `games.FinalStandings` plus `dynamo.GetFinalStandings`, not `BuildFinalStandings` replay and not `TeamHistory.Result`. A new circuit service should read the persisted official record. This avoids coupling circuit availability to event games, bracket regeneration, or an expanding finalize transaction.

### 3.4 Frontend, SDK, and Playwright seams

Current public event schedule, standings, and playoffs are cards on `/events/:eventId/event-details`, not separate routes (`icaa.world/src/App.tsx:212-232`). Reusable patterns are:

- `EventStandingsCard.tsx:63-180` for standings presentation;
- `useEvent.ts:73-97,195-226,294-313` for generated queries and cache invalidation;
- `Admin.tsx:82-157,264-334` for tab groups, URL-selected records, and admin panels;
- `AdminEventTeams.tsx` and `AdminTeamsManager.tsx` for membership/team management;
- `AdminScheduleConsole.tsx` for version-checked mutations and finalize UX.

There are no `/circuits` routes or dynamic circuit components. The only circuit UI is a hardcoded special event ID and legacy standings/schedule images in `EventPageTemplate.tsx:507-518,710-718,848-856`.

Generated event SDK files live under `src/api/events/`; `scripts/codegen.mjs:7-32` fetches `https://api.icaa.world/events/openapi.json` and cleans/regenerates TypeScript, SDK, and TanStack Query outputs. Generated files must not be hand-edited. Because generation is production-spec-based, backend deployment precedes frontend SDK generation.

Playwright has local API and Chromium projects, one worker, real local Go backends, DynamoDB Local, and a test auth stub (`playwright.config.ts:20-87`). Event seed/finalize helpers are in `e2e/support/event-client.ts:552-616`; admin fixtures are in `fixtures.ts` and `event-fixtures.ts`. Circuit tests can extend these without a new harness.

Two delivery caveats:

- frontend CI currently runs install, lint, unit test, and build only (`.github/workflows/ci.yml:12-22`); it does not run `test:ts` or Playwright;
- `e2e/README.md:158-180` still says an INT-65 feature branch is required, which is stale now that the authoritative backend main contains INT-65.

### 3.5 Linear/GitHub inventory

No circuit implementation epic, project, issue, or directly linked PR exists. Relevant current states:

- **INT-44, In Progress:** still describes the superseded `OPENED → IN_PROGRESS → FINALIZED` lifecycle; do not use its old status model.
- **INT-52, INT-62, INT-65, INT-66, INT-67, INT-68:** Done. INT-68 delivered the frozen final snapshot through PR #157.
- **INT-61, Backlog:** its “no finalize exists” premise is stale. Remaining scope is recompute/unfinalize, history/result stamping, generation/completion semantics, and the old circuit-stamping assumption.
- **INT-53, Backlog:** Boston result reconstruction, team-name-to-UUID mapping, verification, and history wiring. No linked active implementation.
- **INT-41, Backlog:** includes resolved D26 context that free agents earn no circuit points in v1.

A future authorized circuit epic should separate domain/CRUD, projection/recompute, public/admin UI, qualification, and historical import. INT-61 should be reshaped rather than treated as a finalize-from-scratch dependency. No Linear changes were made.

## 4. Docs-versus-code matrix

| Topic / design assumption | Actual code/spec evidence | Status | Planning consequence |
|---|---|---|---|
| Competition domain stays in `event-registration` | Existing `events`, `teams`, `games`, `dynamo`, and API implementations | **VERIFIED CURRENT** | Add a `circuits` package and Dynamo/API adapters in the same service. |
| INT-65 phase/revision write model | `events/eventphase.go`; event `ActiveQualifyingRevision` and pending write fields; deployed enum | **VERIFIED CURRENT** | Build on current main, not INT-44's old lifecycle. |
| Finalize is lock plus one large stamping transaction | Current finalize is exactly EVENT + FINAL_STANDINGS Puts (`dynamo/finalstandings.go:140-198`) | **STALE/CONTRADICTED** | Do not add per-team/per-circuit fan-out to finalize. |
| Bracket-adjusted final placement is authoritative | `BuildFinalStandings`; official reads serve only the frozen record | **VERIFIED CURRENT** | Score from `FINAL_STANDINGS`; do not resimulate brackets. |
| Frozen record can be identified by event version | Snapshot has no version; finalized metadata updates can still bump EVENT.Version | **STALE/CONTRADICTED** | Store a canonical final-record hash and event version only as diagnostics. |
| Finalize stamps `TeamHistory.Result` and circuit contributions | History is seeded with nil Result; no finalize stamping or circuit code exists | **MISSING** | Keep history stamping in reshaped INT-61; circuits derive independently. |
| ADR-0003 per-player results projection is available | ADR-0009 superseded it; current code has neither the old projection nor a player-history read API | **STALE/CONTRADICTED** | Player circuits/history are not an MVP dependency. |
| Participation snapshots can enforce roster rules now | Fields exist, but admin seed always writes `[]`/0 and there is no adjust endpoint | **MISSING** | Roster enforcement needs a separate scope decision and likely prerequisite work. |
| Event recompute/unfinalize can heal circuit data | No route, transition, or repository implementation | **MISSING** | Implement circuit recompute independently; reshape INT-61 for event corrections later. |
| Circuit master/member/entry/contribution storage exists | Targeted code/spec search found none | **MISSING** | This is net-new domain/storage work. |
| RFC circuit paths can be copied directly | `/events/v1/teams/by-id/{teamId}` documents ServeMux ambiguity with `/{eventId}/...` (`spec/api.yaml:306-317`) | **STALE/CONTRADICTED** | Use `/events/v1/circuits/by-id/{circuitId}` for detail/subroutes. |
| Circuit list must Scan | Existing table/GSI supports master-list patterns; current convention only puts EVENT/TEAM on GSI1 | **STALE/CONTRADICTED** | Add `GSI1PK=CIRCUIT` masters and query GSI1; no new physical index. |
| Natural contribution overwrites are sufficient during recompute | Current code offers no circuit consistency mechanism; overwrite/delete would expose mixed results on failure | **MISSING** | Use run-scoped outputs and an atomic published-run pointer. |
| Direct FINALIZED create yields a scoreable historical event | It intentionally creates an empty final record | **STALE/CONTRADICTED** | Block publish with `INVALID_SOURCE` for empty finalized member snapshots. |
| Production has circuit API/SDK support | Deployed spec has 22 non-circuit paths; generated SDK has no circuit operations | **MISSING** | Backend deployment must precede production-spec SDK generation. |
| Generic circuit UI exists | Only hardcoded event-specific circuit images are present | **MISSING** | Build new list/detail/admin components; leave legacy replacement to a later migration. |
| Playwright harness is in CI | Harness exists locally; frontend CI does not invoke it | **STALE/CONTRADICTED** | Add a targeted cross-repository E2E job and typecheck. |
| Backend deployment is manual only | `.github/workflows/deploy.yml` runs SAM deploy on pushes to main | **STALE/CONTRADICTED** | Plan every backend merge as a production deployment; update infrastructure docs. |
| Production historical records are complete and roster-valid | No production data was read; empty-backfill path exists | **UNKNOWN/RUNTIME-VALIDATION-NEEDED** | Dry-run curated events in a PLANNED circuit and audit source diagnostics before publish. |

## 5. D10–D21: blockers versus safe defaults

| Decision | Classification | Recommended plan |
|---|---|---|
| **D10 — playoff-depth points** | Safe recorded default; part of scoring approval | Score the frozen placement integer with the default top-eight table. No separate bracket-depth algorithm. |
| **D11 — stuck brackets** | Already resolved; not a circuit decision | Current unresolved games block finalization. No circuit work. |
| **D12 — field-size effect** | **True MVP blocker** | Choose `NONE` or a deterministic minimum-field rule. Recommend `MIN_FIELD=5`; defer `SCALE` until a formula is supplied. |
| **D13 — eligibility mode** | **Scope blocker given current data** | Recommend no roster eligibility evaluation in MVP. Do not label empty snapshots “eligible.” HOLD/FORFEIT/UNRANKED require real snapshot data. |
| **D14 — stability bar** | **Scope blocker if eligibility is required** | Defer with roster enforcement. If required later, define exactly which prospective member-event snapshots count. |
| **D15 — roster lock window** | Deferrable | Do not expose an inert lock setting in the MVP. Competitive roster writes already lock by PLAYOFFS, but that is not a circuit policy engine. |
| **D16 — tied placements** | Safe default | Equal placement integer earns equal points. Add pure-function tests even though current placement is normally unique. |
| **D17 — drop-lowest** | Safe default/deferrable | Ship with no drop-lowest. Add a versioned nonzero rule later if needed. |
| **D18 — mid-season join** | Safe default, needs precise implementation wording | Count the member item's captured event-start value `>= joinedAt`; refresh membership deliberately if a date correction should affect scoring, and permit explicit admin joinedAt for curated history. |
| **D19 — qualification shortfall** | Already resolved; follow-up | Admin-managed final field with computed suggestions, not auto-fill. |
| **D20 — qualified-team decline** | Already resolved; follow-up | Suggest next eligible, require admin confirmation. |
| **D21 — main event as scorer** | Safe default/deferrable | No main-event scoring. Omit qualification/main-event fields from the MVP rather than implementing circular guards prematurely. |

## 6. Recommended domain and storage architecture

### 6.1 Domain boundaries

Add a new `circuits` package in `event-registration`:

- `types.go`: Circuit, Settings, MemberEvent, TeamEntry, Run, Standing, Contribution, status/reason enums, validation.
- `scoring.go`: pure deterministic points and standings functions over `games.FinalStandings`.
- `recompute.go`: source loading, source diagnostics/fingerprinting, run construction, retry/resume coordination.
- `ports.go`: circuit repositories plus narrow readers for events, teams, and frozen final standings.

Keep `games.BuildFinalStandings` in the event domain. The circuit package consumes `games.FinalStandings` but does not rebuild it. Do not call player-profiles or introduce service-to-service auth for this MVP.

Use two different revisions:

- `Version`: optimistic concurrency for API updates, following current team/event conventions;
- `ScoringRevision`: changes only when placement rules, field-size rule, member events, team entries, or join dates change.

A circuit rename/description edit need not invalidate scoring. A run captures the scoring revision and full normalized settings. Public standings can report `staleConfig=true` when the master's current scoring revision differs from the published run's revision.

### 6.2 Proposed item shapes — new design, not current items

| Proposed item | Keys | Purpose / important fields |
|---|---|---|
| Circuit master | `PK=SK=CIRCUIT#<circuitID>`; `GSI1PK=CIRCUIT`; `GSI1SK=CIRCUIT#<startDate>#<circuitID>` | ID/name/description/dates/`PLANNED|ACTIVE|COMPLETED`; normalized scoring settings; `Version`, `ScoringRevision`, `PublishedRunID`, timestamps. |
| Member event | `PK=CIRCUIT#<circuitID>`, `SK=EVENT#<eventID>` | `OrderIndex`, `EventStartTime` captured at add/explicit refresh, membership timestamps. Validate event UUID exists. The captured start value is a scoring input; changing it bumps ScoringRevision. |
| Circuit team entry | `PK=CIRCUIT#<circuitID>`, `SK=TEAM#<teamID>` | `JoinedAt`, optional display snapshot, version/timestamps. Validate team UUID exists. |
| Recompute run metadata | `PK=CIRCUIT_RUN#<circuitID>#<runID>`, `SK=META` | Persistent idempotency key, `RUNNING|READY|FAILED`, algorithm version, scoring revision, normalized settings, member source hashes/versions, progress cursor, diagnostics, payload/source fingerprint, timestamps. |
| Run standing | same run PK, `SK=TEAM#<teamID>` | Rank, total points, counted events, best placement, contribution count, deterministic sort fields, payload hash. |
| Run contribution | same run PK, `SK=TEAM#<teamID>#EVENT#<eventID>` | Event/team IDs, frozen team name, placement/rank/DNS, points, counted flag and reason (`BEFORE_JOIN`, `DNS`, `FIELD_TOO_SMALL`, `PLACEMENT_NOT_SCORED`), final-record hash, payload hash. |

Benefits:

- master/member/entry reads use one circuit partition;
- list uses existing GSI1 with no table migration;
- public reads follow one published run ID and query only that run partition;
- retries write deterministic natural keys in an isolated run and cannot mix with the currently published run;
- each contribution explains zero/excluded points rather than silently dropping data.

Omit roster policy, drop-lowest, qualification, wildcard, and main-event fields until their follow-up scope is approved. Store an explicit `algorithmVersion` so future rules do not silently reinterpret old runs.

### 6.3 Recompute, publish, idempotency, and failure recovery

Recommended flow:

1. Admin creates a recompute request with a client idempotency UUID. A persistent run record maps that UUID to the run; DynamoDB's ten-minute `ClientRequestToken` window is not the durable idempotency mechanism.
2. Load circuit config, members, entries, and each member's EVENT/FINAL_STANDINGS. Only FINALIZED events with nonempty valid final records are scoreable. Unfinalized future members are reported as pending. A FINALIZED member with an empty record is `INVALID_SOURCE` and blocks READY/publish rather than being silently scored as zero.
3. Capture a canonical scoring fingerprint over algorithm version, scoring revision/config, member order and captured event-start values (used by D18), team entries/join dates, and each frozen final record. Record current EVENT.Version/startTime for diagnostics and drift display, not as final-snapshot identity or a hidden scoring mutation.
4. Compute standings/contributions in memory using the pure scorer. Write outputs under the run PK in bounded chunks. Handle DynamoDB Query pagination and per-item payload checks.
5. Mark the run READY only after all output writes and verification succeed. Failure leaves the previously published run untouched and records resumable progress/error diagnostics.
6. Admin reviews the READY run, then calls publish. Re-read the immutable final records to verify their hashes, then use a two-action conditional transaction to mark the run published and CAS-update the circuit master's `PublishedRunID` only if the run is READY and the master's `ScoringRevision` still matches. Public readers never see a partially written run. Current code has no final-record overwrite path; future INT-61 corrections must introduce a new official generation rather than racing this publish with an in-place overwrite.
7. Retry with the same idempotency UUID resumes or returns the same run. A changed payload with the same key is a conflict. Config changes after run creation make the run stale and prevent publish.

Transaction/resource constraints are explicit:

- no circuit-wide giant transaction;
- each `TransactWriteItems` chunk is at most 100 actions and 4 MB, with no duplicate item targets;
- if a condition/check is added to a chunk, reduce the chunk accordingly, as current games code does;
- current Lambda configuration is 10 seconds and 128 MB (`template.yml:31-40`), so the first spike must establish safe circuit bounds or require client-driven resume before this design ships;
- best-effort deletion of old unpublished/orphaned output may occur only after a newer run is safely published. Keep the current and previous published runs initially for audit/recovery; correctness must not depend on cleanup.

Manual recompute plus explicit publish is intentional MVP behavior. Automatic finalize notifications, streams/SQS, and asynchronous workers are follow-up optimizations.

## 7. API and frontend architecture

### 7.1 Proposed API surface

All routes belong in `spec/api.yaml`, with public routes using `security: []` and mutations using the existing cookie/bearer admin scopes. Use `by-id` to avoid the documented ServeMux wildcard ambiguity.

| Method | Path | Auth / purpose |
|---|---|---|
| GET / POST | `/events/v1/circuits` | Public paginated list / admin create. |
| GET / PATCH | `/events/v1/circuits/by-id/{circuitId}` | Public detail including members/entries / admin version-checked update. |
| POST / PATCH / DELETE | `/events/v1/circuits/by-id/{circuitId}/events` and `.../events/{eventId}` | Admin add/refresh-order-or-event-start/remove member; atomically bump master Version and ScoringRevision. |
| POST / PATCH / DELETE | `/events/v1/circuits/by-id/{circuitId}/teams` and `.../teams/{teamId}` | Admin add/edit join date/remove entry with the same revision guard. |
| POST | `/events/v1/circuits/by-id/{circuitId}/recomputations` | Admin create/resume an idempotent run; return run/status/diagnostics. |
| GET | `/events/v1/circuits/by-id/{circuitId}/recomputations/{runId}` | Admin review READY output and failure/source diagnostics. |
| POST | `/events/v1/circuits/by-id/{circuitId}/recomputations/{runId}/publish` | Admin atomically publish a verified READY run. |
| GET | `/events/v1/circuits/by-id/{circuitId}/standings` | Public published-run summaries, run provenance, `staleConfig`, pending-member information; empty state when none is published. |
| GET | `/events/v1/circuits/by-id/{circuitId}/teams/{teamId}/contributions` | Public per-team audit rows from the published run. |

Follow existing `Error` codes, cursor/limit conventions (default 10, maximum 50 for lists), UUID validation, version conflicts, and generated strict handlers. Add a generated-code diff check so `api/gen.go` cannot lag `spec/api.yaml`.

### 7.2 Backend file ownership map

- New domain: `circuits/types.go`, `scoring.go`, `recompute.go`, `ports.go` and tests.
- New storage: `dynamo/circuits.go`, `dynamo/circuitruns.go` and DynamoDB Local tests.
- HTTP: `api/circuits.go`, route/server wiring in existing API construction, `api/circuits_test.go`.
- Contract: `spec/api.yaml`; regenerate `api/gen.go` through the existing `go generate` directive in `api/api.go`.
- CI: `.github/workflows/go.yml` continues generate/build/test with DynamoDB Local; add a generated-diff check.
- Infrastructure: no `infra` change for the recommended key design. Change `template.yml` only if implementation introduces an IAM action not already covered; avoid unnecessary `BatchWriteItem`/ConditionCheck dependencies.

### 7.3 Frontend file ownership map

After backend deployment, run `bun run codegen`; do not manually edit `src/api/events/`.

Admin:

- `src/pages/Admin.tsx`: add a circuits tab/group and `?circuit=` selection.
- New `AdminCircuitConsole.tsx`, `AdminCircuitForm.tsx`, `AdminCircuitMembers.tsx`, `AdminCircuitTeams.tsx`, and `CircuitRunsCard.tsx`.
- Support create/edit, member/entry management, recompute status, source diagnostics, run review, publish, and stale-config messaging. Do not add qualify/roster controls.

Public:

- `src/App.tsx`: add `/circuits` and `/circuits/:circuitId`.
- `src/components/Header.tsx` and `Sidebar.tsx`: titles/navigation.
- New `pages/Circuits.tsx`, `pages/CircuitDetail.tsx`, `components/CircuitStandingsCard.tsx`, `CircuitEventsCard.tsx`, `CircuitContributionCard.tsx`.
- `src/hooks/useCircuit.ts`: generated query/mutation factories and cache invalidation.

Do not modify generated SDK files in admin/public branches. Leave the hardcoded legacy circuit images alone until a separately authorized data migration retires them.

E2E:

- extend `e2e/support/event-client.ts` with circuit methods and a circuit seed helper using `seedFinalizedEvent`;
- add `circuit-contract.api.spec.ts`, `circuit-admin.spec.ts`, and `public-circuit-view.spec.ts` with `@circuits`;
- update `e2e/README.md` to remove the stale INT-65 branch requirement and document circuit coverage;
- add a circuit package script and targeted CI invocation.

## 8. Dependency-ordered PR stacks and ownership

### Phase 0 — product packet and design correction (`system-docs`, small)

**Depends on:** user decisions in section 11.

- Update RFC-0004 to standings-first scope, approved deterministic rules, by-id routes, and run-scoped recompute/publish.
- Remove circuit-contribution stamping from RFC-0002/RFC-0004 build dependencies and `rfcs/README.md` build order.
- Add a new ADR for circuit projection provenance/run publication rather than rewriting ADR-0010 history.
- Record roster/qualification deferrals and update OPEN-DECISIONS only after user approval.
- Correct deployment and Playwright-current-main documentation.

**Owner:** docs/product. No code owner blocked on prose formatting once rules are approved.

### Phase 1 — first technical spike (`event-registration`, throwaway or focused PR)

**Depends on:** proposed rule packet; no production writes.

Deliver the spike in section 13 before committing to synchronous recompute limits.

### Phase 2 — backend config vertical (`event-registration`, M)

**PR B1:**

- circuit domain/master/member/entry validation and storage;
- GSI1 circuit list, optimistic versions/scoring revision;
- admin mutations and public list/detail endpoints;
- by-id route registration tests, auth/validation/conflict tests, generated spec code.

This PR is additive and can deploy without UI or circuit data. It does not change event finalization.

### Phase 3 — backend scoring/projection vertical (`event-registration`, L, critical path)

**PR B2, stacked on B1:**

- pure scorer and run-scoped storage;
- source validation/fingerprinting, idempotent recompute/resume, READY/publish transaction;
- admin run review and public standings/contribution endpoints;
- failure injection, replay, scale-bound, and historical-source tests;
- traces/logging/metrics for run ID, circuit ID, scoring revision, source fingerprint, counts, duration, skipped/invalid sources, and failures.

Pure scorer tests can be developed in parallel with B1 after the domain contract is fixed, but B2 merges after B1. B1/B2 must not edit existing finalize logic.

### Phase 4 — generated SDK and test-infrastructure base (`icaa.world`, S/M)

**Depends on:** B2 deployed and production OpenAPI verified.

**PR F0:**

- regenerate the event SDK from production;
- add circuit E2E client helpers, `@circuits` tag/script, and typecheck in CI;
- add a targeted Playwright workflow that supplies both required sibling backends (event and articles) and records their refs/SHAs;
- add API contract tests for circuit CRUD, membership, entries, recompute/publish, auth, and public reads.

The harness starts both event and articles services; CI must provide both checkouts or explicitly improve service selection. Pin the event backend to the just-merged main ref for reproducibility.

### Phase 5 — UI verticals (`icaa.world`, parallel after F0)

**PR F1a — admin UI (M):** owns `Admin.tsx`, new admin circuit components, `useCircuit.ts` admin mutations, and `circuit-admin.spec.ts`.

**PR F1b — public UI (M):** owns public routes/navigation/pages/cards, public query hooks, and `public-circuit-view.spec.ts`.

F1a and F1b can proceed in parallel with clear file ownership. Coordinate the small shared `useCircuit.ts` surface in F0 or assign it to one branch to avoid conflicts. Neither branch regenerates the SDK.

### Phase 6 — rollout/docs closeout (`system-docs`, small)

- Mark only actually deployed checklist items complete.
- Update `docs/data.md`, `services.md`, `frontend.md`, `infrastructure.md`, RFCs, ADR references, and the E2E docs from verified behavior.
- Record operational recompute/publish/recovery instructions and remaining INT-61/INT-53 boundaries.

Prepare in parallel with Phases 2–5; merge after deployment verification.

### Follow-up, not MVP

- **M1 historical import:** curated PLANNED circuits and run review for specific historical events; only after their source audit passes.
- **Q1 qualification:** read-only suggestion first, then admin-confirmed championship participation; D19/D20 remain admin-managed.
- **R1 roster eligibility:** real roster write/snapshot semantics first, then versioned HOLD/FORFEIT/UNRANKED rules.
- **INT-61 integration:** event corrections emit/point to a new immutable final-record generation and trigger circuit recompute without overwriting the provenance of old runs.

## 9. Testing strategy

### Go unit tests

Table-drive the pure scorer for:

- every default placement, placement beyond eight, nil placement, DNS, and tied placement integers;
- field sizes four/five and the exact non-DNS counting rule;
- pre/post/on `joinedAt` using the member item's captured event-start value, plus deliberate membership refresh;
- deterministic standings tiebreakers and team-ID fallback;
- multiple events, zero-count entries, renamed teams/frozen per-event names;
- no roster data present, proving MVP scoring does not accidentally infer ineligibility.

### DynamoDB integration tests

Use the existing DynamoDB Local test approach for:

- all item round trips, GSI list pagination, and base-table Query pagination;
- duplicate member/entry prevention, missing event/team validation, version and scoring-revision CAS;
- run retry returning the same run and no duplicate output;
- failure injection after each write chunk: old published run remains readable, retry heals, and partial runs never publish;
- more than 100 outputs, transaction action/4MB bounds, and the spike-established maximum circuit size;
- config/member/join changes during a run causing stale publish rejection;
- later EVENT metadata/start-time edits not changing scoring identity until an admin explicitly refreshes the circuit membership;
- empty FINALIZED backfill record blocking publish; unfinalized members reported pending;
- publish atomicity and old-run retention/cleanup failure safety.

### API/OpenAPI tests

- admin versus anonymous/non-admin mutations and public reads;
- malformed UUID/body/cursor, duplicate members/entries, version conflicts, stale run publish, missing sources;
- recompute idempotency-key mismatch behavior;
- strict-handler generation and a route-registration smoke test proving circuit by-id routes coexist with all event wildcard routes;
- `go generate -v ./...`, `go build -v ./...`, `go test -v ./...` under the existing CI DynamoDB setup, plus a clean generated-diff check;
- after deployment, repeat the production/source operation and schema-shape comparison, allowing the known runtime server/metadata serialization behavior.

### Playwright API/UI tests

Use unique run IDs and real backend/admin auth as the current harness does.

- API: create circuit, add two events and at least five teams, finalize/seed sources, recompute, review, publish, verify totals and per-team contributions; include a four-team zero-point case and before-join exclusion.
- Admin UI: full builder/membership/entry/recompute/review/publish flow, failure diagnostics, stale-config warning, and no qualification/roster controls.
- Public UI: list/detail navigation, standings order, member-event links, contribution expansion, empty/unpublished state.
- Replay: recomputing unchanged sources produces the same standings and publishing is idempotent.

Commands after implementation:

```bash
# event-registration
go generate -v ./...
go test -v ./...

# icaa.world
bun run test:ts
bun lint
bun test
bun run build
bun run test:e2e
bunx playwright test --project=api --grep @circuits
bunx playwright test --project=chromium --grep @circuits
```

## 10. Historical data, migration, rollout, and rollback

### Historical/backfill strategy

No storage migration is needed for new circuit items. Use the product itself as the safe migration tool:

1. create a **PLANNED** circuit;
2. explicitly select member event UUIDs and map team entries to stable team UUIDs;
3. set joinedAt deliberately for history;
4. recompute and inspect all source diagnostics/contribution reasons;
5. publish only after human review; activate public UI/listing when ready.

A finalized empty snapshot is incomplete, not a zero-team tournament. Do not re-finalize an already finalized event to make circuits work; current finalize is not an idempotent re-stamp operation.

INT-53 becomes a prerequisite only for a circuit that includes Boston events whose results/team identities/final records are not yet valid. Greenfield circuits and circuits over other valid finalized events can ship independently. The legacy hardcoded Boston circuit image should not be removed until that curated migration is verified.

### Rollout order

1. Merge/deploy B1; verify generated/production spec and existing event tests. No existing write path changes.
2. Merge/deploy B2; verify spec, run API smoke tests, and create only a PLANNED pilot circuit with known nonempty frozen sources.
3. Generate the frontend SDK from the deployed contract; deploy F0/F1a for admin pilot.
4. Recompute/review/publish the pilot and compare several contributions manually with the frozen event pages.
5. Deploy public F1b and move the pilot to the intended public status.
6. Enable targeted Playwright CI/nightly coverage and close out docs based on observed behavior.

Backend merges deploy automatically to production, so local DynamoDB integration, full Go tests, and cross-repo E2E are mandatory before each merge. There is no verified separate staging environment in this investigation.

### Rollback/recovery

- New circuit items are ignored by old EVENT/TEAM queries, and existing finalize is untouched. Roll back the frontend first if it depends on new endpoints, then redeploy the prior backend SAM image/template if necessary.
- Do not delete the table or circuit items as a rollback mechanism.
- A failed/orphaned run is invisible publicly. Fix/resume it or leave it for diagnostics; the prior published run remains authoritative.
- For a bad published scoring change, restore the approved config and compute/review/publish a new run. Keep the previous run for comparison and operational recovery.
- Post-deploy runtime checks still needed include actual role permissions for the chosen writes, recompute latency, production source completeness, and public API/UI smoke tests.

## 11. Product decisions that genuinely need the user

These are recommendations, not decisions already made by the user.

### Decision 1 — Is a roster-free standings MVP acceptable? (D13–D15)

- **Recommended: yes.** Score stable team UUIDs and official placements; do not display roster-eligibility badges or claim empty snapshots are valid. Add roster rules in a later version.
- Alternative A: block circuits until roster snapshots/adjustment and historical roster backfill exist, then implement HOLD/minimum-stability rules. This materially expands the critical path and may involve INT-44/player-profile work.
- Alternative B: add admin-entered roster sizes/overrides for circuits. This avoids player profiles but adds manual data provenance and UI complexity; it is not recommended for the first slice.

### Decision 2 — Approve the deterministic scoring packet (D10, D12, D16–D18)

- **Recommended:** default top-eight table, `MIN_FIELD=5` based on non-DNS frozen entries, equal points for equal placement, no drop-lowest, and points from the membership-captured event start on/after joinedAt.
- Simpler alternative: flat `NONE` field-size effect with the same table. This is less code but permits equal winner points for very small and large events.
- Deferred alternative: `SCALE`. Do not choose this until the league supplies a formula, rounding, field-size denominator, and examples.

If the league wants a different placement table or minimum field, those values are configuration, but the MVP needs one approved default and golden scoring examples.

### Decision 3 — Confirm standings-only rather than qualification in the first release (D19–D21)

- **Recommended:** standings/contributions only. Add read-only qualifier suggestions as a fast follow-up, then admin-confirmed championship field management. Do not automate invites, declines, replacements, or participation writes initially.
- Alternative: include read-only qualifier suggestions now. This requires `minEvents`, qualifier count, cutoff tie behavior, and eligibility semantics to be settled before implementation.
- Not recommended for MVP: full qualification automation. D19/D20 already choose admin-managed shortfalls/declines, and the current roster data cannot support meaningful `requireEligible` automation.

The recommended future main-event rule remains “the main event is not a scorer,” avoiding circular qualification recomputation.

## 12. Relative effort, risk, and critical path

| Workstream | Relative effort | Risk | Main reason |
|---|---:|---:|---|
| Product/docs packet | S | Medium | Decision latency and reconciling stale finalize/roster assumptions |
| Technical spike | S/M | High-value risk reduction | Determines run bounds/resume and proves current snapshot sufficiency |
| B1 config/storage/API | M | Medium | New aggregate, optimistic revisions, ServeMux/spec conventions |
| B2 scorer/recompute/publish | L | **High** | Provenance, partial failure, retry, source quality, 10-second Lambda limit |
| SDK/E2E CI base | S/M | Medium | Production-spec ordering and cross-repository harness setup |
| Admin UI | M | Medium | Several configuration workflows plus run review/diagnostics |
| Public UI | M | Low/Medium | Straightforward reuse of current public card/query patterns |
| Historical Boston import | L | High | Data reconstruction and team identity mapping; outside MVP |
| Roster eligibility | L | High | Current snapshots are empty and no adjustment workflow exists |
| Qualification lifecycle | L | High | Cutoff/eligibility/decline semantics and championship participation writes |

**Critical path:** product rule/roster-scope approval → source/projection spike → B1 → B2 → backend production spec verification → F0 generated SDK/harness → admin/public UI → pilot publish.

**Parallel opportunities:** docs closeout, pure scorer tests, and presentational UI prototypes can proceed alongside backend work; F1a and F1b can proceed in parallel after F0. Production-spec SDK generation cannot move ahead of the deployed backend contract without changing the established workflow.

### Highest-risk unknowns

1. Whether synchronous/resumable recompute fits the 10-second Lambda at real circuit bounds.
2. Whether product accepts roster-free scoring; a “no” changes the architecture and dependencies substantially.
3. Historical source completeness and team UUID mapping; currently unverified and irrelevant to greenfield until selected.
4. Future INT-61 correction semantics: overwriting the single frozen item would weaken provenance, so corrections should create a new official generation and trigger a new circuit run.
5. Runtime IAM/configuration drift and cross-repository E2E availability; static source is verified, deployed behavior is not.

## 13. Suggested first spike deliverable

A small backend-only spike, with no UI, production mutation, qualification, or roster logic:

1. Load representative `games.FinalStandings` fixtures using the exact current Dynamo shape, including playoff placements, DNS, >100 outputs, renamed teams, and an empty direct-backfill record.
2. Prove the recommended scorer needs only FINAL_STANDINGS plus circuit config/membership (including its captured event-start value)—no games replay, bracket read, TeamHistory.Result, live event metadata, or player service.
3. Implement the proposed run partition and two-action READY/publish pointer against DynamoDB Local.
4. Inject failure after every chunk; demonstrate no partial public run, durable idempotent retry, config-stale rejection, and deterministic replay.
5. Measure representative and worst-supported team/event counts under the Lambda timeout/memory envelope. Return either documented safe bounds with validation errors or a required client-driven resume design before B2 estimation is considered reliable.
6. Add a route-registration smoke test for the proposed by-id API family and canonical hashing tests showing that later EVENT metadata edits do not change scoring provenance unless an admin explicitly refreshes the circuit membership.

**Spike exit criteria:** deterministic golden outputs, no partial publication under injected failures, empty-source detection, explicit scale/resume decision, and no unresolved dependency on roster/history/finalize stamping.

## 14. Explicitly not included in the MVP

- Player/individual circuit scoring, free-agent points, player-profile calls, and player-history pages.
- Roster eligibility/stability evaluation, roster lock-window enforcement, or claims that empty snapshots prove eligibility.
- Team transfers, splits/merges, identity reconciliation, and automatic historical name matching.
- Qualification suggestions or automation, championship participation writes, shortfall/decline/wildcard workflows, `minEvents`, and main-event scoring.
- Nonzero drop-lowest and undefined field-size scaling.
- Event recompute/unfinalize, final team-history stamping, or changes to the existing finalize transaction (reshaped INT-61 remains separate).
- Boston result/history backfill and legacy circuit-image removal (INT-53 remains separate unless Boston is explicitly selected as the pilot data set).
- Automatic finalize triggers, DynamoDB Streams/SQS/Step Functions, real-time standings, and a new async worker platform.
- Double elimination or changes to playoff placement algorithms.
- Automatic historical publication without PLANNED-run review.
- Production data repair, deployments, Linear changes, or implementation as part of this planning task.

---

### Final verification statement

The plan above is grounded in the listed remote-main SHAs and the fetched production OpenAPI contract. Worker findings were used for docs, backend storage/finalization, frontend/E2E, and Linear inventory; critical finalize/snapshot/roster shapes were also directly checked. No repositories or Linear issues were modified. Runtime and production-data items explicitly marked unknown remain for the spike/rollout, not assumptions baked into the MVP.

---

## 15. Post-plan RFC-0002 Linear reconciliation addendum

After the initial plan was completed, a direct read of the full RFC-0002 Linear project found 18 issues, including nine still marked In Progress. Section 3.5 named only INT-44 from that group, so the initial Linear inventory was incomplete. A user-authorized DeepSeek subagent then reconciled each issue against the merged backend/frontend code and deployment evidence. This addendum records the final state; it does not change the proposed circuit architecture or MVP effort materially.

All nine issues are now **Done**, with completion comments citing the merged PRs. Five descriptions were corrected to distinguish delivered behavior from stale or residual scope:

| Issue | Final scope/evidence | Residual tracking |
|---|---|---|
| INT-44 — Event status/transitions | Updated to the shipped ADR-0010 model: default SETUP, PATCH preservation, SETUP→QUALIFYING, QUALIFYING/PLAYOFFS→FINALIZED, bracket-gated PLAYOFFS, and terminal FINALIZED. Original OPENED/IN_PROGRESS wording is retained as history. | Whether a future dedicated lifecycle should replace PATCH→FINALIZED remains in INT-61. |
| INT-45 — Games domain/ports | Delivered by #154; current game domain, ports, statuses, and tests. Current IN_PROGRESS status exceeds the original status set. | None. |
| INT-46 — Dynamo game adapter/GSI rule | Updated for revision-scoped qualifying and playoff key layouts, deterministic ordering, and no GSI attributes on GAME items. | The circuit proposal's new CIRCUIT master-list use of GSI1 remains a deliberate convention/docs change, not an existing pattern. |
| INT-47 — Round-robin generator | Delivered by #154 with deterministic fixtures. | None. |
| INT-48 — Swiss generator | Delivered by #154, including bounded backtracking and random-field fixtures. Tiny fields are refused with a round-robin requirement rather than silently switched. | None. |
| INT-49 — Games OpenAPI/handlers | Narrowed to delivered games reads, generation, manual schedule CRUD, results, standings, and atomic PATCH finalization with frozen FinalStandings. | POST recompute, audited unfinalize, team-history result stamping, and finalizeCompleteAt remain in INT-61. |
| INT-50 — Standings/DNS | Updated for current INT-62 semantics: legal draws, a draws column, forfeit scores excluded from PF/PA, default NET→WINS→PF→NAME ordering, CONFIRMED-only standings, and zero-counted-game DNS. | Zero-game finalize warning and history placement stamping remain in INT-61. |
| INT-51 — Admin participation seed | Delivered by #154 with confirmed participation and team-history creation while preserving the legacy payment flow. | Snapshot adjustment, late-team support, and Stage C lifecycle remain deferred by the original ticket. |
| INT-55 — Teams-lite create/get | Delivered and now exceeded by #154; description notes current PATCH update and name-sorted list while retaining the original no-roster/no-archive boundaries. | None. |

INT-53 remains Backlog and untouched for Boston reconstruction/history wiring. INT-61 remains Backlog and untouched for recompute, audited unfinalize, history/result stamping, finalizeCompleteAt, and related finalize-warning semantics. Its description should be refreshed before implementation because the current code now does provide finalize locking and frozen official standings; it does not provide the full stamping/reopen lifecycle.

No new circuit prerequisite was hidden by the omitted ticket inventory. The correction is primarily a Linear closeout and documentation-accuracy update. INT-49 and INT-50 were closed only after explicitly moving their residual lifecycle behavior into the already-existing INT-61 scope, not by discarding it.
