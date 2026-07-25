# Phase 7 — Payments and Monetization

## Preconditions
- Phase 6 complete: report generation exists and can be gated.

## When to use this file
After there's something worth gating behind payment. Can be built somewhat in parallel with Phase 8
if you want, but should not go live before Phase 6 is stable.

## Phase Kickoff Prompt (paste into Codex)

```
Continue ClaimShield DV v2.0. This phase builds payments and monetization per docs/PRD.md section
6.11 and Codex Build Prompt section "11. Payments and monetization."

Scope for THIS phase only:
1. Pay-per-report purchase flow for individual consumers.
2. Subscription plans for professional users (body shops, attorneys, appraisers), with usage/volume
   tiers appropriate to each segment.
3. Transparent billing, invoicing, and payment history per account.
4. Payment gating: report generation is blocked until payment succeeds.
5. Configurable pricing/plan structure (admin-editable), not hardcoded values in code.
6. Confirm which payment provider you are integrating (e.g., Stripe) and use their recommended
   webhook-based flow so payment status is reliably synced, not just checked at checkout time.

Process:
1. Plan the pricing model structure, checkout flow, and webhook/sync approach. Stop for approval —
   confirm which payment provider before implementing.
2. Implement after approval.
3. Test the full flow: successful payment unlocks report, failed/pending payment correctly blocks
   it, and webhook events correctly update claim/report state.
4. Summarize and stop.
```

## Acceptance Checklist
- [ ] Pricing/plans are configurable via admin, not hardcoded.
- [ ] Payment gating correctly blocks report generation until payment succeeds.
- [ ] Webhook-based sync tested for success, failure, and delayed/async payment states.
- [ ] Billing history is visible and accurate per account.
