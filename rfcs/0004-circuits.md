# RFC-0004: Circuits

> Status: **Draft** · Date: 2026-12-13 (revised to the approved standings-only MVP scope)
> Depends on: RFC-0001 (teams), RFC-0002 (events/finalize)
> Decisions: ADR-0001 (co-location), ADR-0009 (finalize stamping)
> Open product choices: §Open decisions (below)

## 1. Background

A **circuit** is a named grouping of member events. Teams earn points at each member event from the
circuit's placement→points table, and the leaderboard is the sum across member events.

The MVP is **standings-only**. There is no qualification, no roster eligibility, no minimum-events
rule, and no minimum-field rule. Five constraints shape the design:

- **Contributions are written at finalize.** Each finalized member event writes one contribution row
  per `FINAL_STANDINGS` entry, inside the same `TransactWriteItems` that finalizes the event
  (RFC-0002 §6, ADR-0009). There is no recompute/publish pipeline.
- **Entrants are implicit.** Every team in a member event's final standings appears in the circuit;
  there is no team-entry list and no join date.
- **Standings are aggregated on read.** No stored totals; the standings endpoint sums contribution
  rows from the circuit partition.
- **Single circuit per event.** Membership is a `CircuitID` on the event master, not a separate item.
  An event belongs to at most one circuit; there is no membership CRUD.
- **One new sparse index.** GSI2 (`GSI2PK=CIRCUIT#<circuitId>`, `GSI2SK=EVENT#<startTime>#<eventId>`)
  lists a circuit's member events in start-date order. GSI1 still carries `CIRCUIT` for the circuit
  list and `TEAM#<teamId>` for a future team look-back page.

## 2. Goals / Non-goals (v1)

### Goals
- Circuit entity: name, description, dates, status, member events in start-date order (GSI2).
- **Per-circuit points table** (`DefaultPoints`) with an optional per-event `CircuitPointsOverride`.
- Contribution rows written from frozen final placements at finalize — one per entrant, including
  DNS/unplaced at zero.
- Public **standings**: sum of contribution points per team, deterministic order.
- Admin circuit assignment: set or clear an event's `CircuitID`, set an override.
- GSI1 access patterns so a team look-back page is additive later (no migration).

### Non-goals (defer)
- **Qualification**: no championship field, no main event, no `numQualifiers`/`minEvents`
  (D19–D21).
- **Roster eligibility**: no minimum roster size, stability rule, or roster lock (D13–D15).
- **Scoring adjustments**: no drop-lowest (D17), no field-size scaling or minimum field (D12).
- **Explicit team entries and mid-season join** (D18) — entrants are implicit.
- Recompute/publish pipeline, historical/Boston circuit data, team look-back UI, player/individual
  circuits, circuit entry fees or application workflow.

## 3. Data model (changes to the `event-registration` table)

| Item | PK | SK | GSI1PK | GSI1SK | GSI2PK | GSI2SK |
|---|---|---|---|---|---|---|
| Circuit master | `CIRCUIT#<circuitId>` | `CIRCUIT#<circuitId>` | `CIRCUIT` | `CIRCUIT#<startDate>#<circuitId>` | — | — |
| Event (circuit fields) | `EVENT#<eventId>` | `EVENT#<eventId>` | `EVENT` | `EVENT#<startTime>#<eventId>` | `CIRCUIT#<circuitId>` | `EVENT#<startTime>#<eventId>` |
| Contribution | `CIRCUIT#<circuitId>` | `EVENT#<eventId>#TEAM#<teamId>` | `TEAM#<teamId>` | `CIRCUIT#<circuitId>#EVENT#<eventId>` | — | — |

- **Master fields:** `id`, `name`, `description`, `startDate`, `endDate`, `status`
  (`PLANNED|ACTIVE|COMPLETED`), `DefaultPoints`, `Version`.
- **Event fields:** `CircuitID` (nil = not in a circuit; one circuit per event) and optional
  `CircuitPointsOverride`.
- **Contribution fields:** `circuitId`, `eventId`, `teamId`, `frozenTeamName`, `Placement *int`,
  `Points`, `PointsSource` (`DEFAULT|OVERRIDE` — which table produced the row).

One partition per circuit holds the master and its contributions, so the standings read is a single
`Query(PK=CIRCUIT#<circuitId>)`. The member-event list is a separate sparse-index query,
`Query(GSI2PK=CIRCUIT#<circuitId>)`, in start-date order. GSI2 is greenfield — no backfill.

- **`Placement` is `*int` with `omitempty`**: `nil` for DNS and unplaced entries. The frozen team name
  is stored on the row so a later team rename does not rewrite history.
- **`DefaultPoints`/`CircuitPointsOverride` are placement→points maps** (`map[int]int`). DynamoDB
  map keys are strings, so placement keys are serialized as strings: `{"1":100,"2":80,…}`.
