# Phase 2 — Core Data Model

## Preconditions
- Phase 1 acceptance checklist fully passed.

## When to use this file
Right after auth/roles/onboarding are working. This phase defines the schema everything else
builds on, so do not rush approval of the plan step.

## Phase Kickoff Prompt (paste into Codex)

```
Continue ClaimShield DV v2.0. This phase defines the core data model that supports claims,
vehicles, accidents, and state-awareness, referencing docs/PRD.md sections 6.6, 6.12, and the
overall multi-state architecture requirement in section 2.

Scope for THIS phase only:
1. Design the database schema (in InsForge/Postgres) for: vehicles, accidents/damage records,
   claims, claim status/lifecycle, and a states reference table (all 50 states + DC) with fields
   for DV viability, first/third-party availability, and filing-window metadata (content itself
   comes in Phase 3 — for now just the schema/fields).
2. Design relationships: claims belong to a user or organization; claims reference a vehicle, an
   accident record, and a governing state.
3. Design RLS/permission rules so users only see their own claims (or their organization's claims
   for professional accounts).
4. Do not populate real legal content yet — use placeholder/seed rows only for the states table.

Process:
1. Produce a written schema plan and RLS strategy first. Stop and wait for my approval — this is
   the most important review point in the whole build, since every later phase depends on this
   schema being right.
2. After approval, implement the schema via InsForge.
3. Write and run basic integration tests confirming RLS correctly isolates data per user/org.
4. Summarize what was built and stop. Do not proceed into intake wizard or legal content work.
```

## Acceptance Checklist
- [ ] Schema reviewed and approved by you BEFORE implementation (not after).
- [ ] RLS confirmed to isolate data correctly across account types.
- [ ] States reference table exists with placeholder rows for all 50 states + DC.
- [ ] No real legal content populated yet (that's Phase 3).
