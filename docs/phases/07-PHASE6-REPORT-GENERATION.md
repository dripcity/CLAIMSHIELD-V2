# Phase 6 — AI Narrative + Report & Demand Letter Generation

## Preconditions
- Phase 5 complete: a trustworthy valuation/severity output exists per claim.
- Phase 3 legal content should be at least in reviewed/verified status for any states you plan to
  launch with first — do not pull DRAFT/unreviewed legal content into a document sent to real
  insurers.

## When to use this file
After valuation is solid and at least a subset of state legal content is reviewed.

## Phase Kickoff Prompt (paste into Codex)

```
Continue ClaimShield DV v2.0. This phase builds AI-generated narrative content and the professional
report/demand-letter generation system per docs/PRD.md sections 6.9 and 6.10, and Codex Build
Prompt sections "9. AI-generated narrative and legal content" and "10. Professional report and
document generation."

Scope for THIS phase only:
1. AI-generated written analysis of repair, severity, and market/resale impact — professional,
   non-templated tone.
2. Incorporation of state-specific legal context from the Phase 3 legal library — but ONLY pull
   content flagged as "reviewed" or "verified," never "draft." If a claim's governing state has no
   reviewed content yet, flag this clearly in the generated output rather than silently using
   unverified content.
3. Tone/formality adaptation for professional-certified vs self-serve consumer reports.
4. A comprehensive, visually polished PDF report with all required sections from the PRD (summary,
   methodology, comps, valuation breakdown, severity analysis, market impact narrative, state legal
   context, certification/disclaimers, appendices) and clear charts/visualizations.
5. A separate, correctly state-framed demand letter document.
6. Professional certification/independence language when a licensed appraiser is attached to the
   report.

Process:
1. Plan the report structure, the review-status gating logic for legal content, and the visual
   design direction for reports. Stop for approval.
2. Implement after approval.
3. Generate a few sample reports end to end and share them for my review before considering this
   phase done.
4. Summarize and stop.
```

## Acceptance Checklist
- [ ] Reports never pull unreviewed/draft legal content silently.
- [ ] Report includes all required sections and looks professionally designed, not templated.
- [ ] Demand letter is correctly state-framed and separate from the main report.
- [ ] Certification/disclaimer language appears correctly for appraiser-certified reports.
- [ ] You've personally reviewed at least 2-3 sample generated reports before sign-off.