- Contribution rows carry team-scoped GSI attributes from day one even though the team look-back page
  is a follow-up; nothing reads `GSI1PK=TEAM#…` for circuits in the MVP.

## 4. Settings: the points table

```yaml
DefaultPoints:                      # placement → points; string keys in DynamoDB
  "1": 100
  "2": 80
  "3": 65
  "4": 55
  "5": 45
  "6": 35
  "7": 25
  "8": 15
```

An event may carry its own `CircuitPointsOverride` with the same shape, replacing `DefaultPoints` for
that one event.

Resolution per contribution row, in order:

1. `CircuitPointsOverride` on the event, when present — `PointsSource=OVERRIDE`.
2. `DefaultPoints` on the circuit master — `PointsSource=DEFAULT`.
3. A placement beyond the table's largest key scores 0.
4. A nil placement (DNS/unplaced) scores 0 and is still written as a row.

Points are resolved **once, at finalize**, and frozen on the row. Editing `DefaultPoints` later
changes future finalizes only; it does not re-score finalized events.

## 5. Points flow (inside the event finalize transaction)

Finalize is a PATCH of the event to `FINALIZED` (RFC-0002 §6). Circuit work happens in the same
request:

1. `BuildFinalStandings` produces the frozen entries — bracket-adjusted `placement` (`*int`), or
   `nil` for DNS/unplaced (RFC-0003 §6).
2. Read `CircuitID` and `CircuitPointsOverride` from the EVENT. If `CircuitID` is nil the event
   belongs to no circuit and no contribution rows are written; otherwise one `GetItem` on the circuit
   master loads `DefaultPoints`.
3. For each final-standings entry, build one contribution row: placed →
   `Points = (CircuitPointsOverride ?? DefaultPoints)[placement]`; DNS/unplaced →
   `Placement=nil, Points=0`; placement beyond the table → 0. `PointsSource` records which table was
   used.
4. `FinalizeEvent` writes, in one `TransactWriteItems`: the updated event, the `FINAL_STANDINGS`
   record, and one contribution `Put` per row — `2 + N` actions for `N` entries.
5. **Budget guard:** finalize validates the action count first and refuses above 90 actions with a
   descriptive error naming the event and entrant count — leaving headroom under DynamoDB's
   100-action cap.
6. **Idempotency:** the `FINAL_STANDINGS` `Put` is conditioned on `attribute_not_exists(PK)`. A retry
   after a successful finalize sees the record and skips the finalize branch, so contribution rows
   are not rewritten.

Two consequences:

- **Removing an event from a circuit leaves orphaned contribution rows.** Clearing the event's
  `CircuitID` drops it from the GSI2 member list, so the standings read keeps contribution rows only
  for the circuit's current member events; the rest are simply not read, and nothing deletes them.
- **Points are frozen at finalize.** There is no re-score path in the MVP. A later correction path
  (event unfinalize → edit → finalize) would rewrite them through this same flow.

## 6. Roster eligibility — removed

Out of MVP scope. Standings are roster-free: a team's points do not depend on roster size, snapshot,
or stability, and contribution rows carry no eligibility flag. D13–D15 are **deferred**, not
dropped — roster rules need real snapshot data before they can return.

## 7. Qualification — removed

Out of MVP scope. There is no `numQualifiers`, `minEvents`, `requireEligible`, `qualify` endpoint, or
main-event scoring. D19/D20 record the admin-managed rule for when qualification lands; D21 (main
event as a member event) is deferred with it.

