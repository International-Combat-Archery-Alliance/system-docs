# ADR-0010: Tournament write model uses phases, revisions, and snapshots

> Status: **Accepted** · Date: 2026-12-05
> Applies to: RFC-0002, RFC-0003, RFC-0004; PRs #154/#155

## Context

The first implementation of schedules, standings, event teams, and playoffs works, but its
concurrency protocol accumulated several authorities for the same question:

- `Event.Status` (`OPENED` / `IN_PROGRESS` / `FINALIZED`)
- `Event.ScheduleGeneration`
- `Event.PlayoffGeneration`
- the presence or absence of `PLAYOFF` rows
- separate API prechecks and DynamoDB transaction conditions

Schedule generation is a multi-step epoch grant followed by chunked deletes and puts. Playoff
generation adds a permanent marker grant, a post-grant strongly-consistent snapshot, and a deferred
rollback. Those steps produce special cases that are hard to reason about:

- finalize can validate an eventually-consistent game read;
- a `CreateGames` chunk can commit without advancing the event version;
- `AbortPlayoffWrite` can clear a newer generation's marker;
- result corrections can rewrite downstream games that already have results;
- schedule edits can drop bracket seed/provenance;
- placement can be recomputed from mutable team names.

The feature is not yet in production. The pure domain algorithms (round robin, Swiss, bracket layout,
standings, placement) are reusable; the problem is the write model and the historical snapshots.

## Decision

Redesign the tournament **write model** before rollout. Do not rewrite the scheduling, standings, or
bracket algorithms.

### 1. One lifecycle authority

Use an explicit event phase:

```text
SETUP → QUALIFYING → PLAYOFFS → FINALIZED
  └──────────────────────────→ FINALIZED   // events without playoffs
```

- `QUALIFYING → PLAYOFFS` only on a successful bracket commit.
- `PLAYOFFS → FINALIZED` only on finalize.
- Regeneration of an unplayed bracket stays in `PLAYOFFS`.
- There is no transition back to `QUALIFYING`.
- Pre-existing production events without a phase default to `SETUP`.

This replaces `PlayoffGeneration` and `ScheduleGeneration`. Missing phase is a clean,
backwards-compatible interpretation of older event rows.

### 2. One event version, plus per-game versions

- Every accepted event-scoped mutation increments `Event.Version`.
- Readers that plan a multi-item write use an expected-version CAS.
- Independent result writes may condition on the active revision and atomically increment the
  event version, so different games can be scored concurrently.
- Per-game `Version` and `GameNo` conditions remain for stale-write protection.
- `LastGameNo` remains the monotonic game-number allocator.

### 3. Staged qualifying generation

A generated schedule is a revision, not a visible in-place replacement:

```text
PendingQualifyingWrite {
  JobID
  BaseRevision
  NewRevision
  NewLastGameNo
}
```

- Begin: CAS the event version, set `PendingQualifyingWrite`, increment the event version.
- Stage: write the new rows under `NewRevision` in chunks, each conditional on the same `JobID`.
- Commit: atomically set `ActiveQualifyingRevision = NewRevision`, advance `LastGameNo`, clear the
  pending record, and increment the event version.
- Failure before commit leaves the old active schedule untouched.
- A stale job cannot commit because the commit requires its `JobID` and `BaseRevision`.
- Ordinary reads see only `ActiveQualifyingRevision`; staged rows are invisible.
- A pending generation is superseded by any accepted active mutation.

This removes visible partial schedules and the chunk-by-chunk version-bump problem without adding a
background worker or lease manager.

### 4. Atomic bracket generation with a seed snapshot

Bracket generation is one transaction:

- CAS on `Event.Version` and the expected phase;
- set `Phase = PLAYOFFS`;
- increment the event version;
- advance `LastGameNo`;
- write a `BracketSnapshot`;
- write the bracket rows.

At the current 16-team cap, a bracket plus its snapshot fits comfortably inside one DynamoDB
transaction. There is no marker grant, no post-grant read, and no abort path.

`BracketSnapshot` freezes the competitive inputs:

```text
BracketSnapshot {
  EventID
  Version
  Qualifying []TeamStanding
  Seeds      []BracketSeed   // teamID, seed, qualifying rank
}
```

It includes all ranked qualifying teams, not only bracket participants. Placement uses the frozen
ranks, not current team names. This also gives circuit points a stable historical source.

### 5. Final standings snapshot

Finalize writes a `FinalStandings` snapshot atomically with the `FINALIZED` transition:

```text
FinalStandings {
  EventID
  Entries []FinalTeamStanding   // placement, qualifying rank, stats, DNS, name
}
```

Official placement and standings read from the snapshot after finalization. Live reads continue to
derive from the active revision until the event is finalized.

