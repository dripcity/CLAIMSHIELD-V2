# Phase 3 — 50-State Legal Library (Content + Admin CMS)

## Preconditions
- Phase 2 acceptance checklist fully passed.

## IMPORTANT — Human review requirement
This phase produces content that could carry real legal/liability exposure if wrong (state statutes,
filing windows, viability determinations). Do not let Codex "autonomously verify" this and ship it
without your own review pass, or ideally a licensed professional's review pass, before this content
goes live to real users. Treat Codex's output here as a well-researched DRAFT, not ground truth.

## When to use this file
After the core data model is in place. This can run somewhat in parallel with Phase 4+ since it's
content-heavy rather than architecture-heavy, but do not let real users see this content until
reviewed.

## Phase Kickoff Prompt (paste into Codex)

```
Continue ClaimShield DV v2.0. This phase builds the 50-State Legal Library per docs/PRD.md section
6.2 and the Codex Build Prompt section "2. 50-State Legal Library."

Scope for THIS phase only:
1. Build the browsable/searchable state directory UI and per-state legal profile pages.
2. Research and draft, for all 50 states + DC: DV claim recognition, first-party vs third-party
   availability, statute of limitations/filing windows, relevant statutes/case law, procedural
   notes, and known insurer tactics/formulas. Clearly mark this as a DRAFT dataset pending human
   legal review — do not present it in the UI as final/verified yet.
3. Explicitly flag states where DV claims are not viable or impractical (e.g., Michigan-type cases).
4. Build admin CMS tooling to edit this content, with versioning and a visible "last updated" and
   "review status" (draft/reviewed/verified) indicator per state.
5. Do not wire this content into the intake wizard or report generation yet — that happens in later
   phases, and only after content is marked reviewed.

Process:
1. Plan the schema/versioning/review-status model first. Stop for approval.
2. After approval, build the directory UI, per-state pages, and admin CMS.
3. Populate draft content for all states, citing your sources/reasoning per state where feasible.
4. Summarize completion and explicitly tell me which states, if any, you were unable to research
   confidently, so I know where to focus manual/legal review.
```

## Acceptance Checklist
- [ ] All 50 states + DC have a profile page, marked as DRAFT / pending review.
- [ ] Non-viable states are clearly and honestly flagged.
- [ ] Admin CMS supports editing content with version history and review-status field.
- [ ] You (or a legal reviewer) have a plan to review content before it's marked "verified" and
      used in real reports.
- [ ] Codex identified any states/topics it was less confident about.
