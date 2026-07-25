# Phase 5 — Market Research/Comps + Valuation & Severity Engine

## Preconditions
- Phase 4 complete: a validated, structured claim data set exists to feed this engine.

## When to use this file
After intake produces reliable structured data. This is the most consequential logic in the whole
product — insist on a very explicit plan before implementation.

## Phase Kickoff Prompt (paste into Codex)

```
Continue ClaimShield DV v2.0. This phase builds the market research/comparable-vehicle engine and
the valuation/severity calculation engine per docs/PRD.md sections 6.7 and 6.8, and Codex Build
Prompt sections "7. Market research and comparable vehicle analysis" and "8. Valuation and severity
engine."

Scope for THIS phase only:
1. Automated research of comparable vehicle listings (clean-history and accident-history),
   geography-adaptive per claim's state/region.
2. User/professional-reviewable comp data: sortable, explainable, with the ability to add/remove/
   adjust comparables.
3. Caching/reuse strategy for comp research to control cost and latency.
4. A defensible, market-grounded diminished-value calculation methodology (not an insurer-style
   shortcut formula), plus a quantified damage/repair severity assessment that factors into the
   final number.
5. Clear, explainable output showing how the final number was derived.
6. Unit tests specifically covering the valuation/severity calculation logic — this is explicitly
   called out in the PRD as needing real test coverage.
7. Do not build report generation yet.

Process:
1. Plan the comp-sourcing approach, caching strategy, and the valuation methodology in detail,
   including how severity scoring factors into the final number mathematically. Stop for approval
   — do not proceed on methodology without my sign-off, since this is the product's core
   defensibility.
2. Implement after approval.
3. Write and run unit tests against the valuation/severity logic using a few realistic scenarios.
4. Summarize methodology, test results, and any assumptions, then stop.
```

## Acceptance Checklist
- [ ] Methodology was explained and approved BEFORE implementation.
- [ ] Comps are explainable, sourced, and user-adjustable.
- [ ] Caching prevents redundant/expensive repeated research calls.
- [ ] Valuation/severity logic has real unit test coverage with realistic scenarios.
- [ ] Output clearly shows how the number was derived (not a black-box result).
