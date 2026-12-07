# RFC-0008: Multi-field scheduling

> Status: **Draft** · Date: 2026-12-07
> Depends on: RFC-0002 (games, schedules, standings), ADR-0005 (generate-then-edit),
> ADR-0010 (tournament write model)
> Related: RFC-0003 (playoffs), RFC-0007 (Playwright event flows)
> Linear project: `P-INT-5` (follow-up tickets MF-0..MF-7)

## 1. Background

An event schedule is currently single-field by implication. `Game` has `round`, `seq`,
`startTime`, and free-text `notes`; the admin UI literally uses `Field, court, or scheduling
notes` as the notes placeholder. Nothing in the domain or API names the physical field a game is
played on.

That works while one game is on the field at a time. Real events run several fields in parallel:
multiple games share a round and a start time, teams move between fields, and players need to know
both **when** and **where** they play. The public page also needs to show what is on each field now,
not just the next three games in schedule order.

There is a second, easy-to-miss consequence: the current “games out” metric counts games in
sequential schedule order. With multiple fields, games 5 and 6 may start at the same time. Calling
game 6 “1 game out” is then wrong. Multi-field is therefore not only a display field; it changes
how schedule distance should be described.

## 2. Goals / non-goals

### Goals

- Give each event an ordered, named set of fields with stable IDs.
- Let an admin assign an optional field to a game, and let public reads resolve the field name.
- Keep existing events and games valid with no migration: no fields, no field assignments.
- Show field information in the admin console and on the public event page.
- Enforce obvious conflicts once a game has both a field and a start time: one game per field per
  time, and no team in two games at the same time.
- Replace misleading “games out” copy with field-aware distance (rounds or time) once fields are in
  use.
- Keep generators (round robin, Swiss, playoffs) pure and deterministic. Field assignment is
  scheduling metadata, not pairing logic.

### Non-goals (v1)

- Automatic field assignment during schedule generation.
- Game duration, field capacity, warm-up windows, or overlap-aware resource scheduling.
- Per-field scoreboards, cameras, or live timers.
- Drag-and-drop schedule board (nice eventual UI, not required to ship field data).
- Migrating free-text `notes` such as “Court 2” into structured fields.
- Field-level permissions or field-specific staff assignments.

## 3. Data model

### EventField

An event owns an ordered list of fields:

```yaml
EventField:
  type: object
  required: [id, name]
  properties:
    id:
      type: string
      format: uuid
    name:
      type: string
      minLength: 1
      maxLength: 50
      example: Field 1
```

- **Order** is array order; no separate `sortOrder` field is needed for v1.
- **IDs are stable** so renaming “Field 1” to “North Range” updates every assigned game without
  rewriting game rows.
- **Names are unique per event** after trimming and case-folding.
- **Practical maximum:** 16 fields per event. A larger cap can be an open decision if needed.

### Event

Add an optional `fields: EventField[]` to the event aggregate and API.

- New events default to `[]`.
- Existing rows with no `Fields` attribute read as `[]`.
- `fields` is omitted on PATCH to preserve the current list; sending `fields` replaces the full
  ordered list. This mirrors the cautious treatment of other new optional event metadata.
- Removing a field that is referenced by any game is refused with `409`. Renaming a referenced
  field is allowed.
- Adding or removing unassigned fields is allowed in any phase. Field names are display metadata,
  not competitive inputs.

### Game

Add optional `fieldId` to the game aggregate and `fieldId`/`fieldName` to the public game shape.

- `fieldId` is nullable. `null` means “not assigned”.
- `fieldName` is a read-only join from the event’s field list, following the same pattern as
  `sideA.teamName` / `sideB.teamName`. It is present only when `fieldId` resolves.
- `fieldId` is writable only through the existing create-game and schedule-edit requests, and only
  while the game is `SCHEDULED` (the existing schedule-edit rule).
- `notes` remains free text and is not repurposed. It can still hold pairing notes, special rules,
  or venue details.
- `GameNo`, `round`, `seq`, keys, and ordering do not change. A field is orthogonal to the schedule
  position.

### Why an embedded event list instead of a separate field entity

- Fields are small, event-scoped, and always read with the event page; an embedded list avoids a new
  table item type, endpoint, cursor, and permission surface.
- Stable IDs give the same rename safety as a separate entity.
- The existing Event PATCH already owns event metadata and its optimistic version.
- If field-level metadata grows later (surface type, capacity, staff, lighting), a separate entity
  can replace the embedded list without changing `Game.fieldId`.
- The same item never carries `GSI1PK`/`GSI1SK`; game and event GSI rules from RFC-0002 are
  unchanged.

### DynamoDB

- `EVENT` item gains `Fields` (list of maps or equivalent serialized list). No key or GSI changes.
- `GAME` item gains `FieldID` (string, optional) and reads `FieldName` through the event field list
  at response time. Storing only `FieldID` avoids stale names after a rename.
- No new table, GSI, or Terraform resource.

## 4. API

| Surface | Change |
|---|---|
| `Event` response | `fields?: EventField[]` |
| `POST /events/v1` / `PATCH /events/v1/{id}` | optional `fields`; omitted on PATCH preserves |
| `Game` response | `fieldId?: uuid \| null`, `fieldName?: string \| null` (read-only join) |
| `POST /events/v1/{eventId}/games` | optional `fieldId` |
| `PUT /events/v1/{eventId}/games/{gameNo}` | optional `fieldId` |
| `POST /events/v1/{eventId}/games/generate` | no change; generated games have `fieldId: null` |

