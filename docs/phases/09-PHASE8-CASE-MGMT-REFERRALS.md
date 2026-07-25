# Phase 8 — Case Management, Referrals, and Notifications

## Preconditions
- Phase 6 (reports) and Phase 7 (payments) complete or near-complete.

## When to use this file
After the core "intake → valuation → report → payment" loop works end to end. This phase adds
retention/growth features on top of a working core.

## Phase Kickoff Prompt (paste into Codex)

```
Continue ClaimShield DV v2.0. This phase builds claim lifecycle/case management, partner referral
tooling, and notifications per docs/PRD.md sections 6.12, 6.13, 6.14, and Codex Build Prompt
sections "12. Claim lifecycle and case management," "13. Partner and referral tooling," and
"14. Notifications."

Scope for THIS phase only:
1. Consumer dashboard tracking claim status from report through settlement.
2. Professional pipeline/portfolio views appropriate per segment (referral pipeline for body shops,
   client/matter list for attorneys, job queue for appraisers).
3. Notes, statuses, and key dates/deadlines trackable per claim, including state-specific filing
   windows pulled from the legal library.
4. Referral creation/tracking for partners via trackable links, promo codes, and QR codes, with
   performance visibility and any commission/revenue-share logic.
5. Email and SMS notifications for key events (report ready, status changes, deadlines), with
   proper consent handling for SMS.

Process:
1. Plan the case-status model, referral attribution model, and notification trigger points. Stop
   for approval.
2. Implement after approval.
3. Test referral attribution end to end (link/code/QR → signup → conversion tracking) and test at
   least one notification trigger for each channel (email, SMS).
4. Summarize and stop.
```

## Acceptance Checklist
- [ ] Claim status/timeline tracking works for both consumer and professional views.
- [ ] Filing-window deadlines surface correctly per claim's state.
- [ ] Referral attribution works end to end and is visible in a partner dashboard.
- [ ] SMS notifications respect consent; both email and SMS triggers were tested.