## 8. API surface

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/events/v1/circuits` | public | List circuits (GSI1 `GSI1PK=CIRCUIT`, ordered by start date) |
| POST | `/events/v1/circuits` | admin | Create circuit |
| GET | `/events/v1/circuits/by-id/{circuitId}` | public | Detail + `DefaultPoints` + member events from GSI2, in start-date order |
| PATCH | `/events/v1/circuits/by-id/{circuitId}` | admin | Update fields/settings (`Version` in body) |
| GET | `/events/v1/circuits/by-id/{circuitId}/standings` | public | Aggregated standings (strongly consistent) |

The `by-id` shape avoids the ServeMux wildcard ambiguity documented in `spec/api.yaml:306-317`.
There are **no membership endpoints, no teams endpoints, no recompute, and no qualify** operations:
"add event to circuit" is a PATCH of the event with `circuitId` (and optional
`CircuitPointsOverride`); clearing `circuitId` removes it.

**Standings read:** strongly-consistent `Query(PK=CIRCUIT#<circuitId>)`, keep rows whose SK contains
`#TEAM#`, restrict to the circuit's current member events (the GSI2 list), group by `teamId`, sum
`Points`, and sort points ↓ → best placement ↑ → name ↑ → id ↑.

## 9. Open product questions

Two choices remain; each has a recorded default, so neither blocks implementation:

- **D10 — default points table.** Confirm the per-circuit default (`1:100 … 8:15`) or supply a league
  table. The table lives on the circuit master, so a league-specific table is configuration, not
  code.
- **D16 — tied placements.** A shared placement integer awards the **higher** placement's points
  (recommended). Placement is normally a total order (RFC-0003 §6), so this is a defensive rule.

Resolved, deferred, or removed in this revision: D12 field-size effect → `NONE`; D17 drop-lowest → 0;
D18 mid-season join → removed; D13–D15 roster eligibility → deferred; D19–D21 qualification and main
event → deferred (the D19/D20 rules stand for when qualification lands).

## 10. UI (icaa.world)

- `/circuits` list; `/circuits/:circuitId` detail + **standings table** (rank, team, points; a
  per-event breakdown can be derived from the same contribution rows). An event page links to its
  circuit from the event's own `CircuitID`.
- Admin console: circuit create/edit (including `DefaultPoints`), assign an event to a circuit, and set
  its per-event override. No qualify or recompute actions (net-new admin work).

## 11. Checklist

- [x] `circuits/` domain: circuit, contribution, points resolution + ports
- [x] Circuit CRUD (by-id routes) + event `circuitId` PATCH + tests
- [x] Contribution rows in the finalize transaction: implicit entrants, frozen points, budget guard
- [x] Standings read (aggregate + deterministic sort) + tests
- [x] GSI1 `CIRCUIT`/`TEAM#` + GSI2 `CIRCUIT#` access patterns + adapter isolation test
- [ ] Frontend circuit list/detail + admin builder (implemented in icaa.world PRs INT-83/INT-84/INT-85; tick when merged/deployed)
- [x] Update `system-docs/docs/services.md` (data model is already recorded in `docs/data.md`)
- [ ] Follow-ups: team look-back page, roster eligibility (D13–D15), qualification (D19–D21),
      historical/Boston data

## Open decisions

League-rule/product choices specific to circuits. Keep global `D#`s; the
[index](OPEN-DECISIONS.md) maps every decision to its owning RFC.

| # | Decision | Recommended default | Status |
|---|---|---|---|
| D10 | **Default points table** — the table keys on `placement`, so a semifinalist beats a round-1 loser. Confirm the default per-circuit table, or supply a league table via `DefaultPoints`. | `{1:100, 2:80, 3:65, 4:55, 5:45, 6:35, 7:25, 8:15}` | [ ] |
| D12 | **`fieldSizeEffect`** — whether points scale with field size or small fields award nothing. **Resolved: `NONE`.** A flat table scores every member event; no scaling and no minimum-field rule. | `NONE` | [x] (2026-12-13) |
| D13 | **`eligibilityMode`** — HOLD / FORFEIT / UNRANKED when a team's roster falls below the bar. **Deferred:** standings are roster-free and no eligibility field is stored. | Deferred out of MVP | [x] (2026-12-13, deferred) |
| D14 | **Stability bar** — which season snapshots count toward "roster stays stable". **Deferred** with roster eligibility. | Deferred out of MVP | [x] (2026-12-13, deferred) |
| D15 | **Roster lock window** — freeze roster changes N hours before an event. **Deferred** with roster eligibility. | Deferred out of MVP | [x] (2026-12-13, deferred) |
| D16 | **Tied placements** — teams sharing a placement integer both get the higher placement's points? | Both get higher placement | [ ] |
| D17 | **Drop-lowest** — per-team across events, applied at read time. **Resolved: 0** (off); a nonzero rule would be a read-time projection when needed. | 0 (off) | [x] (2026-12-13) |
| D18 | **Mid-season join** — points from join date vs retroactive. **Removed:** there are no explicit team entries and no `joinedAt`; every `FINAL_STANDINGS` entrant earns from every member event. | Removed (implicit entrants) | [x] (2026-12-13, removed) |
| D19 | **Qualification shortfall** — fewer eligible teams than slots. **Resolved (2026-09-01):** the championship field is admin-managed — the computed list is a suggestion. Qualification itself is deferred (D21). | Admin-managed (computed list is a suggestion) | [x] (2026-09-01) |
| D20 | **Qualified-team declines** — a qualified team declines. **Resolved (2026-09-01):** admin-managed — the suggestion rolls to the next eligible team; admins confirm. Deferred with qualification. | Admin-managed (next-eligible suggestion) | [x] (2026-09-01) |
| D21 | **Main event as a member event** — is a championship also scored for points? **Deferred:** there is no qualification in the MVP, so there is no main-event guard to design. | Deferred (no qualification in MVP) | [x] (2026-12-13, deferred) |