### 6. Result corrections are reverse-order retractions

- A resolved playoff result cannot be replaced in place.
- Retracting a result is refused while any immediate consumer has a live or recorded result.
- The admin retracts descendants first, then the upstream result, then re-enters results.
- System `BYE` rows are immutable.
- `CANCELLED` is an unresolved retraction state for playoffs and blocks finalize.

This prevents a correction from rewriting a completed downstream game or producing a final score
against a team that did not play it.

### 7. Narrow field ownership

- Bracket identity, feeder links, and participants are server-owned.
- Scheduling endpoints change only scheduling metadata (time, notes, match format); they do not
  rebuild sides.
- A match-format edit remains a separate narrow write.
- Playoff team edits are an explicit admin escape hatch, not a general side rebuild. The server
  must enforce structural invariants: distinct real sides, valid graph targets, no played
  descendants, and no orphaning the bracket. Audit notes are deferred for the current use case.

### 8. One field-size source

`Event.PlayoffFieldSize` is the only field-size input. Remove the request-level `numTeams` override
from playoff generation. Projection and generation must agree, and the field size must be set before
either is available.

### 9. Competitive reads are strict

Seed and placement derivation must fail if a required team name cannot be read. The UUID fallback is
display-only. Names used for the `NAME` tiebreak are competitive inputs.

## Staged implementation

Do not deploy between stages.

1. **Phase/version + atomic bracket core**
   - event phase, one version, `BracketSnapshot`, atomic bracket generation/regeneration;
   - remove `PlayoffGeneration`, `BeginPlayoffWrite`, `AbortPlayoffWrite`, request `numTeams`;
   - narrow advancement and reverse-order retractions;
   - strict competitive name reads.

2. **Revision-committed qualifying generation**
   - `ActiveQualifyingRevision` and `PendingQualifyingWrite`;
   - begin/stage/commit replaces the epoch-grant/delete/create sequence;
   - failure-injection and finalize/result race tests.

3. **Final record**
   - `FinalStandings`;
   - finalize becomes an expected-version snapshot commit;
   - official reads use frozen data.

Estimated effort: **7–12 engineering days** plus review, with roughly 3–4k handwritten production
lines and substantial test rewrite. This is a persistence/write-model change, not a ground-up
rewrite.

## What is kept

- `LastGameNo` and the public `GameNo`.
- Internal game UUIDs.
- Per-game versions and `GameNo` conditions.
- Per-game statuses.
- Separate schedule/result/format endpoints.
- Structural database barriers, with API prechecks remaining advisory.
- Strongly consistent, paginated queries where a write snapshot needs them.
- Round-robin, Swiss, standings, bracket layout, graph validation, and placement algorithms.

## What is deleted

- `Event.ScheduleGeneration` and `Event.PlayoffGeneration`.
- `BeginScheduleWrite`, `BeginPlayoffWrite`, `AbortPlayoffWrite`, `ReserveGameNumbers`.
- Epoch-based `CreateGames` / `DeleteGames` and `applySchedule`.
- Marker-derived conflict classification and `applySeedFallback`.
- Request-level `numTeams`.
- Played-game rewrite paths and the legacy minting scan.

## Migration

The branch is unmerged, so the feature data is disposable:

- reset branch-created local/demo schedules, brackets, participations, and team-history rows, or
  recreate the local DynamoDB table and reseed demos;
- no migration for `ScheduleGeneration`, `PlayoffGeneration`, old game rows, or `Side.Seed`;
- no dual-read/dual-write compatibility code.

Pre-existing production event and registration rows are preserved:

- a missing phase is interpreted as `SETUP`;
- event IDs, versions, registrations, counters, media, and existing fields are untouched;
- no table rebuild is required.

## Consequences

- The event lifecycle and lock rules become one phase plus one version.
- Bracket generation is all-or-nothing and cannot leave a permanent marker behind.
- Large schedule generation is invisible until committed.
- Historical placement is stable across team renames.
- Result corrections become an explicit reverse-order workflow.
- The API status enum changes from `OPENED` / `IN_PROGRESS` / `FINALIZED` to
  `SETUP` / `QUALIFYING` / `PLAYOFFS` / `FINALIZED`.
- The backend rollout is delayed until all three stages are complete.
- The persistence/protocol test suite must be rewritten; the algorithm tests mostly survive.

## Open implementation details

- Playoff team override semantics: whether a replacement inherits the slot seed or is treated as
  unranked. The decision is to trust admins with a structural-invariant-only escape hatch; the
  placement representation for a replacement is settled in Stage 1.
- Whether finalized names as well as ranks/placements are frozen. The proposal freezes them in
  `FinalStandings`; live display may still prefer current names where historical naming is not
  competitive.
- Old-revision garbage collection is best-effort and not correctness-critical.
