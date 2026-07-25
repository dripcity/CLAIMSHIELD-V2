# Phase 4 — Guided Intake Wizard + Document/Photo AI Extraction

## Preconditions
- Phase 2 (data model) complete. Phase 3 does not need to be fully "verified," just schema-compatible.

## When to use this file
After the data model exists. This is the core product loop entry point — get this right before
building valuation/reports on top of it.

## Phase Kickoff Prompt (paste into Codex)

```
Continue ClaimShield DV v2.0. This phase builds the guided claim intake experience per docs/PRD.md
sections 6.4 and 6.5, and Codex Build Prompt sections "4. Guided claim/appraisal creation flow" and
"5. Document and photo intelligence."

Scope for THIS phase only:
1. Multi-step intake flow from "I was in an accident" to a completed data set ready for valuation.
   Determine applicable state and claim viability early using the Phase 3 states table, and honestly
   inform users if their state makes a claim impractical.
2. AI-powered extraction from uploaded repair estimates/invoices/insurance docs/vehicle registration
   (structured field extraction, not just storage).
3. AI-assisted interpretation of damage/repair photos where useful.
4. Full user visibility/editability over anything AI-extracted or auto-filled — never a black box.
5. Autosave and resumable progress.
6. Clear UI feedback during AI/background processing steps.
7. Do not build valuation calculation or report generation yet — this phase ends with a complete,
   validated data set per claim, ready for the next phase to consume.

Process:
1. Plan the step sequence, the extraction approach, and how autosave/resume will work. Stop for
   approval.
2. Implement after approval.
3. Test with a few realistic messy inputs (scanned doc, phone photo) and report how extraction
   performed, including failure cases.
4. Summarize and stop before starting valuation logic.
```

## Acceptance Checklist
- [ ] Wizard determines state/viability early and communicates honestly.
- [ ] Document extraction produces structured, editable fields (not raw dumps).
- [ ] User can review/correct every AI-populated field.
- [ ] Autosave/resume works across a session interruption.
- [ ] Messy real-world inputs were tested, not just clean ones.