Validation when a field is supplied:

1. The event exists and has a field with that ID.
2. The field belongs to that event.
3. The game is still `SCHEDULED` for schedule edits (existing rule).
4. If `startTime` is set, no other game on the same field shares that start time.
5. If `startTime` is set, no team appears in another game at the same start time.
6. A field with assigned games cannot be removed from the event.

Conflict responses can reuse the existing `409 Conflict` shape with a specific message (for
example “Field is already occupied at that time” or “Team already has a game at that time”). A new
public error enum is not required for v1.

## 5. Scheduling semantics

- `round` remains the pairing round. A round can contain several games on several fields at the
  same time.
- `seq` remains position-in-round and admin-facing order. It is not a time slot.
- `startTime` remains optional. Field assignment without a time is allowed, but conflict checks only
  apply when a time exists.
- Manual schedule edits must not place a team in two games at the same `startTime`; this is the
  minimum protection against an impossible schedule.
- A future auto-assigner could distribute games within a round across available fields, but that
  needs a time-slot model first. Keep it out of v1.

## 6. UI

### Public event page

- Schedule card: add a **Field** column/badge when the event has fields. On mobile, show it beside
  the existing game/round metadata.
- My schedule: show field and start time for the followed team’s games.
- Live/upcoming card: show field next to the game; a later “Now on the field” strip can group all
  `IN_PROGRESS` games by field.
- When an event has no fields, hide field UI entirely; existing notes remain the fallback. Do not
  show an empty field column.

### Admin

- Event form: manage the ordered field list (add, rename, reorder, remove). Removing an assigned
  field is disabled or returns the server conflict with a clear explanation.
- Schedule console: field selector in the add/edit game dialog, plus a field column. Bulk assignment
  (“assign fields in this round”) is a nice follow-up, not v1.
- Keep the free-text notes field for non-field metadata.

### Games-out copy

The current implementation counts sequential event games from the current field game. That is
correct only with one field.

Recommended replacement:

- If both the current game and the target game have `startTime`: show the start time and,
  optionally, a time-until label.
- Otherwise: show **“N rounds out”** based on round distance, with **“Next game”** for the team’s
  next game. Do not present a simultaneous game as “2 games out”.
- If a field-aware count is ever wanted, it must account for the number of fields active in the
  intervening rounds rather than assuming one game per slot.

This is a public-facing copy change in `icaa.world/src/lib/mySchedule.ts` and the schedule card.

## 7. Migration / backfill

- No table migration: absent `Fields` reads as `[]`; absent `FieldID` reads as `null`.
- Existing free-text notes are not migrated automatically. If an event wants structured fields, an
  admin creates them and assigns games.
- Existing public and admin pages stay functional with no fields.
- The frontend can ship field display before any event uses it; the UI stays hidden until the event
  has fields.

## 8. Testing

- Domain: field name normalization/uniqueness, max count, field ID validation, field removal guard.
- DynamoDB: event fields round-trip, game `FieldID` round-trip, missing values read as empty/null.
- API: create/update with fields, PATCH omission preserves, unknown field is rejected, referenced
  field removal is refused, field/time and team/time conflicts, generated games start unassigned.
- Frontend: field column only when fields exist, admin field editor, game field selector, my-schedule
  field display, updated rounds/time distance labels.
- E2E: create an event with two fields, generate a schedule, assign the same field/time to two games
  (expect conflict), assign different fields/times (expect success), verify the public page shows
  both fields.

## 9. Implementation checklist

- [ ] `Event.fields` schema, domain validation, DynamoDB round-trip, and API mapping
- [ ] `Game.fieldId` schema, domain validation, DynamoDB round-trip, and join for `fieldName`
- [ ] Field add/rename/reorder/remove semantics and referenced-field removal guard
- [ ] Field/time and team/time conflict checks
- [ ] Admin event field editor and per-game field selector
- [ ] Public schedule, live/upcoming, and my-schedule field display
- [ ] Replace sequential “games out” copy with round/time distance
- [ ] Tests (domain, adapter, API, frontend, e2e)
- [ ] Update `docs/data.md`, `docs/services.md`, and `docs/frontend.md` after implementation

## Open decisions

| # | Decision | Recommended default | Status |
|---|---|---|---|
| D34 | **Field list shape** — embedded ordered `EventField[]` with stable IDs, or a separate event-field entity? | Embedded list, max 16, stable IDs | [ ] |
| D35 | **Field assignment** — manual in v1 or generated automatically? | Manual after generation; auto-assignment deferred until time slots exist | [ ] |
| D36 | **Games-out semantics with multiple fields** — keep counting games, switch to rounds, or use start times? | “Next game” plus rounds/time; never count simultaneous games as sequential | [ ] |
| D37 | **Conflict enforcement** — same field/time and same team/time only, or also team cannot appear twice in a round? | Same field/time and same team/time when `startTime` is set | [ ] |
| D38 | **Field lifecycle** — rename allowed, delete blocked while referenced? | Rename allowed; deletion refused while any game references the field | [ ] |
| D39 | **Public field name join** — return `fieldName` on `Game` or make clients resolve from `Event.fields`? | Return `fieldName` as a read-only join | [ ] |
