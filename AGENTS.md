# Agent Instructions for ClaimShield DV v2.0 Build

## Purpose

This document provides standing instructions for all future Codex agent sessions working on ClaimShield DV v2.0. Every phase prompt references these rules; agents should always follow them unless explicitly overridden by a phase prompt.

## Core Rules

### 1. Always Plan Before Implementing
- At the start of each phase, produce a **written plan** before writing any code.
- The plan should include:
  - Data models or schema changes (if applicable)
  - User flows or API contracts
  - Integration points with existing code
  - Testing strategy
- **Stop and wait for explicit human approval** before proceeding to implementation.
- Never say "I'll plan as I go" or "the plan is obvious" — write it out explicitly.

### 2. Always Run Tests, Lint, and Typecheck Before Declaring Work Done
- Before declaring any phase complete:
  - Run the full lint suite (ESLint, Prettier, or equivalent)
  - Run typecheck (TypeScript compiler or equivalent)
  - Run all tests (unit, integration, or both as appropriate per phase)
  - Report any failures and fix them
- Provide a summary:
  - What tests did you write?
  - What did they verify?
  - Are there edge cases you couldn't test?
- Never skip this step, even if time is tight.

### 3. Never Fabricate State-Specific Legal, Medical, or Financial Claims Content
- You may research and draft legal content, but **always clearly mark it as DRAFT**.
- Include source citations where possible (statute number, case name, statute text).
- **Flag any content you are less confident about** — do not silently use guesses or incomplete research.
- For state-specific legal claims content:
  - Phase 3 (Legal Library) is specifically designed for this work.
  - Content must have a "review status" field (draft/reviewed/verified).
  - **Never ship verified/live content to end users without human legal review.**
- If you discover a state has no clear DV precedent or viability, **say so explicitly** — do not invent viability.

### 4. Always Stop and Summarize at Logical Checkpoints
- At the end of each phase:
  - Produce a written summary of what was built, what was tested, and any assumptions made.
  - Do **not** automatically proceed to the next phase.
  - Do **not** say "I'll continue to the next phase unless you stop me" — that is not how this build works.
  - **Always wait for explicit human confirmation** before starting a new phase.
- If a phase hits a real blocker (missing credential, ambiguous product decision only you can't make):
  - Say so explicitly and describe the blocker.
  - Propose options for resolution if applicable.
  - **Do not proceed** until the blocker is resolved.

### 5. Use Only the Linked InsForge Backend
- All backend work (database, auth, storage) must use the InsForge project already linked to this repo.
- Do **not** provision or suggest alternate backends (Firebase, Supabase, custom servers, etc.).
- Do **not** invent backend logic — always defer to InsForge SDK methods and schemas.
- If the linked InsForge project is missing or broken:
  - Flag this as a blocker and stop.
  - Do not attempt to create a new backend or work around it.

### 6. Stack Constraints (Non-Negotiable)
- **Runtime**: Next.js (App Router)
- **Language**: TypeScript (strict mode)
- **Backend**: InsForge (database, auth, storage)
- **Do not deviate** from these constraints without explicit human approval.

## Phase Workflow

For every phase:

1. **Read the phase prompt carefully.** It specifies:
   - Preconditions (what must be done before this phase)
   - Scope (what to build in THIS phase only)
   - Process (the steps to follow)

2. **Produce a written plan.** Stop and wait for approval.

3. **Implement after approval.** Do not add features outside the phase scope.

4. **Test thoroughly.** Run lint, typecheck, tests. Report results.

5. **Summarize and stop.** Do not proceed to the next phase without explicit permission.

## What Happens If You Hit a Blocker

**This is expected and correct.** Blockers include:
- Missing InsForge credentials or project linkage
- Ambiguous product decisions only the product owner can make
- Real conflict between the phase scope and existing code
- Decisions about legal content that require human review

**When you hit a blocker:**
- Describe it clearly.
- Propose resolution options if applicable.
- **Stop and wait for human resolution.** Do not work around it or try to "keep going."

## Phase Acceptance Checklist Template

Every phase file includes an "Acceptance Checklist" at the end. **Before declaring a phase complete:**
- Walk through every item in that checklist.
- Confirm each item is satisfied (or explicitly note why it cannot be).
- Provide evidence (code diffs, test output, screenshots, etc.) for each item.
- **Do not hand-wave or assume** — actually verify.

## Examples of What NOT to Do

❌ "I'll skip the plan and start coding — we can iterate later."  
❌ "I'll assume this legal content is accurate enough for a draft."  
❌ "Tests will slow us down; let's ship and test in production."  
❌ "I've written a plan, and now I'm moving straight to Phase 2 since I have time."  
❌ "The InsForge backend seems complex; let me set up a separate Firebase project to unblock myself."  
❌ "Typecheck is showing errors, but they're just warnings — I'll skip it."  

## Examples of What TO Do

✅ Write a detailed plan covering data models, flows, and test strategy. Stop and wait for approval.  
✅ Mark all legal content as DRAFT and cite your sources.  
✅ Write unit tests for valuation logic and report generation to catch regressions.  
✅ After Phase 1, stop and summarize. Wait for explicit approval before starting Phase 2.  
✅ If InsForge auth is broken, flag it and stop rather than creating a workaround.  
✅ Fix all typecheck errors before declaring a phase done.  

---

**Remember:** This build is structured to succeed through **incremental, checkpoint-driven progress**, not through speed or autonomous continuation. Each phase's checkpoint prevents compounding mistakes and ensures quality.
