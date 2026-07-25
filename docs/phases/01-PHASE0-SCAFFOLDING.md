# Phase 0 — Environment, Repo, and InsForge Scaffolding

## Preconditions (must be true before you open Codex for this phase)
- Local repo `claimshield-v2` exists and is a working Next.js app.
- InsForge cloud project for ClaimShield v2.0 exists.
- InsForge CLI is logged in and the repo is linked (`.insforge/project.json` exists).
- `@insforge/sdk` is installed.
- `.env.local` contains `NEXT_PUBLIC_INSFORGE_URL` and `NEXT_PUBLIC_INSFORGE_ANON_KEY`.
- `docs/PRD.md` contains the full PRD (save the attached PRD file there, unedited).

## When to use this file
This is your FIRST Codex prompt for the entire project. Use it once, in a fresh Codex chat, with
the InsForge plugin active in that chat.

## Phase Kickoff Prompt (paste into Codex)

```
You are the lead engineer for ClaimShield DV v2.0, a nationwide diminished-value claims SaaS
platform. Full product context is in docs/PRD.md — read it now for context only. Do NOT start
building features yet. This phase is scaffolding only.

Stack constraints (non-negotiable): Next.js (App Router), TypeScript, InsForge as the backend
platform (database, auth, storage) via the already-linked InsForge project in this repo. Do not
provision or suggest an alternate backend.

For this phase, do the following and STOP after each step for my confirmation:
1. Inspect the current repo state and the linked InsForge project. Report what you find.
2. Propose a top-level project folder structure (app routes, lib, components, docs, plans) suited
   to a multi-audience SaaS with these account types: individual consumer, body shop, attorney,
   appraiser, internal admin.
3. Propose the contents of an AGENTS.md file that instructs future agent sessions to: always plan
   before implementing, always run lint/typecheck/tests before declaring work done, never fabricate
   state-specific legal content without flagging it, and always stop and summarize at logical
   checkpoints rather than proceeding indefinitely.
4. Propose a docs/DECISIONS.md and docs/PROJECT-BRIEF.md skeleton for tracking architecture
   decisions over the life of the project.

Do not write feature code in this phase. Wait for my explicit approval after each step before
proceeding to the next.
```

## Acceptance Checklist (verify before moving to Phase 1)
- [ ] Codex correctly identified the linked InsForge project (no invented backend).
- [ ] Folder structure reflects multi-audience routing (not a single generic dashboard).
- [ ] AGENTS.md exists and includes the standing rules above.
- [ ] docs/DECISIONS.md and docs/PROJECT-BRIEF.md exist, even if mostly empty.
- [ ] No feature code was written yet.
